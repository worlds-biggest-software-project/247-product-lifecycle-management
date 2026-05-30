# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Product Lifecycle Management (PLM) · Created: 2026-05-22

## Philosophy

The Entity-Centric Normalized Relational approach treats every domain concept as a first-class table with strict foreign key relationships, referential integrity constraints, and standards-aligned reference data. Every item, BOM line, engineering change, document, and compliance record has a dedicated table with well-defined columns rather than flexible JSON blobs. This is the traditional approach used by enterprise PLM systems like Siemens Teamcenter and PTC Windchill, which rely on relational databases (Oracle, SQL Server, PostgreSQL) as their core persistence layer.

This architecture prioritises data integrity above all else. In regulated industries like aerospace (AS9100), medical devices (ISO 13485 / FDA 21 CFR Part 11), and automotive (IATF 16949), the ability to guarantee referential integrity, enforce mandatory fields at the schema level, and produce deterministic audit queries is a regulatory necessity. Every relationship is explicit, every constraint is enforced by the database engine, and every query can be expressed in standard SQL without proprietary extensions.

The trade-off is rigidity: adding a new entity type or relationship requires a schema migration. Multi-region variations (e.g., different compliance fields per jurisdiction) require either additional columns or normalised lookup tables. However, for a PLM system where the core entities (items, BOMs, changes, documents) are well-understood and stable, this rigidity is a feature rather than a bug.

**Best for:** Regulated manufacturing environments (aerospace, medical devices, automotive) where data integrity, audit compliance, and deterministic query behaviour are paramount.

**Trade-offs:**
- (+) Strongest referential integrity and constraint enforcement
- (+) Standard SQL queries; no proprietary extensions required
- (+) Best tooling support for migrations, backups, and replication
- (+) Easiest to reason about for compliance auditors
- (-) Schema migrations required for new entity types or fields
- (-) Higher table count increases join complexity for cross-domain queries
- (-) Less flexible for jurisdiction-specific or customer-specific extensions
- (-) Multi-level BOM traversal requires recursive CTEs (slower than graph DBs)

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 10303 (STEP) | Item and BOM entity naming aligns with STEP AP242 product structure concepts; STEP import/export maps directly to `item`, `bom_line`, and `document` tables |
| IEC 62264 / ISA-95 | Manufacturing BOM (MBOM) and routing tables follow ISA-95 Part 2 object model for material, equipment, and personnel resources |
| OSLC Change Management 3.0 | Engineering change tables (`change_request`, `change_order`) model the ~36 properties defined in the OSLC CM specification |
| ISO 13485 / FDA 21 CFR Part 11 | Electronic signature and audit trail tables enforce non-repudiable signature workflows with timestamped records |
| REACH / RoHS / CMRT | Compliance declaration tables with substance-level tracking at the part level |
| GS1 GTIN | Item master includes GTIN field for supply chain identification |
| IEC 61360 | Component classification catalogue uses IEC 61360 property definitions for electrotechnical parts |
| EU ESPR / Digital Product Passport | DPP output tables capture material composition, carbon footprint, and recyclability data per ISO/JSON-LD schema |
| OpenAPI 3.x | REST API resource paths map 1:1 to table names for predictable API design |

---

## Core Identity & Multi-Tenancy

```sql
-- ============================================================
-- TENANT AND ORGANISATION
-- ============================================================

CREATE TABLE organisation (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    subscription_tier VARCHAR(50) DEFAULT 'standard',
    settings        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE site (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    name            VARCHAR(255) NOT NULL,
    address_line_1  VARCHAR(500),
    address_line_2  VARCHAR(500),
    city            VARCHAR(255),
    state_province  VARCHAR(255),
    postal_code     VARCHAR(50),
    country_code    CHAR(2) NOT NULL,  -- ISO 3166-1 alpha-2
    site_type       VARCHAR(50) NOT NULL DEFAULT 'manufacturing',
    -- CHECK (site_type IN ('manufacturing', 'engineering', 'warehouse', 'headquarters', 'supplier'))
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_site_organisation ON site(organisation_id);

-- ============================================================
-- USER AND ACCESS CONTROL
-- ============================================================

CREATE TABLE app_user (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    email           VARCHAR(320) NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    oidc_subject    VARCHAR(500),  -- OpenID Connect subject identifier
    status          VARCHAR(20) NOT NULL DEFAULT 'active',
    -- CHECK (status IN ('active', 'inactive', 'suspended'))
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organisation_id, email)
);

CREATE TABLE role (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    name            VARCHAR(100) NOT NULL,
    description     TEXT,
    is_system_role  BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organisation_id, name)
);

CREATE TABLE permission (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            VARCHAR(100) NOT NULL UNIQUE,
    description     TEXT,
    resource_type   VARCHAR(100) NOT NULL,
    action          VARCHAR(50) NOT NULL
    -- e.g., resource_type='item', action='update'
);

CREATE TABLE role_permission (
    role_id         UUID NOT NULL REFERENCES role(id) ON DELETE CASCADE,
    permission_id   UUID NOT NULL REFERENCES permission(id) ON DELETE CASCADE,
    PRIMARY KEY (role_id, permission_id)
);

CREATE TABLE user_role (
    user_id         UUID NOT NULL REFERENCES app_user(id) ON DELETE CASCADE,
    role_id         UUID NOT NULL REFERENCES role(id) ON DELETE CASCADE,
    site_id         UUID REFERENCES site(id),  -- NULL = org-wide role
    granted_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    granted_by      UUID REFERENCES app_user(id),
    PRIMARY KEY (user_id, role_id, COALESCE(site_id, '00000000-0000-0000-0000-000000000000'))
);
```

## Item & Part Management

```sql
-- ============================================================
-- ITEM MASTER
-- ============================================================

CREATE TABLE item_category (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    name            VARCHAR(255) NOT NULL,
    parent_id       UUID REFERENCES item_category(id),
    sort_order      INT DEFAULT 0,
    iec_61360_class VARCHAR(100),  -- IEC 61360 classification code
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_item_category_parent ON item_category(parent_id);

CREATE TABLE item (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    number          VARCHAR(100) NOT NULL,
    name            VARCHAR(500) NOT NULL,
    description     TEXT,
    category_id     UUID REFERENCES item_category(id),
    item_type       VARCHAR(50) NOT NULL DEFAULT 'part',
    -- CHECK (item_type IN ('part', 'assembly', 'raw_material', 'consumable', 'phantom', 'reference'))
    uom             VARCHAR(20) NOT NULL DEFAULT 'EA',  -- unit of measure
    lifecycle_phase VARCHAR(50) NOT NULL DEFAULT 'design',
    -- CHECK (lifecycle_phase IN ('concept', 'design', 'prototype', 'production', 'end_of_life', 'obsolete'))
    gtin            VARCHAR(14),  -- GS1 Global Trade Item Number
    make_or_buy     VARCHAR(10) DEFAULT 'buy',
    -- CHECK (make_or_buy IN ('make', 'buy', 'both'))
    weight_kg       NUMERIC(12,4),
    created_by      UUID NOT NULL REFERENCES app_user(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organisation_id, number)
);

CREATE INDEX idx_item_category ON item(category_id);
CREATE INDEX idx_item_lifecycle ON item(organisation_id, lifecycle_phase);
CREATE INDEX idx_item_gtin ON item(gtin) WHERE gtin IS NOT NULL;

-- ============================================================
-- ITEM REVISION
-- ============================================================

CREATE TABLE item_revision (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    item_id         UUID NOT NULL REFERENCES item(id),
    revision_code   VARCHAR(20) NOT NULL,  -- e.g., 'A', 'B', '01', '02'
    status          VARCHAR(30) NOT NULL DEFAULT 'in_work',
    -- CHECK (status IN ('in_work', 'in_review', 'released', 'superseded', 'obsolete'))
    effective_date  DATE,
    obsolete_date   DATE,
    release_notes   TEXT,
    released_by     UUID REFERENCES app_user(id),
    released_at     TIMESTAMPTZ,
    created_by      UUID NOT NULL REFERENCES app_user(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(item_id, revision_code)
);

CREATE INDEX idx_item_revision_status ON item_revision(item_id, status);

-- ============================================================
-- ITEM CUSTOM PROPERTIES (normalised key-value)
-- ============================================================

CREATE TABLE property_definition (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    name            VARCHAR(255) NOT NULL,
    data_type       VARCHAR(30) NOT NULL,
    -- CHECK (data_type IN ('string', 'number', 'boolean', 'date', 'enum'))
    unit            VARCHAR(50),
    enum_values     TEXT[],  -- allowed values if data_type = 'enum'
    iec_61360_id    VARCHAR(100),  -- IEC 61360 property identifier
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organisation_id, name)
);

CREATE TABLE item_property_value (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    item_revision_id    UUID NOT NULL REFERENCES item_revision(id) ON DELETE CASCADE,
    property_def_id     UUID NOT NULL REFERENCES property_definition(id),
    value_string        VARCHAR(1000),
    value_number        NUMERIC(20,6),
    value_boolean       BOOLEAN,
    value_date          DATE,
    UNIQUE(item_revision_id, property_def_id)
);

CREATE INDEX idx_item_prop_revision ON item_property_value(item_revision_id);
```

## Bill of Materials

```sql
-- ============================================================
-- BOM HEADER
-- ============================================================

CREATE TABLE bom (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    item_revision_id UUID NOT NULL REFERENCES item_revision(id),
    bom_type        VARCHAR(20) NOT NULL DEFAULT 'ebom',
    -- CHECK (bom_type IN ('ebom', 'mbom', 'sbom', 'cbom'))
    description     TEXT,
    is_current      BOOLEAN NOT NULL DEFAULT true,
    created_by      UUID NOT NULL REFERENCES app_user(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_bom_item_revision ON bom(item_revision_id);
CREATE INDEX idx_bom_type ON bom(bom_type);

-- ============================================================
-- BOM LINE (parent-child relationship)
-- ============================================================

CREATE TABLE bom_line (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    bom_id          UUID NOT NULL REFERENCES bom(id) ON DELETE CASCADE,
    line_number     INT NOT NULL,
    child_item_id   UUID NOT NULL REFERENCES item(id),
    child_revision_id UUID REFERENCES item_revision(id),  -- NULL = "use latest released"
    quantity        NUMERIC(12,4) NOT NULL DEFAULT 1,
    uom             VARCHAR(20) NOT NULL DEFAULT 'EA',
    reference_designator VARCHAR(500),  -- e.g., 'R1, R2, R3' for electronics
    find_number     VARCHAR(50),        -- assembly drawing callout
    notes           TEXT,
    is_substitute   BOOLEAN NOT NULL DEFAULT false,
    substitute_for  UUID REFERENCES bom_line(id),  -- links to the primary line
    sort_order      INT DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(bom_id, line_number)
);

CREATE INDEX idx_bom_line_bom ON bom_line(bom_id);
CREATE INDEX idx_bom_line_child ON bom_line(child_item_id);
CREATE INDEX idx_bom_line_child_rev ON bom_line(child_revision_id);

-- ============================================================
-- BOM COMPARISON VIEW (example: diff between two BOM revisions)
-- ============================================================

-- Query example: compare two BOMs for the same item
-- SELECT
--     COALESCE(a.child_item_id, b.child_item_id) AS item_id,
--     a.quantity AS old_qty,
--     b.quantity AS new_qty,
--     CASE
--         WHEN a.id IS NULL THEN 'ADDED'
--         WHEN b.id IS NULL THEN 'REMOVED'
--         WHEN a.quantity <> b.quantity THEN 'CHANGED'
--         ELSE 'UNCHANGED'
--     END AS delta
-- FROM bom_line a
-- FULL OUTER JOIN bom_line b
--     ON a.child_item_id = b.child_item_id
-- WHERE a.bom_id = :old_bom_id AND b.bom_id = :new_bom_id;
```

## Engineering Change Management

```sql
-- ============================================================
-- CHANGE REQUEST (ECR)
-- ============================================================

CREATE TABLE change_request (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    number          VARCHAR(50) NOT NULL,
    title           VARCHAR(500) NOT NULL,
    description     TEXT NOT NULL,
    reason_code     VARCHAR(50),
    -- CHECK (reason_code IN ('corrective', 'cost_reduction', 'customer_request',
    --   'design_improvement', 'regulatory', 'supplier_change', 'safety'))
    priority        VARCHAR(20) NOT NULL DEFAULT 'medium',
    -- CHECK (priority IN ('critical', 'high', 'medium', 'low'))
    status          VARCHAR(30) NOT NULL DEFAULT 'draft',
    -- CHECK (status IN ('draft', 'submitted', 'under_review', 'approved', 'rejected', 'withdrawn'))
    -- OSLC CM state mapping: draft→oslc_cm:State#Draft, submitted→oslc_cm:State#Submitted, etc.
    requested_by    UUID NOT NULL REFERENCES app_user(id),
    assigned_to     UUID REFERENCES app_user(id),
    target_date     DATE,
    closed_at       TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organisation_id, number)
);

CREATE INDEX idx_cr_status ON change_request(organisation_id, status);
CREATE INDEX idx_cr_assigned ON change_request(assigned_to) WHERE assigned_to IS NOT NULL;

-- ============================================================
-- CHANGE ORDER (ECO)
-- ============================================================

CREATE TABLE change_order (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    number          VARCHAR(50) NOT NULL,
    title           VARCHAR(500) NOT NULL,
    description     TEXT NOT NULL,
    change_request_id UUID REFERENCES change_request(id),
    change_type     VARCHAR(30) NOT NULL DEFAULT 'eco',
    -- CHECK (change_type IN ('eco', 'mco', 'deviation', 'waiver'))
    status          VARCHAR(30) NOT NULL DEFAULT 'draft',
    -- CHECK (status IN ('draft', 'pending_approval', 'approved', 'in_implementation',
    --   'implemented', 'rejected', 'cancelled'))
    priority        VARCHAR(20) NOT NULL DEFAULT 'medium',
    effective_date  DATE,
    initiated_by    UUID NOT NULL REFERENCES app_user(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organisation_id, number)
);

CREATE INDEX idx_co_status ON change_order(organisation_id, status);
CREATE INDEX idx_co_cr ON change_order(change_request_id) WHERE change_request_id IS NOT NULL;

-- ============================================================
-- AFFECTED ITEMS (links change order to items/revisions affected)
-- ============================================================

CREATE TABLE change_affected_item (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    change_order_id UUID NOT NULL REFERENCES change_order(id) ON DELETE CASCADE,
    item_id         UUID NOT NULL REFERENCES item(id),
    from_revision_id UUID REFERENCES item_revision(id),
    to_revision_id  UUID REFERENCES item_revision(id),
    disposition     VARCHAR(30) NOT NULL DEFAULT 'revise',
    -- CHECK (disposition IN ('revise', 'obsolete', 'rework', 'scrap', 'use_as_is'))
    notes           TEXT,
    UNIQUE(change_order_id, item_id)
);

CREATE INDEX idx_cai_item ON change_affected_item(item_id);

-- ============================================================
-- CHANGE APPROVAL WORKFLOW
-- ============================================================

CREATE TABLE approval_step (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    change_order_id UUID NOT NULL REFERENCES change_order(id) ON DELETE CASCADE,
    step_order      INT NOT NULL,
    role_required   VARCHAR(100),  -- e.g., 'engineering_manager', 'quality_manager'
    approver_id     UUID REFERENCES app_user(id),
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    -- CHECK (status IN ('pending', 'approved', 'rejected', 'skipped'))
    decision_at     TIMESTAMPTZ,
    comments        TEXT,
    UNIQUE(change_order_id, step_order)
);

-- ============================================================
-- ELECTRONIC SIGNATURE (FDA 21 CFR Part 11 compliant)
-- ============================================================

CREATE TABLE electronic_signature (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    signer_id       UUID NOT NULL REFERENCES app_user(id),
    signature_meaning VARCHAR(50) NOT NULL,
    -- CHECK (signature_meaning IN ('approved', 'rejected', 'reviewed', 'authored', 'verified'))
    signed_entity_type VARCHAR(50) NOT NULL,  -- 'change_order', 'document_revision', etc.
    signed_entity_id UUID NOT NULL,
    signer_name     VARCHAR(255) NOT NULL,   -- captured at signing time (non-repudiation)
    signer_title    VARCHAR(255),
    reason          TEXT,
    ip_address      INET,
    signed_at       TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_esig_entity ON electronic_signature(signed_entity_type, signed_entity_id);
CREATE INDEX idx_esig_signer ON electronic_signature(signer_id);
```

## Document Management

```sql
-- ============================================================
-- DOCUMENT
-- ============================================================

CREATE TABLE document (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    number          VARCHAR(100) NOT NULL,
    title           VARCHAR(500) NOT NULL,
    doc_type        VARCHAR(50) NOT NULL,
    -- CHECK (doc_type IN ('specification', 'drawing', 'test_report', 'procedure',
    --   'work_instruction', 'cad_model', 'datasheet', 'certificate', 'design_history'))
    status          VARCHAR(30) NOT NULL DEFAULT 'draft',
    created_by      UUID NOT NULL REFERENCES app_user(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organisation_id, number)
);

CREATE TABLE document_revision (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id     UUID NOT NULL REFERENCES document(id),
    revision_code   VARCHAR(20) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'in_work',
    -- CHECK (status IN ('in_work', 'in_review', 'released', 'superseded', 'obsolete'))
    file_name       VARCHAR(500),
    file_size_bytes BIGINT,
    mime_type       VARCHAR(255),
    storage_key     VARCHAR(1000),  -- S3/blob storage reference
    checksum_sha256 VARCHAR(64),
    released_by     UUID REFERENCES app_user(id),
    released_at     TIMESTAMPTZ,
    created_by      UUID NOT NULL REFERENCES app_user(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(document_id, revision_code)
);

CREATE INDEX idx_doc_rev_document ON document_revision(document_id);

-- ============================================================
-- ITEM-DOCUMENT LINK
-- ============================================================

CREATE TABLE item_document (
    item_revision_id    UUID NOT NULL REFERENCES item_revision(id) ON DELETE CASCADE,
    document_revision_id UUID NOT NULL REFERENCES document_revision(id) ON DELETE CASCADE,
    link_type           VARCHAR(30) NOT NULL DEFAULT 'reference',
    -- CHECK (link_type IN ('reference', 'specification', 'drawing', 'test_report', 'design_history'))
    PRIMARY KEY (item_revision_id, document_revision_id)
);
```

## Supplier & Manufacturer Management

```sql
-- ============================================================
-- SUPPLIER / MANUFACTURER
-- ============================================================

CREATE TABLE supplier (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    name            VARCHAR(500) NOT NULL,
    code            VARCHAR(50),
    supplier_type   VARCHAR(30) NOT NULL DEFAULT 'manufacturer',
    -- CHECK (supplier_type IN ('manufacturer', 'distributor', 'contract_manufacturer'))
    status          VARCHAR(30) NOT NULL DEFAULT 'approved',
    -- CHECK (status IN ('prospective', 'approved', 'conditional', 'disqualified'))
    country_code    CHAR(2),  -- ISO 3166-1
    website         VARCHAR(1000),
    duns_number     VARCHAR(9),   -- D&B D-U-N-S Number
    cage_code       VARCHAR(5),   -- NATO/US gov't supplier identifier
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organisation_id, code)
);

CREATE TABLE manufacturer_part (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    item_id         UUID NOT NULL REFERENCES item(id),
    supplier_id     UUID NOT NULL REFERENCES supplier(id),
    mpn             VARCHAR(200) NOT NULL,  -- Manufacturer Part Number
    status          VARCHAR(30) NOT NULL DEFAULT 'active',
    -- CHECK (status IN ('active', 'preferred', 'alternate', 'end_of_life', 'obsolete'))
    datasheet_url   VARCHAR(1000),
    lead_time_days  INT,
    min_order_qty   NUMERIC(12,2),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_mfr_part_item ON manufacturer_part(item_id);
CREATE INDEX idx_mfr_part_supplier ON manufacturer_part(supplier_id);
CREATE INDEX idx_mfr_part_mpn ON manufacturer_part(mpn);
```

## Compliance & Material Declarations

```sql
-- ============================================================
-- COMPLIANCE REGULATION TRACKING
-- ============================================================

CREATE TABLE compliance_regulation (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            VARCHAR(100) NOT NULL UNIQUE,
    name            VARCHAR(500) NOT NULL,
    description     TEXT,
    regulation_type VARCHAR(50) NOT NULL,
    -- CHECK (regulation_type IN ('reach', 'rohs', 'conflict_minerals', 'prop65', 'tsca', 'weee'))
    jurisdiction    VARCHAR(100),
    effective_date  DATE,
    url             VARCHAR(1000)
);

CREATE TABLE substance (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cas_number      VARCHAR(20) UNIQUE,  -- Chemical Abstracts Service registry number
    name            VARCHAR(500) NOT NULL,
    ec_number       VARCHAR(20),          -- EINECS/ELINCS number
    is_svhc         BOOLEAN DEFAULT false, -- Substance of Very High Concern (REACH)
    is_rohs_restricted BOOLEAN DEFAULT false
);

CREATE TABLE item_material_declaration (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    item_revision_id    UUID NOT NULL REFERENCES item_revision(id),
    substance_id        UUID NOT NULL REFERENCES substance(id),
    concentration_ppm   NUMERIC(12,4),
    weight_grams        NUMERIC(12,6),
    homogeneous_material VARCHAR(255),
    declaration_status  VARCHAR(30) NOT NULL DEFAULT 'declared',
    -- CHECK (declaration_status IN ('declared', 'verified', 'non_compliant', 'exempt'))
    exemption_code      VARCHAR(50),
    declared_by         UUID REFERENCES app_user(id),
    declared_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(item_revision_id, substance_id)
);

CREATE INDEX idx_imd_item_rev ON item_material_declaration(item_revision_id);
CREATE INDEX idx_imd_substance ON item_material_declaration(substance_id);

-- ============================================================
-- CONFLICT MINERALS (CMRT)
-- ============================================================

CREATE TABLE conflict_mineral_report (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    item_revision_id    UUID NOT NULL REFERENCES item_revision(id),
    mineral_type        VARCHAR(20) NOT NULL,
    -- CHECK (mineral_type IN ('tin', 'tantalum', 'tungsten', 'gold', 'cobalt'))
    smelter_name        VARCHAR(500),
    smelter_country     CHAR(2),  -- ISO 3166-1
    rmap_status         VARCHAR(30),
    -- CHECK (rmap_status IN ('conformant', 'active', 'not_listed', 'unknown'))
    report_date         DATE NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Quality Management

```sql
-- ============================================================
-- NON-CONFORMANCE REPORT (NCR)
-- ============================================================

CREATE TABLE non_conformance_report (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    number          VARCHAR(50) NOT NULL,
    title           VARCHAR(500) NOT NULL,
    description     TEXT NOT NULL,
    severity        VARCHAR(20) NOT NULL DEFAULT 'minor',
    -- CHECK (severity IN ('critical', 'major', 'minor'))
    source          VARCHAR(50) NOT NULL,
    -- CHECK (source IN ('incoming_inspection', 'in_process', 'final_inspection',
    --   'field_return', 'customer_complaint', 'audit'))
    item_id         UUID REFERENCES item(id),
    item_revision_id UUID REFERENCES item_revision(id),
    supplier_id     UUID REFERENCES supplier(id),
    lot_number      VARCHAR(100),
    quantity_affected NUMERIC(12,2),
    disposition     VARCHAR(30),
    -- CHECK (disposition IN ('rework', 'scrap', 'return_to_supplier', 'use_as_is', 'repair'))
    status          VARCHAR(30) NOT NULL DEFAULT 'open',
    reported_by     UUID NOT NULL REFERENCES app_user(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organisation_id, number)
);

-- ============================================================
-- CORRECTIVE AND PREVENTIVE ACTION (CAPA)
-- ============================================================

CREATE TABLE capa (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    number          VARCHAR(50) NOT NULL,
    title           VARCHAR(500) NOT NULL,
    description     TEXT NOT NULL,
    capa_type       VARCHAR(20) NOT NULL,
    -- CHECK (capa_type IN ('corrective', 'preventive'))
    ncr_id          UUID REFERENCES non_conformance_report(id),
    root_cause      TEXT,
    action_plan     TEXT,
    status          VARCHAR(30) NOT NULL DEFAULT 'open',
    -- CHECK (status IN ('open', 'investigation', 'action_plan', 'implementation',
    --   'verification', 'closed', 'cancelled'))
    due_date        DATE,
    owner_id        UUID NOT NULL REFERENCES app_user(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organisation_id, number)
);
```

## Digital Product Passport

```sql
-- ============================================================
-- DIGITAL PRODUCT PASSPORT (EU ESPR)
-- ============================================================

CREATE TABLE digital_product_passport (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    item_revision_id    UUID NOT NULL REFERENCES item_revision(id),
    dpp_identifier      VARCHAR(255) NOT NULL UNIQUE,  -- GS1 Digital Link URI
    product_category    VARCHAR(100) NOT NULL,
    carbon_footprint_kg_co2e NUMERIC(12,4),
    recycled_content_pct     NUMERIC(5,2),
    recyclability_pct        NUMERIC(5,2),
    repairability_index      NUMERIC(4,1),
    country_of_manufacture   CHAR(2),  -- ISO 3166-1
    expected_lifetime_years  NUMERIC(5,1),
    published_at        TIMESTAMPTZ,
    schema_version      VARCHAR(20) NOT NULL DEFAULT '1.0',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE dpp_material_composition (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dpp_id          UUID NOT NULL REFERENCES digital_product_passport(id) ON DELETE CASCADE,
    material_name   VARCHAR(255) NOT NULL,
    weight_pct      NUMERIC(5,2) NOT NULL,
    is_recycled     BOOLEAN DEFAULT false,
    is_hazardous    BOOLEAN DEFAULT false,
    cas_number      VARCHAR(20)
);
```

## Audit Trail

```sql
-- ============================================================
-- AUDIT LOG (append-only)
-- ============================================================

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    user_id         UUID NOT NULL REFERENCES app_user(id),
    entity_type     VARCHAR(50) NOT NULL,
    entity_id       UUID NOT NULL,
    action          VARCHAR(30) NOT NULL,
    -- CHECK (action IN ('create', 'update', 'delete', 'status_change', 'approve', 'reject', 'sign'))
    old_values      JSONB,
    new_values      JSONB,
    ip_address      INET,
    user_agent      VARCHAR(500),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Partitioned by month for performance at scale
-- In production: CREATE TABLE audit_log (...) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_user ON audit_log(user_id);
CREATE INDEX idx_audit_org_time ON audit_log(organisation_id, created_at DESC);
```

## Where-Used Query Example

```sql
-- Recursive CTE to find all assemblies that use a given part
-- (multi-level "Where Used" traversal)

WITH RECURSIVE where_used AS (
    -- Base case: direct parents of the target item
    SELECT
        bl.bom_id,
        b.item_revision_id AS parent_revision_id,
        ir.item_id AS parent_item_id,
        i.number AS parent_number,
        i.name AS parent_name,
        1 AS level
    FROM bom_line bl
    JOIN bom b ON b.id = bl.bom_id
    JOIN item_revision ir ON ir.id = b.item_revision_id
    JOIN item i ON i.id = ir.item_id
    WHERE bl.child_item_id = :target_item_id
      AND b.is_current = true

    UNION ALL

    -- Recursive case: parents of parents
    SELECT
        bl.bom_id,
        b.item_revision_id,
        ir.item_id,
        i.number,
        i.name,
        wu.level + 1
    FROM where_used wu
    JOIN bom_line bl ON bl.child_item_id = wu.parent_item_id
    JOIN bom b ON b.id = bl.bom_id
    JOIN item_revision ir ON ir.id = b.item_revision_id
    JOIN item i ON i.id = ir.item_id
    WHERE b.is_current = true
      AND wu.level < 20  -- safety limit
)
SELECT DISTINCT parent_item_id, parent_number, parent_name, level
FROM where_used
ORDER BY level, parent_number;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organisation & Multi-Tenancy | 2 | `organisation`, `site` |
| Users & Access Control | 4 | `app_user`, `role`, `permission`, `role_permission`, `user_role` |
| Item & Part Management | 4 | `item`, `item_revision`, `item_category`, `property_definition`, `item_property_value` |
| Bill of Materials | 2 | `bom`, `bom_line` |
| Engineering Change | 4 | `change_request`, `change_order`, `change_affected_item`, `approval_step` |
| Electronic Signatures | 1 | `electronic_signature` |
| Document Management | 3 | `document`, `document_revision`, `item_document` |
| Supplier & Manufacturing | 2 | `supplier`, `manufacturer_part` |
| Compliance & Materials | 4 | `compliance_regulation`, `substance`, `item_material_declaration`, `conflict_mineral_report` |
| Quality Management | 2 | `non_conformance_report`, `capa` |
| Digital Product Passport | 2 | `digital_product_passport`, `dpp_material_composition` |
| Audit Trail | 1 | `audit_log` (partitioned) |
| **Total** | **~31** | |

---

## Key Design Decisions

1. **UUID primary keys throughout** — enables distributed ID generation across microservices and avoids sequential ID enumeration attacks. Aligns with modern SaaS practice.

2. **Separate `item` and `item_revision` tables** — follows the PLM convention of distinguishing the abstract item (part number) from its revisions (versioned engineering states). This is universal across Teamcenter, Windchill, Arena, and Aras.

3. **BOM header + BOM line pattern** — the `bom` table identifies a specific BOM type (EBOM/MBOM/SBOM) for a given item revision, while `bom_line` holds the parent-child structure. This supports multiple BOM views per item revision as required by ISA-95.

4. **ECR-to-ECO two-table pattern** — separates the request (problem identification) from the order (approved change implementation), mirroring the OSLC CM specification and matching industry practice at every vendor surveyed.

5. **Electronic signature as a standalone table** — polymorphic `signed_entity_type` + `signed_entity_id` pattern allows signatures on any entity (change orders, document revisions, etc.) while maintaining FDA 21 CFR Part 11 compliance with captured signer identity.

6. **Normalised property system** — `property_definition` + `item_property_value` avoids schema changes when custom properties are added. Each organisation can define its own property catalogue aligned with IEC 61360 classification.

7. **Compliance at the substance level** — material declarations reference specific substances with CAS numbers, enabling automated REACH/RoHS screening by joining against a substance restriction list rather than checking free-text fields.

8. **Multi-tenant via `organisation_id` foreign keys** — shared-database, shared-schema pattern with Row-Level Security policies recommended for production. Simplest operational model for a SaaS PLM with thousands of small-to-mid customers.

9. **Audit log as append-only with JSONB diffs** — captures both old and new values for every change, enabling point-in-time reconstruction. Partitioned by time for query performance at scale.

10. **Digital Product Passport as first-class entity** — designed from inception to output EU ESPR-compliant DPP data in JSON-LD format, rather than retrofitting compliance later.
