# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS)

> Project: Product Lifecycle Management (PLM) · Created: 2026-05-22

## Philosophy

The Event-Sourced / Audit-First approach stores every state change in the system as an immutable domain event in an append-only event store. The current state of any entity is derived by replaying its event history rather than reading a mutable row. Read models (materialised views) are projected from the event stream to serve queries efficiently. This is the CQRS (Command Query Responsibility Segregation) pattern applied to PLM.

Engineering change management is fundamentally about tracking what changed, when, why, and by whom. In traditional PLM systems, this audit trail is a secondary concern bolted on top of mutable tables. In an event-sourced PLM, the audit trail IS the database. Every BOM modification, every ECO approval, every document revision, every compliance flag is recorded as a first-class event that can never be deleted or altered. This makes regulatory compliance (FDA 21 CFR Part 11, AS9100, ISO 13485) inherent rather than an add-on.

The architecture separates the write path (command handlers that validate business rules and emit events) from the read path (projections that materialise denormalised views optimised for specific queries). This means the BOM "Where Used" view, the ECO impact analysis view, and the compliance dashboard can each have their own optimised read model without compromising the integrity of the event store. AI agents can replay event streams to detect patterns, predict change impact, and recommend component substitutions based on historical change data.

**Best for:** Organisations requiring immutable audit trails for regulatory compliance, temporal queries ("what was the BOM on date X?"), and AI-powered change pattern analysis.

**Trade-offs:**
- (+) Complete, immutable audit trail by design — no supplemental change-data-capture needed
- (+) Temporal queries are native — reconstruct any entity state at any point in time
- (+) AI training data: event streams provide rich training data for change impact prediction
- (+) Read models can be optimised independently for each query pattern
- (+) Event replay enables migration and schema evolution without data loss
- (-) Higher implementation complexity — requires event store, projection engine, and read model sync
- (-) Eventual consistency between write and read models requires careful UX design
- (-) Event schema versioning (upcasting) adds operational overhead
- (-) Storage requirements are higher — events are never deleted
- (-) Debugging requires understanding event replay, not just reading a row

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 10303 (STEP) | STEP import/export events capture full product data exchange provenance |
| OSLC Change Management 3.0 | Change request/order state transitions map 1:1 to domain events |
| FDA 21 CFR Part 11 | Event immutability satisfies electronic records requirements; signature events provide non-repudiation |
| ISO 13485 | Design history file is reconstructed by replaying design-related events for an item |
| AS9100 | Configuration audit trails are a natural output of the event stream |
| REACH / RoHS | Compliance events record when declarations were made, changed, or flagged |
| EU ESPR / DPP | DPP data is projected from material composition and compliance events |
| IEC 62264 / ISA-95 | Manufacturing handoff events follow ISA-95 B2MML transaction patterns |

---

## Event Store (Write Side)

```sql
-- ============================================================
-- CORE EVENT STORE
-- ============================================================

-- The event store is the single source of truth.
-- All other tables are read-model projections derived from events.

CREATE TABLE event_store (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,          -- aggregate root ID (item, change_order, document, etc.)
    stream_type     VARCHAR(50) NOT NULL,    -- 'item', 'bom', 'change_order', 'document', etc.
    event_type      VARCHAR(100) NOT NULL,   -- e.g., 'ItemCreated', 'BomLineAdded', 'EcoApproved'
    event_version   INT NOT NULL,            -- monotonically increasing per stream
    payload         JSONB NOT NULL,          -- event-specific data
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- metadata includes: { "user_id": "...", "organisation_id": "...", "ip_address": "...",
    --   "correlation_id": "...", "causation_id": "...", "user_agent": "..." }
    schema_version  INT NOT NULL DEFAULT 1,  -- for event upcasting
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(stream_id, event_version)  -- optimistic concurrency control
);

-- Partitioned by month for storage management
-- CREATE TABLE event_store (...) PARTITION BY RANGE (created_at);

CREATE INDEX idx_event_stream ON event_store(stream_id, event_version);
CREATE INDEX idx_event_type ON event_store(event_type, created_at);
CREATE INDEX idx_event_org ON event_store((metadata->>'organisation_id'), created_at DESC);
CREATE INDEX idx_event_created ON event_store(created_at);

-- ============================================================
-- EVENT SNAPSHOTS (performance optimisation)
-- ============================================================

-- Snapshots avoid replaying full event history for long-lived aggregates
CREATE TABLE event_snapshot (
    stream_id       UUID NOT NULL,
    stream_type     VARCHAR(50) NOT NULL,
    snapshot_version INT NOT NULL,  -- event_version at snapshot time
    state           JSONB NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_id, snapshot_version)
);

-- ============================================================
-- OUTBOX TABLE (for reliable event publishing to projections/subscribers)
-- ============================================================

CREATE TABLE event_outbox (
    id              BIGSERIAL PRIMARY KEY,
    event_id        UUID NOT NULL REFERENCES event_store(event_id),
    destination     VARCHAR(100) NOT NULL,  -- projection or subscriber name
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    -- CHECK (status IN ('pending', 'processing', 'completed', 'failed'))
    retry_count     INT DEFAULT 0,
    last_error      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    processed_at    TIMESTAMPTZ
);

CREATE INDEX idx_outbox_pending ON event_outbox(status, created_at) WHERE status = 'pending';
```

## Event Type Catalogue

```sql
-- ============================================================
-- EVENT TYPE DEFINITIONS
-- ============================================================

-- Item lifecycle events
-- ItemCreated         { number, name, item_type, category_id, uom, organisation_id }
-- ItemUpdated         { fields: { name: { old, new }, ... } }
-- ItemRevisionCreated { item_id, revision_code, status }
-- ItemRevisionStatusChanged { revision_id, old_status, new_status }
-- ItemRevisionReleased { revision_id, released_by, effective_date }
-- ItemLifecycleChanged { item_id, old_phase, new_phase }
-- ItemPropertySet     { revision_id, property_name, old_value, new_value }

-- BOM events
-- BomCreated          { item_revision_id, bom_type }
-- BomLineAdded        { bom_id, line_number, child_item_id, quantity, uom, ref_designator }
-- BomLineUpdated      { bom_line_id, fields: { quantity: { old, new }, ... } }
-- BomLineRemoved      { bom_line_id, child_item_id, reason }
-- BomSubstituteAdded  { bom_line_id, substitute_item_id }

-- Engineering change events
-- ChangeRequestCreated    { number, title, reason_code, requested_by }
-- ChangeRequestSubmitted  { cr_id }
-- ChangeRequestApproved   { cr_id, approved_by, comments }
-- ChangeRequestRejected   { cr_id, rejected_by, reason }
-- ChangeOrderCreated      { number, title, change_request_id, change_type }
-- ChangeOrderItemAdded    { eco_id, item_id, disposition, from_revision, to_revision }
-- ChangeOrderItemRemoved  { eco_id, item_id }
-- ApprovalStepCompleted   { eco_id, step_order, approver_id, decision, comments }
-- ChangeOrderApproved     { eco_id, approved_at }
-- ChangeOrderImplemented  { eco_id, implemented_at }

-- Document events
-- DocumentCreated     { number, title, doc_type }
-- DocumentRevisionCreated { document_id, revision_code }
-- DocumentFileUploaded { revision_id, file_name, mime_type, storage_key, checksum }
-- DocumentRevisionReleased { revision_id, released_by }
-- DocumentLinkedToItem { doc_revision_id, item_revision_id, link_type }

-- Compliance events
-- MaterialDeclared    { item_revision_id, substance_id, concentration_ppm }
-- ComplianceViolationDetected { item_revision_id, regulation_code, substance_id, details }
-- ComplianceViolationResolved { violation_id, resolution, resolved_by }

-- Supplier events
-- SupplierCreated     { name, code, supplier_type }
-- SupplierStatusChanged { supplier_id, old_status, new_status, reason }
-- ManufacturerPartAdded { item_id, supplier_id, mpn }
-- ManufacturerPartStatusChanged { mfr_part_id, old_status, new_status }

-- Electronic signature events
-- SignatureApplied    { signer_id, signer_name, entity_type, entity_id, meaning, reason }

-- Quality events
-- NcrCreated          { number, title, severity, source, item_id }
-- NcrDispositioned    { ncr_id, disposition, decided_by }
-- CapaCreated         { number, title, capa_type, ncr_id }
-- CapaRootCauseIdentified { capa_id, root_cause }
-- CapaClosed          { capa_id, closed_by, verification_result }
```

## Read Model Projections (Query Side)

```sql
-- ============================================================
-- PROJECTION: ITEM CURRENT STATE
-- ============================================================

-- Materialised from ItemCreated, ItemUpdated, ItemRevisionCreated,
-- ItemRevisionStatusChanged, ItemLifecycleChanged events

CREATE TABLE rm_item (
    id              UUID PRIMARY KEY,
    organisation_id UUID NOT NULL,
    number          VARCHAR(100) NOT NULL,
    name            VARCHAR(500) NOT NULL,
    description     TEXT,
    item_type       VARCHAR(50) NOT NULL,
    lifecycle_phase VARCHAR(50) NOT NULL,
    current_revision_id UUID,
    current_revision_code VARCHAR(20),
    revision_count  INT DEFAULT 0,
    gtin            VARCHAR(14),
    last_event_version INT NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_rm_item_org ON rm_item(organisation_id);
CREATE INDEX idx_rm_item_number ON rm_item(organisation_id, number);
CREATE INDEX idx_rm_item_lifecycle ON rm_item(organisation_id, lifecycle_phase);

-- ============================================================
-- PROJECTION: FLATTENED BOM (denormalised for fast reads)
-- ============================================================

-- Materialised from BomCreated, BomLineAdded, BomLineUpdated, BomLineRemoved events

CREATE TABLE rm_bom_flat (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    parent_item_id  UUID NOT NULL,
    parent_number   VARCHAR(100) NOT NULL,
    parent_name     VARCHAR(500) NOT NULL,
    parent_revision_code VARCHAR(20),
    bom_type        VARCHAR(20) NOT NULL,
    line_number     INT NOT NULL,
    child_item_id   UUID NOT NULL,
    child_number    VARCHAR(100) NOT NULL,
    child_name      VARCHAR(500) NOT NULL,
    child_revision_code VARCHAR(20),
    quantity        NUMERIC(12,4) NOT NULL,
    uom             VARCHAR(20) NOT NULL,
    reference_designator VARCHAR(500),
    find_number     VARCHAR(50),
    is_substitute   BOOLEAN DEFAULT false,
    level           INT NOT NULL DEFAULT 1,  -- BOM indentation level
    path            TEXT NOT NULL,            -- materialised path for hierarchy, e.g., '/root/assy1/sub2'
    last_event_version INT NOT NULL
);

CREATE INDEX idx_rm_bom_parent ON rm_bom_flat(parent_item_id);
CREATE INDEX idx_rm_bom_child ON rm_bom_flat(child_item_id);
CREATE INDEX idx_rm_bom_org_type ON rm_bom_flat(organisation_id, bom_type);

-- ============================================================
-- PROJECTION: WHERE-USED (pre-computed reverse BOM)
-- ============================================================

-- Materialised from BOM events; updates whenever a BOM line references a child item

CREATE TABLE rm_where_used (
    child_item_id   UUID NOT NULL,
    parent_item_id  UUID NOT NULL,
    parent_number   VARCHAR(100) NOT NULL,
    parent_name     VARCHAR(500) NOT NULL,
    bom_type        VARCHAR(20) NOT NULL,
    quantity        NUMERIC(12,4) NOT NULL,
    level           INT NOT NULL,  -- 1 = direct parent, 2 = grandparent, etc.
    path            TEXT NOT NULL,  -- full path from child to top-level assembly
    PRIMARY KEY (child_item_id, parent_item_id, bom_type)
);

CREATE INDEX idx_rm_wu_child ON rm_where_used(child_item_id);

-- ============================================================
-- PROJECTION: CHANGE ORDER DASHBOARD
-- ============================================================

CREATE TABLE rm_change_order (
    id              UUID PRIMARY KEY,
    organisation_id UUID NOT NULL,
    number          VARCHAR(50) NOT NULL,
    title           VARCHAR(500) NOT NULL,
    status          VARCHAR(30) NOT NULL,
    change_type     VARCHAR(30) NOT NULL,
    priority        VARCHAR(20) NOT NULL,
    initiated_by_name VARCHAR(255),
    change_request_number VARCHAR(50),
    affected_item_count INT DEFAULT 0,
    approval_progress_pct NUMERIC(5,1) DEFAULT 0,
    current_approver_name VARCHAR(255),
    effective_date  DATE,
    days_open       INT,
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_rm_co_org_status ON rm_change_order(organisation_id, status);

-- ============================================================
-- PROJECTION: COMPLIANCE DASHBOARD
-- ============================================================

CREATE TABLE rm_compliance_status (
    item_id             UUID NOT NULL,
    item_number         VARCHAR(100) NOT NULL,
    item_name           VARCHAR(500) NOT NULL,
    current_revision    VARCHAR(20),
    reach_status        VARCHAR(20) DEFAULT 'unknown',
    rohs_status         VARCHAR(20) DEFAULT 'unknown',
    conflict_minerals_status VARCHAR(20) DEFAULT 'unknown',
    svhc_substance_count INT DEFAULT 0,
    last_declaration_date DATE,
    open_violations      INT DEFAULT 0,
    PRIMARY KEY (item_id)
);

-- ============================================================
-- PROJECTION: ELECTRONIC SIGNATURE LOG
-- ============================================================

CREATE TABLE rm_signature_log (
    id              UUID PRIMARY KEY,
    signer_id       UUID NOT NULL,
    signer_name     VARCHAR(255) NOT NULL,
    signer_title    VARCHAR(255),
    entity_type     VARCHAR(50) NOT NULL,
    entity_id       UUID NOT NULL,
    entity_number   VARCHAR(100),
    signature_meaning VARCHAR(50) NOT NULL,
    reason          TEXT,
    signed_at       TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_rm_sig_entity ON rm_signature_log(entity_type, entity_id);

-- ============================================================
-- PROJECTION: AI TRAINING DATA (change impact patterns)
-- ============================================================

CREATE TABLE rm_change_impact_pattern (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trigger_item_id UUID NOT NULL,
    trigger_item_number VARCHAR(100),
    trigger_change_type VARCHAR(50),     -- what kind of change triggered the ECO
    affected_item_id UUID NOT NULL,
    affected_item_number VARCHAR(100),
    relationship_path TEXT,              -- BOM path from trigger to affected
    bom_levels_deep INT,
    disposition     VARCHAR(30),
    resolution_days INT,
    change_order_id UUID NOT NULL,
    occurred_at     TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_rm_cip_trigger ON rm_change_impact_pattern(trigger_item_id);
CREATE INDEX idx_rm_cip_affected ON rm_change_impact_pattern(affected_item_id);
```

## Temporal Query Examples

```sql
-- ============================================================
-- TEMPORAL QUERIES: The killer feature of event sourcing
-- ============================================================

-- 1. Reconstruct BOM state at a specific point in time
-- "What did the BOM for assembly X look like on 2025-12-01?"

SELECT
    e.payload->>'child_item_id' AS child_item_id,
    e.payload->>'quantity' AS quantity,
    e.payload->>'line_number' AS line_number,
    e.event_type,
    e.created_at
FROM event_store e
WHERE e.stream_type = 'bom'
  AND e.stream_id = :bom_stream_id
  AND e.created_at <= '2025-12-01T23:59:59Z'
  AND e.event_type IN ('BomLineAdded', 'BomLineUpdated', 'BomLineRemoved')
ORDER BY e.event_version;

-- Application code replays these events to reconstruct the BOM state

-- 2. Find all changes to a specific item in a date range
-- "What happened to part P-10042 between January and March 2026?"

SELECT
    e.event_type,
    e.payload,
    e.metadata->>'user_id' AS changed_by,
    e.created_at
FROM event_store e
WHERE e.stream_id = :item_stream_id
  AND e.created_at BETWEEN '2026-01-01' AND '2026-03-31'
ORDER BY e.event_version;

-- 3. Find compliance violations that were detected and then resolved
-- "Show me all REACH violations detected in 2025 and how long they took to resolve"

SELECT
    detected.payload->>'item_revision_id' AS item_revision_id,
    detected.payload->>'substance_id' AS substance_id,
    detected.payload->>'regulation_code' AS regulation,
    detected.created_at AS detected_at,
    resolved.created_at AS resolved_at,
    EXTRACT(DAY FROM resolved.created_at - detected.created_at) AS days_to_resolve
FROM event_store detected
LEFT JOIN event_store resolved
    ON resolved.event_type = 'ComplianceViolationResolved'
    AND resolved.payload->>'violation_id' = detected.event_id::text
WHERE detected.event_type = 'ComplianceViolationDetected'
  AND detected.created_at >= '2025-01-01'
  AND detected.payload->>'regulation_code' = 'reach'
ORDER BY detected.created_at;

-- 4. ECO approval velocity analysis
-- "Average time from ECO creation to final approval, by change type"

SELECT
    created.payload->>'change_type' AS change_type,
    COUNT(*) AS eco_count,
    AVG(EXTRACT(EPOCH FROM approved.created_at - created.created_at) / 86400)::NUMERIC(8,1) AS avg_days_to_approve
FROM event_store created
JOIN event_store approved
    ON approved.stream_id = created.stream_id
    AND approved.event_type = 'ChangeOrderApproved'
WHERE created.event_type = 'ChangeOrderCreated'
  AND created.created_at >= '2025-01-01'
GROUP BY created.payload->>'change_type';
```

## Command Handlers (Write Side Logic)

```
-- ============================================================
-- COMMAND HANDLER PSEUDOCODE
-- ============================================================

-- Command: AddBomLine { bom_id, child_item_id, quantity, uom, ref_designator }
--
-- 1. Load BOM aggregate from event store (or snapshot + subsequent events)
-- 2. Validate:
--    a. BOM exists and belongs to the user's organisation
--    b. Child item exists and is in 'production' or 'design' lifecycle phase
--    c. Adding this item does not create a circular BOM reference
--    d. Quantity > 0 and UOM is valid
--    e. BOM's parent item revision is in 'in_work' status (not released)
-- 3. Run compliance screening:
--    a. Check child item's material declarations against REACH/RoHS substance lists
--    b. If violations found, emit ComplianceViolationDetected event (but still add the line)
-- 4. Emit BomLineAdded event to event store
-- 5. Publish event to outbox for projection updates

-- Command: ApproveChangeOrder { eco_id, approver_id, comments }
--
-- 1. Load ChangeOrder aggregate from event store
-- 2. Validate:
--    a. ECO exists and is in 'pending_approval' status
--    b. Approver has the required role for the current approval step
--    c. Current step has not already been completed
-- 3. Emit ApprovalStepCompleted event
-- 4. Check if all approval steps are now completed
--    a. If yes, emit ChangeOrderApproved event
--    b. Transition affected items to new revisions
-- 5. Emit SignatureApplied event (FDA Part 11 compliance)
-- 6. Publish events to outbox
```

## Organisation & Identity (Supporting Tables)

```sql
-- ============================================================
-- SUPPORTING TABLES (not event-sourced; reference/config data)
-- ============================================================

-- These tables hold reference data that does not benefit from event sourcing.
-- They are mutable but changes are logged in the event store as config events.

CREATE TABLE organisation (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    subscription_tier VARCHAR(50) DEFAULT 'standard',
    settings        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE app_user (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    email           VARCHAR(320) NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    oidc_subject    VARCHAR(500),
    status          VARCHAR(20) NOT NULL DEFAULT 'active',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organisation_id, email)
);

CREATE TABLE substance (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cas_number      VARCHAR(20) UNIQUE,
    name            VARCHAR(500) NOT NULL,
    ec_number       VARCHAR(20),
    is_svhc         BOOLEAN DEFAULT false,
    is_rohs_restricted BOOLEAN DEFAULT false
);

CREATE TABLE compliance_regulation (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            VARCHAR(100) NOT NULL UNIQUE,
    name            VARCHAR(500) NOT NULL,
    regulation_type VARCHAR(50) NOT NULL,
    jurisdiction    VARCHAR(100),
    effective_date  DATE
);

-- ============================================================
-- PROJECTION CHECKPOINT (tracks which event each projector has consumed)
-- ============================================================

CREATE TABLE projection_checkpoint (
    projection_name VARCHAR(100) PRIMARY KEY,
    last_event_id   UUID NOT NULL,
    last_position   BIGINT NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store (write side) | 3 | `event_store`, `event_snapshot`, `event_outbox` |
| Reference Data | 4 | `organisation`, `app_user`, `substance`, `compliance_regulation` |
| Projection: Item | 1 | `rm_item` |
| Projection: BOM | 2 | `rm_bom_flat`, `rm_where_used` |
| Projection: Change | 1 | `rm_change_order` |
| Projection: Compliance | 1 | `rm_compliance_status` |
| Projection: Signatures | 1 | `rm_signature_log` |
| Projection: AI Training | 1 | `rm_change_impact_pattern` |
| Infrastructure | 1 | `projection_checkpoint` |
| **Total** | **~15** | Fewer tables because read models are denormalised projections |

---

## Key Design Decisions

1. **Single event store table as source of truth** — all domain events for all aggregate types are stored in one partitioned table. The `stream_type` and `stream_id` columns identify which aggregate a set of events belongs to. This simplifies infrastructure and enables cross-aggregate temporal queries.

2. **Optimistic concurrency via `UNIQUE(stream_id, event_version)`** — when two commands target the same aggregate simultaneously, the second write fails with a unique constraint violation, triggering a retry. This eliminates the need for distributed locks.

3. **Snapshot table for long-lived aggregates** — items that have accumulated hundreds of events (e.g., a frequently-modified assembly BOM) are periodically snapshotted to avoid replaying the full history on every command. The snapshot stores the current state as JSONB; loading starts from the latest snapshot and replays only subsequent events.

4. **Transactional outbox pattern** — events are written to both `event_store` and `event_outbox` in the same database transaction, guaranteeing that projections are eventually notified even if the message broker is temporarily unavailable. This provides at-least-once delivery to read model projectors.

5. **Pre-computed Where-Used projection** — rather than running expensive recursive CTEs on every "Where Used" query (as in the normalised model), the `rm_where_used` table is maintained incrementally by the BOM event projector. Where-Used queries become simple indexed lookups.

6. **AI training data as a projection** — the `rm_change_impact_pattern` table captures historical relationships between triggering changes and their downstream impact. This provides structured training data for AI-assisted change impact analysis without querying the raw event stream.

7. **Temporal queries are a first-class capability** — "What was the BOM on date X?" is answered by replaying events up to that date. No bi-temporal columns, no slowly-changing-dimension patterns, no triggers. The event stream is the temporal database.

8. **Electronic signatures as events** — every signature is an immutable event in the event store, satisfying FDA 21 CFR Part 11 requirements for non-repudiable, timestamped electronic records. Signatures can never be modified or deleted because events are append-only.

9. **Read models are disposable and rebuildable** — if a read model schema needs to change (e.g., adding a column to `rm_change_order`), the projection is dropped, the new schema is created, and the projector replays the entire event stream to rebuild it. No data migration needed.

10. **Event versioning via `schema_version`** — when the payload shape of an event type evolves (e.g., adding a new field to `BomLineAdded`), the `schema_version` is incremented. Event upcasters transform old event formats to new ones during replay, ensuring backward compatibility without modifying historical events.
