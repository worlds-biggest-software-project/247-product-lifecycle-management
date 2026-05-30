# Product Lifecycle Management (PLM) — Phased Development Plan

> Project: 247-product-lifecycle-management · Created: 2026-05-29
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end without re-deriving architectural decisions.

This plan describes how to build an AI-native, API-first, open-source PLM platform covering item/BOM management, engineering change control, document management, compliance screening, and CAD/ERP integration. It synthesises competitor analysis (Teamcenter, Windchill, Arena, Aras, OpenBOM, Aletiq), industry standards (ISO 10303 STEP, OSLC CM, ISA-95, FDA 21 CFR Part 11, EU ESPR/DPP, IEC 61360), and the four candidate data models researched in `data-model-suggestion-*.md`.

The MVP feature scope is taken from `features.md` ("Must-have (MVP)" section) and the "Should-have (v1.1)" set forms the second half of the phased plan. The "Nice-to-have (backlog)" features are deferred to post-1.0.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language | Python 3.12 | Best ecosystem for AI/LLM integration (LangChain, OpenAI SDK, llamaindex), strong type hints with Pydantic v2, mature in regulated-industry SaaS. The PLM domain is data-shape-heavy more than CPU-bound — Python's performance is sufficient. |
| API framework | FastAPI 0.115+ | Native OpenAPI 3.1 generation (required deliverable per README); Pydantic v2 for request/response validation matches our domain modelling; async-native for webhook fan-out and LLM streaming. |
| ORM | SQLAlchemy 2.0 + Alembic | Industry-standard for Python; SQLAlchemy 2.0 supports JSONB natively, recursive CTEs, RLS hooks; Alembic provides reversible migrations required by enterprise customers. |
| Database | PostgreSQL 16 | Required for JSONB + GIN indexes (Model 3 hybrid pattern), recursive CTEs (BOM where-used), Row-Level Security (multi-tenant isolation), `pgvector` extension (semantic search in Phase 8). No SQLite tier — the relational integrity requirements of PLM regulated workflows make a "demo SQLite mode" actively harmful. |
| Vector store | `pgvector` 0.7+ inside PostgreSQL | Avoids a second datastore; sufficient for tens-of-millions-of-rows scale typical of mid-market PLM tenants. Vector ops co-located with relational data simplify hybrid (semantic + structured) queries. |
| Task queue | ARQ (Redis-based) | Lightweight, asyncio-native; matches FastAPI runtime. Used for: BOM compliance screening, AI impact analysis, CAD import, ERP sync, embedding generation. Heavier alternatives (Celery, Temporal) introduce ops burden disproportionate to early-stage scope. |
| Cache & broker | Redis 7 | Backs ARQ; also caches OIDC JWKS, RLS-aware query results, BOM-tree fragments. |
| Object storage | S3-compatible (MinIO for self-host, AWS S3 for SaaS) | Required for document/CAD file storage. Boto3 client used uniformly; MinIO image bundled in `docker-compose.yml` for zero-setup self-hosted demo. |
| AuthN / AuthZ | Authlib for OIDC; in-process RBAC enforced by SQLAlchemy event hooks + RLS | OIDC required for enterprise SSO (standards.md). RBAC model from data-model-suggestion-1 (`role`, `permission`, `user_role` with optional site scope). RLS enforces `organisation_id` isolation as a defence-in-depth backstop. |
| Frontend | None in MVP — Swagger UI + ReDoc auto-generated docs serve as the human interface for Phases 1–7. A React 18 + Vite + shadcn/ui SPA is introduced in Phase 9 once the API surface is stable. | API-first per README; building a UI before the API contract is stable wastes effort. |
| AI / LLM | Anthropic Claude (Opus for impact analysis, Haiku for screening); pluggable `LLMProvider` interface allows OpenAI/Azure OpenAI/local Ollama swap. | Anthropic is the highest-quality model family in 2026 for structured reasoning tasks (BOM impact, ECO drafting). The interface abstraction matters more than the default provider. |
| MCP server | Official `modelcontextprotocol` Python SDK | Standards.md identifies MCP as a first-mover advantage. Exposes the PLM's tools (search parts, query BOM, draft ECR) to Claude and other agents without bespoke integration code. |
| CAD connectors | Standalone Python subprocess workers using `python-occ-core` (STEP parsing) and `solidworks-api`/`onshape-clients` SDKs | CAD-side plugins (Phase 7) are out-of-process by necessity — they run inside SOLIDWORKS/Onshape, not the server. Server-side import workers parse STEP AP242 and IPC-2581 to populate items and BOMs. |
| Linter / formatter | Ruff (lint + format) | One tool replaces black + isort + flake8; fastest in ecosystem; aligns with modern Python 3.12 codebases. |
| Type checker | mypy in strict mode + Pydantic 2 schema validation | Catches the entire class of bugs that destroys enterprise PLM credibility (wrong type stored in BOM line quantity, missing required field on ECO). |
| Test framework | pytest + pytest-asyncio + pytest-postgresql + httpx.AsyncClient | pytest-postgresql spawns ephemeral PostgreSQL clusters for integration tests so the test suite hits real DDL, indexes, and RLS — not a SQLite stub. |
| Containerisation | Docker + docker-compose for dev; Helm chart for K8s production | Self-host story requires `docker compose up` to produce a working PLM. Helm chart added in Phase 10 for enterprise deployment. |
| Package manager | `uv` (Astral) | Faster than pip/Poetry; lockfile-first; reproducible builds. |
| CI | GitHub Actions | Free for OSS; matrix tests across Python 3.12/3.13 and PostgreSQL 15/16. |

### Data Model Choice

The plan uses **Suggestion 3 (Hybrid Relational + JSONB)** as the primary schema design because:

- The MVP must serve aerospace, medical device, electronics, and automotive customers from a single codebase without per-vertical schema branches.
- JSONB columns let us add jurisdiction-specific compliance fields (REACH exemption codes, AS9100 baseline metadata, IPC-2581 placement) without DDL migrations.
- Core entities (item, item_revision, bom, change_order) remain in typed columns where the relational integrity guarantees of Suggestion 1 are needed for FDA/AS9100 auditability.

Two patterns are borrowed from the other suggestions:

- **Transactional outbox** (from Suggestion 2) for reliable webhook delivery and projection updates. Every state-changing API request writes both to the entity table and to an `event_outbox` row inside the same transaction.
- **Materialised where-used table** (from Suggestion 4) populated by ARQ workers on BOM events, avoiding repeated recursive CTEs on the hot path.

### Project Structure

```
plm/
├── pyproject.toml
├── uv.lock
├── ruff.toml
├── mypy.ini
├── pytest.ini
├── alembic.ini
├── Dockerfile
├── docker-compose.yml
├── docker-compose.test.yml
├── .github/workflows/ci.yml
├── docs/
│   ├── architecture.md
│   ├── api-design.md
│   ├── compliance.md            # Part 11, AS9100, DPP notes
│   └── adr/                     # architecture decision records
├── migrations/                  # Alembic
│   └── versions/
├── scripts/
│   ├── seed_substances.py       # REACH SVHC list, RoHS restricted, conflict minerals
│   ├── seed_iec61360.py         # IEC 61360 reference classifications
│   ├── load_demo_data.py        # demo tenant + sample BOM
│   └── rebuild_projections.py   # rebuild rm_where_used, rm_compliance_status
├── src/plm/
│   ├── __init__.py
│   ├── main.py                  # FastAPI app factory
│   ├── settings.py              # Pydantic settings (env vars)
│   ├── deps.py                  # FastAPI dependency providers
│   ├── db/
│   │   ├── base.py              # SQLAlchemy declarative base
│   │   ├── session.py           # async session factory
│   │   ├── rls.py               # Row-Level Security helpers
│   │   └── outbox.py            # transactional outbox helpers
│   ├── domain/                  # SQLAlchemy ORM models + Pydantic schemas
│   │   ├── tenant.py
│   │   ├── user.py
│   │   ├── item.py
│   │   ├── bom.py
│   │   ├── change.py
│   │   ├── document.py
│   │   ├── supplier.py
│   │   ├── compliance.py
│   │   ├── quality.py
│   │   ├── projection.py        # rm_where_used, rm_compliance_status, etc.
│   │   └── outbox.py            # event_outbox model
│   ├── api/                     # FastAPI routers
│   │   ├── v1/
│   │   │   ├── auth.py
│   │   │   ├── items.py
│   │   │   ├── boms.py
│   │   │   ├── changes.py
│   │   │   ├── documents.py
│   │   │   ├── suppliers.py
│   │   │   ├── compliance.py
│   │   │   ├── quality.py
│   │   │   ├── search.py
│   │   │   ├── webhooks.py
│   │   │   └── ai.py
│   │   └── errors.py
│   ├── services/                # business logic
│   │   ├── items.py
│   │   ├── boms.py
│   │   ├── changes.py
│   │   ├── documents.py
│   │   ├── compliance.py
│   │   ├── search.py
│   │   ├── ai_impact.py
│   │   ├── ai_substitution.py
│   │   └── ai_search.py
│   ├── integrations/
│   │   ├── cad/
│   │   │   ├── step_importer.py   # ISO 10303 AP242
│   │   │   ├── ipc2581_importer.py
│   │   │   ├── onshape.py
│   │   │   └── solidworks.py
│   │   ├── erp/
│   │   │   ├── sap_s4hana.py
│   │   │   └── netsuite.py
│   │   ├── llm/
│   │   │   ├── provider.py      # abstract LLMProvider
│   │   │   ├── anthropic.py
│   │   │   └── openai.py
│   │   └── webhooks.py          # outbound webhook dispatcher
│   ├── workers/                 # ARQ background jobs
│   │   ├── settings.py
│   │   ├── compliance_screen.py
│   │   ├── where_used_projector.py
│   │   ├── outbox_dispatcher.py
│   │   ├── cad_import.py
│   │   ├── embedding_indexer.py
│   │   ├── erp_sync.py
│   │   └── ai_impact_job.py
│   ├── mcp/                     # Model Context Protocol server
│   │   ├── server.py
│   │   ├── tools.py
│   │   └── resources.py
│   ├── auth/
│   │   ├── oidc.py
│   │   ├── jwt.py
│   │   └── rbac.py
│   ├── audit/
│   │   ├── signatures.py        # FDA 21 CFR Part 11
│   │   └── log.py
│   └── lib/
│       ├── ids.py               # number generators (P-NNNN, ECO-NNNN)
│       ├── revision.py          # revision code progression (A→B→C; 01→02)
│       ├── pagination.py
│       ├── filters.py
│       └── jsonschema.py        # per-tenant JSONB validation
└── tests/
    ├── conftest.py              # ephemeral PostgreSQL + tenant fixtures
    ├── unit/
    ├── integration/
    ├── api/
    ├── workers/
    ├── fixtures/
    │   ├── step/                # sample AP242 files
    │   ├── ipc2581/             # sample PCB designs
    │   └── data/                # sample BOMs, ECOs
    └── e2e/
```

---

## Phase 1: Foundation & Multi-Tenant Identity

### Purpose

Establish the repository scaffolding, dependency management, async PostgreSQL setup, Alembic migrations, and the multi-tenant identity model (`organisation`, `app_user`, `role`, `permission`, `user_role`). After this phase the project has a runnable FastAPI service that authenticates a user via OIDC, issues a session JWT, and enforces organisation-scoped RLS on a single trivial endpoint.

### Tasks

#### 1.1 — Repository Scaffolding

**What**: Initialise the Python project, dependency lock, lint/format/type configuration, Docker setup, and CI.

**Design**:
- `pyproject.toml` declares Python `>=3.12`, dependencies: `fastapi`, `uvicorn[standard]`, `sqlalchemy[asyncio]`, `asyncpg`, `alembic`, `pydantic`, `pydantic-settings`, `authlib`, `python-jose[cryptography]`, `arq`, `redis`, `boto3`, `httpx`, `anthropic`, `ruff`, `mypy`, `pytest`, `pytest-asyncio`, `pytest-postgresql`, `pytest-cov`.
- `ruff.toml` enables `E,F,W,I,N,UP,B,SIM,RUF` rule sets; line length 100.
- `mypy.ini` strict mode: `disallow_untyped_defs`, `disallow_any_generics`, `warn_unused_ignores`, plugins `pydantic.mypy`, `sqlalchemy.ext.mypy.plugin`.
- `Dockerfile` multi-stage: builder (uv install) → runtime (slim Python with non-root user).
- `docker-compose.yml` services: `api`, `worker`, `postgres:16-alpine`, `redis:7-alpine`, `minio`.
- `.github/workflows/ci.yml`: jobs `lint` (ruff), `typecheck` (mypy), `test` (pytest with PostgreSQL service container).

**Testing**:
- CI smoke test: `ruff check src tests` exits 0 on the empty scaffold.
- CI smoke test: `mypy src` exits 0.
- CI smoke test: `pytest -q tests/unit/test_smoke.py` exits 0 (one assertion).
- E2E shell test: `docker compose up -d && curl http://localhost:8000/healthz` returns `{"status":"ok"}`.

#### 1.2 — Settings, Database Session, Alembic

**What**: Pydantic settings loader, async SQLAlchemy session, Alembic configured for async PostgreSQL.

**Design**:

```python
# settings.py
class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_prefix="PLM_", env_file=".env")
    database_url: PostgresDsn
    redis_url: RedisDsn
    s3_endpoint_url: AnyUrl
    s3_bucket: str
    s3_access_key: str
    s3_secret_key: SecretStr
    oidc_issuer: AnyUrl
    oidc_client_id: str
    oidc_client_secret: SecretStr
    jwt_signing_key: SecretStr
    jwt_audience: str = "plm-api"
    anthropic_api_key: SecretStr | None = None
    llm_provider: Literal["anthropic", "openai", "ollama", "stub"] = "anthropic"
    environment: Literal["dev", "test", "staging", "prod"] = "dev"
```

- `db/session.py`: `async_engine = create_async_engine(settings.database_url, pool_pre_ping=True)`; `async_session_maker = async_sessionmaker(async_engine, expire_on_commit=False)`.
- Alembic `env.py` uses async engine; `script.py.mako` template includes UUID/timestamp boilerplate.
- First migration `0001_baseline.sql`: enables `pgcrypto`, `uuid-ossp`, `pg_trgm`, `pgvector` extensions.

**Testing**:
- Unit: `Settings()` loads from `.env`; missing required field raises `ValidationError` naming the field.
- Integration: `alembic upgrade head` against ephemeral PostgreSQL succeeds; `\dx` lists all four extensions.
- Integration: connecting via `async_session_maker` and executing `SELECT 1` returns 1.

#### 1.3 — Tenant, User, Role, Permission Schema

**What**: Migration creating organisation, site, app_user, role, permission, role_permission, user_role tables, plus a base `OrgScopedMixin` for all subsequent tenant-scoped tables.

**Design**: Use the SQL from `data-model-suggestion-1.md` "Core Identity & Multi-Tenancy" verbatim, plus:

```python
# domain/tenant.py
class Organisation(Base):
    __tablename__ = "organisation"
    id: Mapped[UUID] = mapped_column(primary_key=True, server_default=text("gen_random_uuid()"))
    name: Mapped[str] = mapped_column(String(255))
    slug: Mapped[str] = mapped_column(String(100), unique=True)
    subscription_tier: Mapped[str] = mapped_column(String(50), default="standard")
    settings: Mapped[dict] = mapped_column(JSONB, server_default=text("'{}'::jsonb"))
    created_at: Mapped[datetime] = mapped_column(server_default=func.now())

class OrgScopedMixin:
    organisation_id: Mapped[UUID] = mapped_column(ForeignKey("organisation.id"), index=True)
```

- Permission seed catalogue (Python data, loaded via Alembic data migration): `item.read`, `item.write`, `bom.read`, `bom.write`, `change.read`, `change.write`, `change.approve`, `document.read`, `document.write`, `document.release`, `supplier.read`, `supplier.write`, `compliance.read`, `compliance.write`, `quality.read`, `quality.write`, `admin.users`, `admin.roles`.
- Built-in roles seeded per organisation on creation: `Engineer`, `ChangeBoardMember`, `QualityManager`, `Viewer`, `Admin`.

**Testing**:
- Unit: `Organisation(name="Acme", slug="acme")` round-trips through session; `slug` uniqueness violation raises `IntegrityError`.
- Integration: Alembic migration creates 7 tables; built-in permissions inserted (`SELECT COUNT(*) FROM permission = 18`).
- Integration: creating an organisation triggers seeding of 5 default roles; `SELECT COUNT(*) FROM role WHERE organisation_id=?` returns 5.

#### 1.4 — Row-Level Security

**What**: Apply PostgreSQL RLS policies to every tenant-scoped table; FastAPI middleware sets `app.current_org` GUC per request.

**Design**:
- Alembic migration `0003_rls.sql`:
  ```sql
  ALTER TABLE app_user ENABLE ROW LEVEL SECURITY;
  CREATE POLICY tenant_isolation ON app_user
      USING (organisation_id = current_setting('app.current_org', true)::uuid);
  -- repeat for every OrgScopedMixin table created later (added in each phase's migration)
  ```
- `db/rls.py`:
  ```python
  async def set_tenant(session: AsyncSession, org_id: UUID) -> None:
      await session.execute(text("SET LOCAL app.current_org = :org"), {"org": str(org_id)})
  ```
- FastAPI dependency `get_session()` yields a session that has already called `set_tenant` from the JWT's `org` claim.

**Testing**:
- Integration (real PostgreSQL): with `app.current_org = org_A`, `SELECT * FROM app_user` returns only org_A users even when org_B rows exist.
- Integration: a session that forgets to call `set_tenant` returns zero rows (policy `USING` evaluates to NULL).
- Integration: an UPDATE attempting to set `organisation_id` to a different org fails (`WITH CHECK` clause).

#### 1.5 — OIDC Login & JWT Issuance

**What**: `/auth/login`, `/auth/callback`, `/auth/me` endpoints implementing OIDC authorization code flow; mint internal JWT with `sub`, `org`, `roles`, `perms` claims.

**Design**:
- `auth/oidc.py` uses Authlib's `AsyncOAuth2Client`; JWKS cached in Redis with 15-minute TTL.
- JWT claims:
  ```json
  {
    "sub": "<app_user.id>",
    "org": "<organisation.id>",
    "roles": ["Engineer", "ChangeBoardMember"],
    "perms": ["item.read", "item.write", "bom.read"],
    "iat": 1234567890,
    "exp": 1234571490,
    "aud": "plm-api",
    "iss": "https://plm.example.com"
  }
  ```
- 1-hour TTL, HS256 signed with `settings.jwt_signing_key`.
- First login auto-provisions an `app_user` row keyed by `oidc_subject`; new organisations require explicit admin invitation (no self-serve org creation in MVP).
- `deps.py`:
  ```python
  async def current_principal(token: str = Depends(bearer_scheme)) -> Principal: ...
  async def require_perm(perm: str) -> Callable: ...
  ```

**Testing**:
- Unit: JWT round-trip (encode → decode) preserves all claims; expired token raises `ExpiredSignatureError`.
- Integration (mocked OIDC): `/auth/callback?code=...` exchanges code for ID token, creates app_user row, returns JWT.
- Integration: `/auth/me` with valid bearer returns the user; with no bearer returns 401; with expired bearer returns 401.
- Integration: endpoint guarded by `require_perm("item.write")` returns 403 when user lacks the permission.

---

## Phase 2: Item Master & Revision Control

### Purpose

Deliver the foundational catalogue: items (parts/assemblies), revisions, item categories, custom property definitions, and per-revision property values. This is the table-stakes feature on which BOMs, documents, and changes all depend. After this phase, an engineer can create a part, classify it under IEC 61360 categories, revise it through `in_work → in_review → released → superseded` states, and attach custom typed properties.

### Tasks

#### 2.1 — Item, Item Revision, Category Tables

**What**: Migration + ORM models + Pydantic schemas for `item`, `item_revision`, `item_category`.

**Design**: Use SQL from Suggestion 1 "Item & Part Management" with the following augmentations from Suggestion 3:

```sql
ALTER TABLE item ADD COLUMN extended_attrs JSONB DEFAULT '{}';
-- AS9100 baseline metadata, AP242 import provenance, customer-specific fields
ALTER TABLE item_revision ADD COLUMN regulatory_attrs JSONB DEFAULT '{}';
-- ISO 13485 DHF, FDA Part 820 design controls

CREATE INDEX idx_item_extended_attrs_gin ON item USING gin (extended_attrs);
```

- Lifecycle phase state machine: `concept → design → prototype → production → end_of_life → obsolete`. Transitions enforced in service layer; reversed transitions only allowed by `admin.users` permission.
- Item number generation: per-organisation counter with format `{prefix}-{seq:05d}` (default prefix `P`); prefix configurable in `organisation.settings.item_number_prefix`. Counter stored in `item_number_sequence(organisation_id, prefix, next_value)` table.
- Revision code progression: alphabetic (`A, B, C, ..., Z, AA, AB, ...`) or numeric (`01, 02, ...`); configured per-organisation in `organisation.settings.revision_scheme`.

**Testing**:
- Unit: `next_revision_code("A", scheme="alpha") == "B"`; `next_revision_code("Z", "alpha") == "AA"`.
- Unit: `next_revision_code("01", "numeric") == "02"`.
- Unit: Pydantic schema rejects `item_type="invalid"` with enum error.
- Integration: creating an item assigns the next number from the per-org counter; second item gets `P-00002`.
- Integration: `UNIQUE(organisation_id, number)` violation raises HTTP 409.

#### 2.2 — Property Definitions & Item Property Values

**What**: Per-tenant property catalogue plus normalised value storage for typed custom attributes.

**Design**: Tables from Suggestion 1; the service layer validates that `value_*` columns match `property_definition.data_type` (only one populated per row). Property names are case-insensitive unique per organisation.

Properties may carry an `iec_61360_id` linking to a seeded IEC 61360 reference list (load via `scripts/seed_iec61360.py` from public IEC CDD subset).

**Testing**:
- Unit: setting `value_number` on a `data_type="string"` property raises `ValueError`.
- Integration: bulk-setting 10 properties for an item revision and reading them back via `/items/{id}/revisions/{rev}/properties` returns all 10.
- Integration: changing a property definition's `data_type` after values exist is rejected with HTTP 409.

#### 2.3 — Item REST API

**What**: `/api/v1/items`, `/api/v1/items/{id}`, `/api/v1/items/{id}/revisions` endpoints.

**Design**:
- `POST /api/v1/items` — body: `{number?, name, description?, item_type, uom, category_id?, make_or_buy, extended_attrs?}`. Returns 201 with full item; auto-creates revision `A` in `in_work` status.
- `GET /api/v1/items?q=...&category_id=...&lifecycle_phase=...&page=...&size=...` — cursor-paginated list (50 max).
- `GET /api/v1/items/{id}` — full item plus latest released revision summary.
- `PATCH /api/v1/items/{id}` — updates allowed only on the latest in-work revision's metadata, not historical data.
- `POST /api/v1/items/{id}/revisions` — body `{from_revision_id?, release_notes?}`. Creates a new revision in `in_work` state; old revision moves to `superseded` once new one is `released`.
- `POST /api/v1/items/{id}/revisions/{rev}/transition` — body `{to_status, reason?}`. Validates allowed state transitions; emits `event_outbox` row.

All write endpoints require permission `item.write`; release transitions require `change.approve`.

**Testing**:
- Unit: state machine matrix — for every (current, target) pair, allowed/disallowed matches the documented matrix.
- API: `POST /items` with minimal body returns 201, has an `id`, `number`, and an auto-created revision `A`.
- API: `GET /items?q=widget` returns items whose name or number matches via trigram index.
- API: transitioning `in_work → released` without `change.approve` returns 403; with permission returns 200 and sets `released_at`.
- API: pagination — second page does not overlap first; cursor is stable across writes within the same window.

---

## Phase 3: BOM Management & Where-Used

### Purpose

Implement the multi-level Bill of Materials capability — the single most important PLM feature. Engineers can build EBOM/MBOM/SBOM structures, compare BOM revisions, find where a part is used at any level, and detect circular references. The `rm_where_used` projection eliminates expensive recursive CTEs on the hot read path. After this phase the system can answer the foundational PLM question: "What contains this part?"

### Tasks

#### 3.1 — BOM, BOM Line Tables & Indexes

**What**: Migration + ORM for `bom`, `bom_line`, projection `rm_where_used`.

**Design**: Tables from Suggestion 1 augmented per Suggestion 3:

```sql
ALTER TABLE bom ADD COLUMN manufacturing_attrs JSONB DEFAULT '{}'; -- ISA-95 routing data
ALTER TABLE bom_line ADD COLUMN ecad_attrs JSONB DEFAULT '{}';     -- IPC-2581 placement
ALTER TABLE bom_line ADD COLUMN extended_attrs JSONB DEFAULT '{}';

-- From Suggestion 4 — materialised where-used
CREATE TABLE rm_where_used (
    child_item_id   UUID NOT NULL,
    parent_item_id  UUID NOT NULL,
    parent_revision_id UUID,
    bom_type        VARCHAR(20) NOT NULL,
    quantity_aggregate NUMERIC(12,4) NOT NULL,
    level           INT NOT NULL,
    path            TEXT NOT NULL,
    organisation_id UUID NOT NULL,
    PRIMARY KEY (child_item_id, parent_item_id, bom_type)
);
CREATE INDEX idx_rm_wu_child_org ON rm_where_used(organisation_id, child_item_id);
```

`rm_where_used` is maintained by an ARQ worker (`workers/where_used_projector.py`) subscribed to `bom_line.*` events from the outbox.

**Testing**:
- Unit: composite primary key prevents duplicates.
- Integration: inserting a BOM and a single line, the projector populates one `rm_where_used` row.
- Integration: a 3-level BOM (top → sub → leaf) populates 5 `rm_where_used` rows (sub→top, leaf→sub, leaf→top, plus base self-links per spec).

#### 3.2 — BOM Construction & Validation Service

**What**: `services/boms.py` exposing operations: create BOM, add/update/remove line, validate, clone-as-new-revision.

**Design**:

```python
class BomService:
    async def create_bom(self, item_revision_id: UUID, bom_type: str, *, actor: Principal) -> Bom: ...
    async def add_line(self, bom_id: UUID, *, child_item_id: UUID, quantity: Decimal, uom: str,
                       ref_designator: str | None = None, find_number: str | None = None,
                       sort_order: int | None = None, ecad_attrs: dict | None = None,
                       actor: Principal) -> BomLine: ...
    async def remove_line(self, line_id: UUID, *, actor: Principal) -> None: ...
    async def validate(self, bom_id: UUID) -> list[BomValidationIssue]: ...
    async def clone(self, source_bom_id: UUID, target_revision_id: UUID, *, actor: Principal) -> Bom: ...
```

Validation rules (each rule -> `BomValidationIssue(severity, code, message, line_id?)`):
- `BOM_CYCLE` — adding a line that would create a cycle (DFS check via `rm_where_used`).
- `CHILD_OBSOLETE` — child item in `obsolete` lifecycle.
- `CHILD_NOT_RELEASED` — child has no released revision and parent is being released.
- `QTY_ZERO` — quantity ≤ 0.
- `UOM_MISMATCH` — child item's master UOM differs from line UOM without conversion.
- `DUPLICATE_REFDES` — same reference designator appears on two lines.

State transitions on the BOM's owning `item_revision`:
- Adding/removing lines allowed only when parent revision is `in_work`.
- Releasing the parent revision triggers full BOM validation; any `ERROR`-severity issue blocks release.

**Testing**:
- Unit: cycle detection — `A → B → A` returns `BOM_CYCLE` issue.
- Unit: `validate()` on a clean BOM returns empty list.
- Unit: adding a line to a `released` parent raises `IllegalStateError`.
- Integration: clone-as-new-revision produces a BOM with the same lines but new `bom.id` and new `item_revision_id`.

#### 3.3 — BOM REST API & Diff

**What**: `/api/v1/items/{id}/revisions/{rev}/boms`, `/boms/{id}/lines`, `/boms/{id}/diff?against=...`, `/items/{id}/where-used`.

**Design**:
- `GET /api/v1/items/{id}/where-used?bom_type=ebom&max_level=20` — reads from `rm_where_used`; returns list of `{parent_item_id, parent_number, parent_name, level, quantity_aggregate, path}`.
- `GET /api/v1/boms/{id}/lines?expand=true` — `expand=true` returns the full multi-level structure as nested JSON; `expand=false` returns single-level rows.
- `GET /api/v1/boms/{old_id}/diff?against={new_id}` — returns:
  ```json
  {
    "added":    [{"child_item_id": "...", "quantity": 2, ...}],
    "removed":  [{"child_item_id": "...", "quantity": 1, ...}],
    "changed":  [{"child_item_id": "...", "old_quantity": 1, "new_quantity": 3}],
    "summary":  {"added": 4, "removed": 2, "changed": 1}
  }
  ```

**Testing**:
- API: `GET where-used` for a part used in 3 assemblies returns 3 entries with correct levels.
- API: `diff` of identical BOMs returns all-empty arrays.
- API: `diff` with one added, one removed, one changed quantity returns the correct categorisation.
- API: `expand=true` on a 4-level BOM returns nested tree with `children` arrays.

#### 3.4 — Where-Used Projection Worker

**What**: ARQ worker that subscribes to BOM events from outbox and incrementally updates `rm_where_used`.

**Design**:
- Worker registered as ARQ task `update_where_used(outbox_id: int)`.
- For `BomLineAdded`: insert direct edge (level=1), then walk up via `rm_where_used` ancestors of the parent to create transitive edges.
- For `BomLineRemoved`: delete direct edge; recompute transitive edges affected (use ancestor + descendant subgraph for incremental delete).
- For `BomLineUpdated` with quantity change: update `quantity_aggregate` along all paths through the line.
- Idempotent: worker logs the last-applied outbox id per projection in `projection_checkpoint`.

**Testing**:
- Unit: applying `BomLineAdded` then `BomLineRemoved` returns to empty `rm_where_used`.
- Integration: simulate 1000 BomLineAdded events; checkpoint advances to highest id; rerunning replays nothing.
- Integration: deleting a mid-level assembly correctly removes only its transitive paths, not unrelated ones.

---

## Phase 4: Engineering Change Management (ECR → ECO)

### Purpose

Deliver the workflow that distinguishes a real PLM from a parts spreadsheet: structured Engineering Change Requests, Engineering Change Orders, multi-step approvals, affected-item linking, FDA 21 CFR Part 11 electronic signatures, and a full audit trail. After this phase a regulated manufacturer can run an auditable change cycle from problem identification to released revision.

### Tasks

#### 4.1 — Change Request, Change Order, Affected Items, Approval Steps

**What**: Migrations + ORM + Pydantic schemas for `change_request`, `change_order`, `change_affected_item`, `approval_step`.

**Design**: Tables from Suggestion 1, with added JSONB fields:

```sql
ALTER TABLE change_order ADD COLUMN regulatory_attrs JSONB DEFAULT '{}';
-- ISO 13485 design change records, AS9100 configuration audit metadata
ALTER TABLE change_request ADD COLUMN extended_attrs JSONB DEFAULT '{}';
```

State machines:
- ECR: `draft → submitted → under_review → (approved | rejected | withdrawn)`.
- ECO: `draft → pending_approval → (approved → in_implementation → implemented) | rejected | cancelled`.

Numbering: per-organisation sequence `ECR-{:06d}` and `ECO-{:06d}` driven by dedicated counter tables.

OSLC CM mapping documented in `docs/api-design.md`: each ECO state maps to an OSLC `oslc_cm:State` URI for future OSLC interop.

**Testing**:
- Unit: illegal transition `draft → implemented` raises `IllegalStateError`.
- Unit: an ECO with zero `change_affected_item` rows cannot leave `draft`.
- Integration: creating an ECR auto-numbers to `ECR-000001`; second creates `ECR-000002`.

#### 4.2 — Approval Workflow Engine

**What**: Configurable approval routing per `change_type` and per organisation; supports parallel and sequential steps; integrates with electronic signatures.

**Design**:

```python
class ApprovalRouteDefinition(BaseModel):
    change_type: Literal["eco", "mco", "deviation", "waiver"]
    steps: list[ApprovalStepDef]

class ApprovalStepDef(BaseModel):
    step_order: int
    role_required: str       # e.g., "engineering_manager"
    is_parallel: bool = False  # parallel steps share step_order
    auto_advance: bool = False
    requires_signature: bool = True
```

- Stored per organisation in `approval_route(organisation_id, change_type, definition jsonb)`.
- Default seeded route for ECO: step 1 Engineering Manager, step 2 Quality Manager, step 3 Manufacturing Engineer.
- On `POST /changes/{eco_id}/submit`: materialise pending `approval_step` rows from the route definition.
- On `POST /changes/{eco_id}/approve` (called by an approver):
  1. Locate the next pending step assigned to a role the actor holds.
  2. Validate signature payload (signer's password re-entered → re-authenticated via OIDC step-up or by re-verifying current JWT freshness).
  3. Insert `electronic_signature` row + `approval_step.status = approved`.
  4. If all steps complete → emit `ChangeOrderApproved` event → trigger implementation worker.
- On `POST /changes/{eco_id}/reject`: terminal — ECO → `rejected`; downstream affected items unaffected.

**Testing**:
- Unit: parallel steps (same `step_order`) all must complete before progression.
- Integration: approving as a user without the required role returns 403.
- Integration: signing twice for the same step is idempotent (single signature row).
- Integration: rejecting at step 2 of 3 leaves step 3 pending=false and ECO=rejected.

#### 4.3 — Electronic Signatures (FDA 21 CFR Part 11)

**What**: Append-only `electronic_signature` table; signing helper that captures signer name+title from current user, IP, user agent, reason; verification on read.

**Design**: Schema from Suggestion 1. Additional:
- Signature trigger validates the JWT was minted within the last 5 minutes (forces re-auth for signing); otherwise returns 401 with `code=reauth_required`.
- Signing payload includes `meaning`, `reason`, `entity_type`, `entity_id`.
- No UPDATE/DELETE permitted at the DB level: `REVOKE UPDATE, DELETE ON electronic_signature FROM plm_app`.
- A daily worker generates a hash chain over the day's signatures and stores a Merkle root in `signature_hash_chain(date, root_hash, prev_root_hash)` for tamper detection.

**Testing**:
- Integration: signing succeeds, returns the signature id; attempting UPDATE via raw SQL fails permission denied.
- Unit: hash chain `H(today) = SHA256(prev_root || ordered_signature_ids)` is deterministic for the same input.
- Integration: tampering with a signed row (via superuser) breaks the chain — the verification job flags the mismatch.

#### 4.4 — Change REST API & Affected-Items Linking

**What**: Endpoints to draft, submit, approve, reject, withdraw changes; manage affected items; query change history per item.

**Design**:
- `POST /api/v1/changes/requests` — create ECR draft.
- `POST /api/v1/changes/requests/{id}/submit` — transition to `submitted`.
- `POST /api/v1/changes/orders` — create ECO from approved ECR(s) or standalone.
- `POST /api/v1/changes/orders/{id}/affected-items` — body `[{item_id, from_revision_id?, to_revision_id?, disposition, notes?}]`.
- `POST /api/v1/changes/orders/{id}/submit` — materialise approval steps.
- `POST /api/v1/changes/orders/{id}/approve` — body `{reason, signature_password}` (signature payload). Requires reauth.
- `GET /api/v1/items/{id}/change-history` — chronological list of ECOs that affected this item.

**Testing**:
- API: full happy path — draft ECR → submit → approve → create ECO → add affected items → submit → 3 approvals → implemented. Each step returns expected status.
- API: querying change history returns ECOs ordered by `effective_date DESC`.

#### 4.5 — Implementation Worker

**What**: On `ChangeOrderApproved`, automatically transitions affected items' revisions (`in_work → released` for new revs; previous → `superseded`).

**Design**: ARQ task `implement_change_order(eco_id)`:
1. Load all `change_affected_item` rows.
2. For each `disposition='revise'`:
   a. Ensure `to_revision_id` is `in_work`; transition to `released`.
   b. Set previous released revision → `superseded`.
   c. Set `released_by = eco.approved_by`, `released_at = now()`.
3. For `disposition='obsolete'`: set `item.lifecycle_phase='obsolete'`.
4. Set ECO status → `implemented`.
5. Emit `ChangeOrderImplemented` event for webhook fan-out.

**Testing**:
- Integration: a 5-affected-item ECO implementation transitions all 5 atomically in a transaction.
- Integration: if any item transition fails (e.g., revision already released), the entire job rolls back and ECO stays `approved`.

---

## Phase 5: Document Management & Object Storage

### Purpose

Add document control: typed document records, revision history, file uploads to S3-compatible storage with SHA-256 integrity, item-to-document linking, electronic signatures on document releases, and access control. After this phase the system can serve as the Design History File for ISO 13485 medical device customers.

### Tasks

#### 5.1 — Document & Document Revision Tables

**What**: Migrations + ORM for `document`, `document_revision`, `item_document`.

**Design**: Schema from Suggestion 1. State machine: `in_work → in_review → released → superseded → obsolete`. Document numbering per organisation `DOC-{:06d}` with configurable prefix per `doc_type` (e.g., `SPEC-`, `DWG-`, `WI-`).

**Testing**: as Phase 2 patterns; numbering counter; state machine matrix.

#### 5.2 — S3 Object Storage Layer

**What**: `lib/storage.py` providing async upload/download/presigned-url operations against any S3-compatible endpoint.

**Design**:

```python
class ObjectStorage(Protocol):
    async def put_object(self, key: str, body: AsyncIterator[bytes], *,
                         content_type: str, sha256: str | None = None) -> ObjectMetadata: ...
    async def get_object(self, key: str) -> AsyncIterator[bytes]: ...
    async def presign_get(self, key: str, *, ttl_seconds: int = 900) -> str: ...
    async def presign_put(self, key: str, *, ttl_seconds: int = 900) -> str: ...
    async def delete_object(self, key: str) -> None: ...
```

- S3 key layout: `tenants/{org_id}/documents/{doc_id}/{rev_id}/{filename}`.
- Server computes SHA-256 streaming during upload; persisted to `document_revision.checksum_sha256`.
- Max file size 2 GiB (configurable per tenant); enforced via `Content-Length` precheck.
- ClamAV scanning hook in worker (optional, off by default in MVP).

**Testing**:
- Integration (MinIO in docker-compose.test.yml): upload a 10 MiB random blob, download, verify byte-identical; checksum matches.
- Unit: presigned URL contains the expected expiry parameter.

#### 5.3 — Document Upload & Release API

**What**: Endpoints to create documents, upload revision files (multipart or presigned PUT), release them.

**Design**:
- `POST /api/v1/documents` — creates document record + initial revision `A` in `in_work`.
- `POST /api/v1/documents/{id}/revisions/{rev}/upload` — accepts multipart upload; streams to S3; updates revision metadata. Or returns presigned PUT URL when `?direct=true`.
- `POST /api/v1/documents/{id}/revisions/{rev}/transition` — `in_work → in_review → released` with signature payload required at `released`.
- `GET /api/v1/documents/{id}/revisions/{rev}/download` — issues presigned GET (`302` redirect) or streams via API for tenants with `direct_download=false`.
- `POST /api/v1/items/{id}/revisions/{rev}/documents` — link a document revision to an item revision with a `link_type`.

**Testing**:
- API: upload + download e2e returns same bytes.
- API: releasing without recent reauth returns 401 with `reauth_required`.
- API: linking a `superseded` document revision returns 409.

#### 5.4 — Document-Aware Audit Log

**What**: Every document download is logged (`audit_log` entry with action=`download`); supports e-discovery in regulated industries.

**Design**:
- `audit_log` table from Suggestion 1; partitioned monthly via `pg_partman` or manual ALTER (initial implementation uses a single table, partitioned in Phase 10).
- `audit/log.py` middleware records `create | update | delete | download | release | sign | reject | approve` actions.

**Testing**:
- Integration: downloading a document inserts an `audit_log` row with action=`download`, correct entity_id, and the requestor's user_id.

---

## Phase 6: Supplier, Manufacturer Parts & Compliance Foundation

### Purpose

Add suppliers, manufacturer parts, and the compliance reference data (substances, regulations, conflict minerals). After this phase a part can have one or more manufacturer parts attached, material declarations can be recorded against revisions, and the system has the data foundation needed for the AI-powered compliance screening of Phase 8.

### Tasks

#### 6.1 — Supplier & Manufacturer Part Tables

**What**: Migrations + ORM + REST API for `supplier` and `manufacturer_part`.

**Design**: Schema from Suggestion 1. Add JSONB `extended_attrs` on both tables for industry-specific fields (e.g., `qualification_status`, `audit_score`).

API:
- `POST /api/v1/suppliers`, `GET/PATCH/DELETE` standard.
- `POST /api/v1/items/{id}/manufacturer-parts` — add MPN; status defaults to `active`.
- `GET /api/v1/items/{id}/manufacturer-parts?status=preferred,active`.

**Testing**:
- API: an item with two manufacturer parts (one `preferred`, one `alternate`) returns the preferred first when sorted.

#### 6.2 — Compliance Reference Data & Seeders

**What**: `compliance_regulation` and `substance` tables seeded with REACH SVHC list, RoHS restricted substances, and 3TG+Cobalt conflict minerals.

**Design**:
- `scripts/seed_substances.py` loads a versioned snapshot of the ECHA REACH SVHC candidate list (CSV in `data/reach_svhc_2026Q1.csv`) and RoHS Annex II restricted substances.
- Seeders run automatically on `alembic upgrade` via a data migration; idempotent.
- `compliance_regulation` rows seeded for: `reach`, `rohs`, `cmrt` (Dodd-Frank), `prop65`, `tsca`, `weee`.

**Testing**:
- Integration: post-migration `SELECT COUNT(*) FROM substance WHERE is_svhc = true` ≥ 200 (matches snapshot size).
- Unit: seeder is idempotent — running twice does not insert duplicates.

#### 6.3 — Item Material Declarations API

**What**: Endpoints to record `item_material_declaration` rows per item revision.

**Design**:
- `POST /api/v1/items/{id}/revisions/{rev}/material-declarations` — body `[{substance_id|cas_number, concentration_ppm, weight_grams, homogeneous_material, exemption_code?}]`.
- `GET /api/v1/items/{id}/revisions/{rev}/compliance` — returns current compliance flags computed inline (REACH=clean/SVHC, RoHS=compliant/restricted/exempt, CMRT=conformant/active/unknown).

Compliance computation is a pure function over `item_material_declaration` joined with `substance` flags; lives in `services/compliance.py::compute_status()`.

**Testing**:
- Unit: declaring an SVHC substance >0.1% w/w returns `reach: svhc_above_threshold`.
- Unit: declaring an RoHS-restricted substance with a valid `exemption_code` returns `rohs: exempt`.
- Integration: declaration triggers an `event_outbox` row of type `MaterialDeclared` consumed by the compliance projector.

#### 6.4 — Conflict Minerals & CMRT Endpoint

**What**: `conflict_mineral_report` table + endpoint to record smelter-level disclosures.

**Design**: Schema from Suggestion 1. CMRT export endpoint `GET /api/v1/exports/cmrt?item_ids=...&format=csv` produces a CSV matching the RMI CMRT 6.31 template column order (deferred full template generation to Phase 10).

**Testing**:
- Integration: posting a smelter declaration and exporting CMRT CSV returns rows with smelter name, country, and RMAP status correctly mapped.

---

## Phase 7: CAD & ERP Connectors

### Purpose

Connect the PLM to the engineering and enterprise systems it must coexist with. Deliver STEP AP242 and IPC-2581 import workers, Onshape and SOLIDWORKS connectors, and bidirectional ERP sync for SAP S/4HANA (OData v4) and NetSuite. After this phase, an engineer can push a BOM from CAD into the PLM and the released BOM can flow into the ERP material master.

### Tasks

#### 7.1 — STEP AP242 Importer (ISO 10303)

**What**: Background worker that parses uploaded STEP AP242 files and populates items + BOM.

**Design**:
- ARQ task `import_step(document_revision_id)` triggered when a document with `doc_type='cad_model'` and mime `application/step` is uploaded.
- Uses `python-occ-core` (OpenCascade) to parse product structure (`PRODUCT_DEFINITION`, `NEXT_ASSEMBLY_USAGE_OCCURRENCE`).
- Matching strategy: tries item number lookup, then GTIN, then creates a new item with auto-numbered `STEP-import-XXXX` placeholder name awaiting engineer review.
- Output: a draft BOM linked to the parent item revision; status `in_work`; `extended_attrs.step_import = {file_id, imported_at, ap242_version}`.
- Idempotent: re-importing the same file (same SHA-256) is a no-op; explicit `?force=true` flag required to re-import.

**Testing**:
- Integration: import the sample fixture `tests/fixtures/step/simple-bracket.stp` (3 parts in 1 assembly). After processing: 3 items created (or matched), 1 BOM with 2 lines.
- Unit: matching strategy prefers existing item number over GTIN over auto-create.

#### 7.2 — IPC-2581 Importer

**What**: Worker that parses IPC-2581 XML files and creates electronics BOMs with PCB placement data.

**Design**:
- ARQ task `import_ipc2581(document_revision_id)`.
- Uses `lxml` to parse IPC-2581 `<LogicalNet>` and `<Component>` elements.
- Populates `bom_line.ecad_attrs = {"layer": "TOP", "x_mm": 12.5, "y_mm": 8.3, "rotation_deg": 90, "package": "0603"}`.
- Maps IPC-2581 part numbers to PLM items via supplier MPN lookup → falls back to auto-create.

**Testing**:
- Integration: import the sample `tests/fixtures/ipc2581/simple-pcb.cvg` (5 components). 5 bom lines with `ecad_attrs.layer` populated correctly.

#### 7.3 — Onshape Connector

**What**: A pluggable connector that authenticates to Onshape, fetches a document's BOM, and creates/updates PLM items and a BOM.

**Design**:
- `integrations/cad/onshape.py` wraps the `onshape-clients` SDK with API key + secret credentials.
- Endpoint `POST /api/v1/integrations/onshape/sync` — body `{onshape_document_id, onshape_workspace_id, target_item_id?}` triggers an ARQ job `sync_onshape(...)`.
- Job fetches Onshape's `Part Studio → Parts` and `Assembly → Instances`, maps to PLM items via `extended_attrs.onshape.{document_id, part_id}`.
- Webhook receiver `POST /api/v1/integrations/onshape/webhook` for change notifications; webhook validation via HMAC signature.

**Testing**:
- Integration (mocked Onshape SDK): sync a 3-part assembly creates 3 items and one BOM.
- Integration: webhook with invalid HMAC returns 401, no job enqueued.

#### 7.4 — SOLIDWORKS Plugin (out-of-process)

**What**: A standalone SOLIDWORKS add-in (separate repo subdirectory `clients/solidworks-addin/`) that pushes BOMs to the PLM via the REST API.

**Design**:
- C#/.NET SOLIDWORKS add-in (built with Visual Studio); not part of the Python server.
- Provides a "Push to PLM" ribbon button that:
  1. Extracts the assembly BOM via SolidWorks API.
  2. Authenticates against PLM with a configured API token.
  3. POSTs to `/api/v1/items` (per part) and `/api/v1/boms` with deduplication via `extended_attrs.solidworks.part_id`.
- This phase delivers the *server-side* support (deduplication keys, idempotency keys on POST) and a minimal C# skeleton; full add-in polish is post-MVP.

**Testing**:
- Server-side: API contract test — POST with `Idempotency-Key` header twice returns the same item id; second call is a no-op write.

#### 7.5 — SAP S/4HANA ERP Connector (OData v4)

**What**: Bidirectional sync between PLM items and SAP Material Master via OData.

**Design**:
- `integrations/erp/sap_s4hana.py` wraps an `httpx`-based OData client.
- Outbound: when an ECO transitions to `implemented`, the affected items are pushed to SAP `A_Product` and `A_ProductBOM` entity sets.
- Inbound: nightly poll of `A_Product?$filter=LastChangeDateTime gt {watermark}` updates `manufacturer_part.lead_time_days` and `unit_cost` (stored in `extended_attrs.cost`).
- Mapping rules in `config/sap_mapping.yaml`:
  ```yaml
  item.number       -> A_Product.Product
  item.name         -> A_Product.ProductName
  item.uom          -> A_Product.BaseUnit
  bom.bom_type=mbom -> A_ProductBOM.BillOfMaterialUsage=1 (Production)
  ```

**Testing**:
- Integration (mocked OData): an `ItemReleased` event posts the expected JSON body to `A_Product`.
- Integration: nightly poll handles a 429 response by backing off via configured retry policy.

#### 7.6 — NetSuite ERP Connector

**What**: Same shape as SAP, against NetSuite SuiteTalk REST.

**Design**: `integrations/erp/netsuite.py`; OAuth 1.0a TBA (token-based auth) per NetSuite requirements; item/BOM mapping documented per SAP pattern.

**Testing**: parity with SAP test suite.

---

## Phase 8: AI-Native Capabilities

### Purpose

Deliver the differentiating features that justify the "AI-native" positioning: change impact analysis, natural-language search across the product knowledge graph, intelligent component substitution, and real-time automated REACH/RoHS/CMRT screening. After this phase the PLM crosses from "open-source equivalent of Arena" to "AI-native and ahead of incumbents."

### Tasks

#### 8.1 — Pluggable LLM Provider

**What**: Abstract `LLMProvider` interface with Anthropic, OpenAI, Ollama, and Stub (deterministic for tests) implementations.

**Design**:

```python
class LLMProvider(Protocol):
    name: str
    async def complete(self, *, system: str, messages: list[Message],
                       max_tokens: int, temperature: float = 0.2,
                       tools: list[Tool] | None = None) -> Completion: ...
    async def embed(self, texts: list[str]) -> list[list[float]]: ...

class Completion(BaseModel):
    text: str
    tool_calls: list[ToolCall] = []
    usage: TokenUsage
```

- Selection by `settings.llm_provider`.
- Stub provider returns canned responses keyed by hashed input; allows deterministic unit tests.

**Testing**:
- Unit: stub provider returns fixed response for fixed input.
- Integration (live, optional, skipped in CI without `ANTHROPIC_API_KEY`): Anthropic provider answers a trivial prompt.

#### 8.2 — Embedding Indexer & Semantic Search

**What**: Background indexer that embeds items, documents, and BOM nodes into `pgvector`; `/search` endpoint that supports hybrid keyword + vector queries.

**Design**:
- Migration adds:
  ```sql
  CREATE TABLE search_embedding (
      id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
      organisation_id UUID NOT NULL,
      entity_type VARCHAR(50) NOT NULL,  -- 'item', 'document', 'bom_line'
      entity_id   UUID NOT NULL,
      revision_id UUID,
      content_hash VARCHAR(64) NOT NULL,
      content     TEXT NOT NULL,
      embedding   vector(1536) NOT NULL,
      indexed_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
      UNIQUE(entity_type, entity_id, revision_id)
  );
  CREATE INDEX ON search_embedding USING ivfflat (embedding vector_cosine_ops) WITH (lists = 100);
  ```
- ARQ worker `embedding_indexer` subscribes to outbox events: `ItemUpdated`, `DocumentReleased`, `BomLineAdded`.
- Content template per entity type defined in `services/search.py::build_index_content()`.
- API `GET /api/v1/search?q=...&types=item,document&limit=20`:
  1. Embed the query.
  2. Hybrid score: 0.6 * cosine(embedding) + 0.4 * `ts_rank(content_tsvector, query_tsquery)`.
  3. Return top N with `entity_type`, `entity_id`, `score`, `snippet`.

**Testing**:
- Unit: `build_index_content(item)` includes number, name, description, properties.
- Integration (stub provider returns deterministic embedding): query for "stainless screw M3" surfaces the item with `name="Stainless steel screw M3x10"` above a less-relevant item.

#### 8.3 — AI-Assisted Change Impact Analysis

**What**: Given a proposed ECO, return the full set of affected assemblies, documents, test cases, and downstream work orders with reasoning.

**Design**:
- Endpoint `POST /api/v1/changes/orders/{id}/impact-analysis` triggers ARQ job `analyse_impact(eco_id)` which:
  1. Gathers structural impact: queries `rm_where_used` for each affected item; collects linked documents; collects open NCRs/CAPAs referencing the items.
  2. Builds a prompt:
     ```
     SYSTEM: You are a PLM impact analyst. Given a structured snapshot of a proposed engineering change, classify each impacted entity by risk (low/medium/high) and propose mitigations.
     USER: <JSON snapshot: affected_items, where_used, linked_documents, open_quality_events, recent_change_history>
     ```
  3. Invokes the LLM with tool definitions: `query_bom_path`, `get_item_revisions`, `get_open_changes`.
  4. Stores result in `change_impact_analysis(eco_id, analysis_id, structured_json, llm_response_text, model, tokens_used, generated_at)`.
- `GET /api/v1/changes/orders/{id}/impact-analysis` returns latest analysis.

**Testing**:
- Unit: snapshot builder excludes superseded/obsolete items.
- Integration (stub LLM): snapshot of a 5-item ECO produces a stored analysis with expected affected count.

#### 8.4 — Intelligent Component Substitution

**What**: Given an item flagged EOL or non-compliant, recommend alternatives ranked by compatibility, supply availability, and compliance status.

**Design**:
- Endpoint `POST /api/v1/items/{id}/substitution-recommendations` returns:
  ```json
  {
    "candidates": [
      {
        "item_id": "...",
        "score": 0.92,
        "reasons": ["IEC 61360 class match", "Cheaper by 8%", "Lead time 4d shorter"],
        "compliance": {"reach": "clean", "rohs": "compliant"},
        "manufacturer_parts": [{"mpn": "...", "supplier_name": "..."}]
      }
    ]
  }
  ```
- Candidate generation:
  1. Filter `item` to same `category_id` and similar IEC 61360 properties.
  2. Re-rank with vector similarity over property descriptions.
  3. Filter out `end_of_life`, `obsolete`, or REACH/RoHS-violating items.
  4. LLM call ranks the top 50 and produces human-readable reasons.

**Testing**:
- Integration (stub LLM): for a known EOL part, the recommendation includes a known-good alternative with `score > 0.7` and excludes the EOL item itself.

#### 8.5 — Real-Time Compliance Screening

**What**: Whenever a BOM line is added, run automatic REACH/RoHS/CMRT screening synchronously and return any violations as part of the API response.

**Design**:
- `services/compliance.py::screen_on_add_line(item_id)` runs in the same request:
  1. Compute compliance for the added item via existing `compute_status`.
  2. If `svhc_above_threshold` or `rohs_restricted_no_exemption`: append a non-blocking warning to the response body and emit `ComplianceViolationDetected` event.
- Optional async deep screening: ARQ job re-runs whole-BOM screening when an item's declarations change, updating `rm_compliance_status`.

**Testing**:
- API: adding a BOM line with an SVHC child returns 201 plus a `warnings: [{code: "REACH_SVHC", ...}]` body.
- Integration: changing a substance's `is_svhc=true` re-screens all BOMs containing items declaring that substance.

#### 8.6 — MCP Server

**What**: Standalone MCP server exposing PLM tools (search parts, query BOM, check compliance, draft ECR) for Claude and other AI agents.

**Design**:
- `src/plm/mcp/server.py` runs as a separate process (or as a worker subcommand `plm mcp serve`) using the official Python MCP SDK.
- Tools exposed:
  - `search_parts(query, types?)` → calls `/api/v1/search`.
  - `get_item(item_id)` → calls `/api/v1/items/{id}`.
  - `get_bom(item_id, bom_type)` → calls `/api/v1/boms/...`.
  - `where_used(item_id)` → calls `/api/v1/items/{id}/where-used`.
  - `check_compliance(item_id)` → calls compliance API.
  - `draft_change_request(title, description, affected_item_ids)` → calls `POST /api/v1/changes/requests` as the configured service account.
- Resources exposed: `plm://items/{id}`, `plm://boms/{id}`, `plm://changes/{id}` (read-only canonical URIs).
- Authentication: each MCP server instance configured with a long-lived API token; per-session principal optional via header.

**Testing**:
- Integration: an MCP client lists tools, sees the 6 expected tools with correct schemas.
- Integration: invoking `search_parts` returns search hits formatted per MCP content spec.

---

## Phase 9: QMS, Supplier Portal, Webhooks & Minimal UI

### Purpose

Cover the v1.1 "Should-have" features: a Quality Management module (NCR, CAPA, supplier corrective actions), a supplier-facing collaboration portal for BOM sharing and qualifications, robust webhook delivery, and a minimal React UI making the platform usable without Swagger UI. After this phase the PLM has feature parity with Arena PLM at the SMB end of the market.

### Tasks

#### 9.1 — NCR & CAPA

**What**: Tables, ORM, API for `non_conformance_report` and `capa`.

**Design**: Schema from Suggestion 1; CAPA state machine `open → investigation → action_plan → implementation → verification → closed`. NCR-to-CAPA link via `capa.ncr_id`. Hooks to ECO: a CAPA's "action plan" step may create a draft ECR with `extended_attrs.source_capa_id`.

**Testing**: CRUD + state machine matrix; integration test for CAPA→ECR draft creation.

#### 9.2 — Supplier Portal (Limited External Access)

**What**: A scoped login mode for suppliers allowing them to view BOMs shared with them, submit material declarations, and respond to qualification requests.

**Design**:
- Supplier users carry a `supplier_user(user_id, supplier_id, can_submit_declarations, can_acknowledge_changes)` row.
- A separate router `/api/v1/portal/...` with stricter RLS: queries filtered both by `organisation_id` AND by `supplier_id` via a second GUC `app.current_supplier`.
- Shared BOM: a `shared_bom(bom_id, supplier_id, shared_at, expires_at)` record grants read access.
- Endpoints:
  - `GET /api/v1/portal/shared-boms`
  - `POST /api/v1/portal/material-declarations`
  - `POST /api/v1/portal/qualification-responses`

**Testing**:
- Integration: supplier user cannot list items they were not granted access to.
- Integration: posting a declaration on behalf of a part the supplier supplies updates the manufacturer's material declaration record.

#### 9.3 — Webhook Dispatcher

**What**: Outbound webhook delivery with retries, signing, and per-tenant subscription management.

**Design**:
- `webhook_subscription(id, organisation_id, url, secret, event_types text[], status, created_at)` table.
- ARQ task `dispatch_webhook(outbox_id)` reads outbox events, looks up matching subscriptions, POSTs with `X-PLM-Signature: sha256=<hmac>` header.
- Retry schedule: exponential 1m, 5m, 30m, 2h, 12h; abandon after 5 failures and surface in `webhook_delivery_failures`.

**Testing**:
- Integration: a webhook subscription receives the matching event; signature header validates with the secret.
- Integration: 3 consecutive 500 responses leave the delivery in retry; 5th failure marks abandoned.

#### 9.4 — Minimal React Frontend

**What**: SPA covering: login, item browser, BOM tree viewer with diff, change order inbox with approvals, document viewer, supplier portal.

**Design**:
- Vite + React 18 + TypeScript + TanStack Router + TanStack Query + shadcn/ui components.
- Auth via redirect to FastAPI `/auth/login`; SPA reads JWT from secure cookie.
- API client auto-generated from OpenAPI spec via `openapi-typescript-codegen`.
- Routes: `/items`, `/items/:id`, `/items/:id/boms/:bomId`, `/changes/inbox`, `/changes/:id`, `/documents`, `/portal`.
- BOM tree uses `@tanstack/react-table` with row virtualisation for large assemblies.
- Deployed as static assets served by FastAPI in production via `StaticFiles` mount.

**Testing**:
- Playwright e2e: login → create item → add BOM line → submit ECO → approve → see status update.

---

## Phase 10: Hardening, Observability, Packaging & DPP

### Purpose

Make the platform deployable, observable, secure, and ready for early enterprise pilots. Includes Helm chart, OpenTelemetry instrumentation, performance hardening (audit log partitioning, ivfflat tuning), security review checklist, and the Digital Product Passport (DPP) output for EU ESPR compliance.

### Tasks

#### 10.1 — Observability (OpenTelemetry)

**What**: Distributed traces, metrics, and structured logs across API, workers, and integrations.

**Design**:
- OpenTelemetry SDK + auto-instrumentation for FastAPI, SQLAlchemy, httpx, ARQ.
- Exporters: OTLP/HTTP to any backend (default Jaeger + Prometheus + Grafana in `docker-compose.yml`).
- Custom spans around: LLM calls (with model, tokens, latency), CAD imports, ERP sync, compliance screening.
- RED metrics for every API endpoint via middleware.

**Testing**: Smoke test confirms spans appear in Jaeger after a request; metrics endpoint `/metrics` returns Prometheus format.

#### 10.2 — Audit Log Partitioning & Hash Chain Verification

**What**: Convert `audit_log` and `event_outbox` to monthly partitions; nightly verifier job for signature hash chain.

**Design**: Use `pg_partman` extension for declarative partition management; pre-create 12 months ahead. Verifier job recomputes Merkle root for each day; alerts on mismatch.

**Testing**: Inserting rows into the partitioned table targets the correct partition; old partitions can be detached and exported.

#### 10.3 — Digital Product Passport (DPP) Output

**What**: Generate EU ESPR-compliant DPP JSON-LD for an item revision.

**Design**:
- Tables `digital_product_passport` and `dpp_material_composition` from Suggestion 1.
- `GET /api/v1/items/{id}/revisions/{rev}/dpp.jsonld` aggregates material declarations into a JSON-LD document conforming to the GS1 Digital Link DPP profile.
- `POST /api/v1/items/{id}/revisions/{rev}/dpp/publish` mints a GS1 Digital Link URI and stores it in `dpp_identifier`.

**Testing**: Snapshot test against a sample item with full material composition produces DPP JSON-LD matching a fixture (excluding timestamps).

#### 10.4 — Security Hardening

**What**: Apply OWASP API Top 10 checklist; rate limiting; secret rotation; CSP headers; dependency scanning.

**Design**:
- `slowapi` for per-tenant rate limits (e.g., 1000 req/min default, configurable).
- Trivy scan in CI for container images.
- `pip-audit` + Dependabot for dependency CVEs.
- Pen-test checklist documented in `docs/security.md`.

**Testing**: Negative tests for: SQL injection in filters, IDOR (cross-tenant entity access), JWT replay after revocation, file upload type confusion.

#### 10.5 — Helm Chart & K8s Deployment

**What**: Production-grade Helm chart deploying API, worker, MCP server, Postgres (external), Redis (external), MinIO (external).

**Design**:
- Chart deploys: `api` Deployment + Service + Ingress; `worker` Deployment; `mcp` Deployment; `migrations` Job; HPA on API by CPU + req/sec.
- Values reference external Postgres/Redis (RDS/ElastiCache) by URL; secrets via ExternalSecrets operator.
- ReadinessProbe on `/healthz?ready=true` validates DB + Redis + S3 reachability.

**Testing**: `helm install plm ./chart --dry-run --debug` succeeds; `ct lint` passes; on a kind cluster, `helm install plm` produces a working API after migrations.

#### 10.6 — Docs & Reference Implementation

**What**: Documentation site, `quickstart` guide, sample tenant data, postman collection.

**Design**:
- `docs/` rendered with MkDocs Material.
- Quickstart: `docker compose up → seed demo → open Swagger`.
- Postman collection exported from OpenAPI spec.
- ADRs documenting key choices (data model, AI provider, auth model).

**Testing**: Doc build runs in CI; broken-link checker passes.

---

## Phase Summary & Dependencies

```
Phase 1: Foundation & Identity                  [required by all]
   │
Phase 2: Item Master & Revisions                [requires 1]
   │
Phase 3: BOM & Where-Used                       [requires 2]
   │
Phase 4: Engineering Change Management          [requires 3]
   │
   ├── Phase 5: Documents & Object Storage      [requires 2; can parallel with 4]
   │
   ├── Phase 6: Supplier & Compliance Found.    [requires 2 and 3; can parallel with 4, 5]
   │
Phase 7: CAD & ERP Connectors                   [requires 3, 5, 6]
Phase 8: AI-Native Capabilities                 [requires 3, 4, 5, 6]
   │     (8.1 LLM provider can start as early as Phase 1)
   │
Phase 9: QMS, Supplier Portal, Webhooks, UI     [requires 4, 5, 6, 7, 8]
Phase 10: Hardening, Observability, DPP          [requires all]
```

**Parallelism opportunities once Phase 3 lands:**
- Phases 4, 5, and 6 are largely independent and can be developed concurrently by separate contributors.
- Phase 8.1 (LLM provider abstraction) can be implemented in parallel with Phase 1 since it has no dependencies.
- The React UI (9.4) can begin against mocked APIs as soon as Phase 2 endpoints are stable.

**Estimated scope:** Large. ~10 phases · ~50 tasks. Realistic delivery for a small team (3–4 engineers): MVP (Phases 1–5) in 4–6 months; v1.0 (Phases 1–8) in 9–12 months; production-ready (Phases 1–10) in 12–18 months.

---

## Definition of Done (per phase)

Every phase MUST satisfy the following before it is considered complete:

1. **Tasks implemented.** All listed tasks have code merged to `main`.
2. **Unit tests pass.** Code coverage for new modules ≥ 85% line coverage.
3. **Integration tests pass.** Tests run against an ephemeral PostgreSQL + Redis + MinIO via docker-compose.test.yml.
4. **Lint & format clean.** `ruff check src tests` and `ruff format --check src tests` exit 0.
5. **Type checking passes.** `mypy --strict src` exits 0.
6. **Alembic migration created.** Reversible (`upgrade` + `downgrade` tested in CI on a throwaway database).
7. **OpenAPI spec regenerated.** `python -m plm.scripts.export_openapi > docs/openapi.json` produces an updated spec committed to the repo; any breaking change is documented in `docs/CHANGELOG.md`.
8. **Docker image builds.** `docker build .` succeeds; image runs `docker run plm:latest plm --version` cleanly.
9. **End-to-end smoke test passes.** A scripted user journey for the phase's feature succeeds against `docker compose up`.
10. **New permissions registered.** Any new permission codes seeded; default role mappings updated.
11. **New webhook event types documented.** Listed in `docs/webhooks.md` with payload schema.
12. **ADR written for any significant decision.** Stored in `docs/adr/NNNN-title.md` following the MADR template.
13. **Audit log entries produced.** Every state-changing operation produces an `audit_log` row covered by an integration test.
14. **Standards alignment recorded.** Where the phase touches a standard (Part 11, AS9100, ISA-95, IEC 61360, DPP, OSLC), the alignment is noted in `docs/compliance.md`.
