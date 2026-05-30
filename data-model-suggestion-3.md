# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Product Lifecycle Management (PLM) · Created: 2026-05-22

## Philosophy

The Hybrid Relational + JSONB approach uses traditional relational tables with strict foreign keys for the core, well-understood PLM entities (items, BOMs, engineering changes) while storing variable, domain-specific, or jurisdiction-dependent data in JSONB columns. This is the architecture pattern used by modern SaaS platforms that must support diverse customer configurations without schema migrations for every variation.

In PLM, the core data model is stable: every implementation has items, revisions, BOMs, change orders, and documents. But the details vary enormously. An aerospace customer needs AS9100 configuration baseline fields. A medical device customer needs FDA 21 CFR Part 11 design history fields. An electronics customer needs IPC-2581 PCB placement data. A European customer needs Digital Product Passport sustainability fields. Rather than adding hundreds of nullable columns or creating per-industry table variants, the hybrid model puts stable, universally-queried fields in typed columns and puts variable, domain-specific fields in JSONB.

PostgreSQL's JSONB support is mature: GIN indexes enable fast containment queries (`@>` operator), JSON path queries allow complex filtering, and partial indexes on JSONB expressions provide targeted query optimisation. The trade-off is that JSONB fields lack schema-level enforcement (CHECK constraints and NOT NULL cannot be applied to individual JSON properties), so application-level validation using JSON Schema is required. For a PLM system that must support multi-industry, multi-jurisdiction deployments from a single codebase, this trade-off is worthwhile.

**Best for:** Multi-industry SaaS PLM platforms that must support diverse customer configurations (aerospace, medical, electronics, automotive) without per-customer schema migrations.

**Trade-offs:**
- (+) Single schema serves all industries and jurisdictions without migration
- (+) Rapid feature development: new fields added via JSONB without DDL changes
- (+) Excellent for MVP/rapid iteration: ship fast, formalise later
- (+) JSONB GIN indexes provide good query performance for containment queries
- (+) Customer-specific fields coexist without affecting other tenants
- (-) No database-level validation on JSONB fields; requires application-level JSON Schema enforcement
- (-) JSONB field naming and structure can drift without governance
- (-) Complex JSONB queries are less readable than simple column queries
- (-) ORM support for JSONB varies; some frameworks treat JSONB as opaque
- (-) Reporting tools may struggle with deeply nested JSONB structures

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 10303 (STEP) | Core item/revision fields are relational; STEP-specific import metadata (AP242 properties) stored in `item_revision.extended_attrs` JSONB |
| IEC 61360 | Component classification properties stored in `item_revision.classification_attrs` JSONB, keyed by IEC 61360 property identifiers |
| ISO 13485 / FDA 21 CFR Part 11 | DHF metadata, validation records stored in `document_revision.regulatory_attrs` JSONB; signature table remains relational for auditability |
| AS9100 Rev D | Configuration baseline metadata and deviation justifications stored in JSONB; core baseline structure is relational |
| REACH / RoHS / CMRT | Substance declarations use typed relational columns for universal fields (CAS number, status); jurisdiction-specific exemption details in JSONB |
| EU ESPR / DPP | DPP data is inherently variable by product category; entire DPP payload stored as validated JSONB with a relational envelope |
| IPC-2581 | PCB-specific placement data (layer, x/y coordinates, rotation) stored in `bom_line.ecad_attrs` JSONB for electronics BOMs |
| ISA-95 / IEC 62264 | Manufacturing routing and work centre references in `bom.manufacturing_attrs` JSONB |
| GS1 GTIN | GTIN stored as a typed relational column on `item` (universally needed, always queried) |

---

## Core Identity & Multi-Tenancy

```sql
CREATE TABLE organisation (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    industry        VARCHAR(50),
    -- Used to determine which JSONB validation schemas apply
    -- e.g., 'aerospace', 'medical_device', 'electronics', 'automotive', 'general'
    subscription_tier VARCHAR(50) DEFAULT 'standard',
    settings        JSONB DEFAULT '{}',
    -- Organisation-level configuration:
    -- {
    --   "revision_scheme": "alpha",          -- 'alpha' (A,B,C) or 'numeric' (1,2,3)
    --   "eco_number_prefix": "ECO",
    --   "require_electronic_signature": true,
    --   "compliance_regulations": ["reach", "rohs", "cmrt"],
    --   "dpp_enabled": false,
    --   "custom_property_schemas": { ... }    -- JSON Schemas for validating JSONB attrs
    -- }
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
    roles           JSONB NOT NULL DEFAULT '[]',
    -- Denormalised role array for fast permission checks:
    -- ["engineer", "ccb_member", "quality_manager"]
    -- Canonical roles are also stored in role/user_role tables
    profile         JSONB DEFAULT '{}',
    -- User preferences, notification settings, UI layout
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organisation_id, email)
);

CREATE TABLE role (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    name            VARCHAR(100) NOT NULL,
    description     TEXT,
    permissions     JSONB NOT NULL DEFAULT '[]',
    -- ["item:create", "item:update", "bom:edit", "eco:approve", "document:release"]
    is_system_role  BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organisation_id, name)
);

CREATE TABLE user_role (
    user_id         UUID NOT NULL REFERENCES app_user(id) ON DELETE CASCADE,
    role_id         UUID NOT NULL REFERENCES role(id) ON DELETE CASCADE,
    site_scope      UUID,    -- NULL = org-wide
    granted_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, role_id)
);
```

---

## Item & Part Management

```sql
CREATE TABLE item_category (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    name            VARCHAR(255) NOT NULL,
    parent_id       UUID REFERENCES item_category(id),
    path            TEXT NOT NULL,           -- ltree-style materialized path: 'electronic.passive.capacitor'
    classification_attrs JSONB DEFAULT '{}',
    -- IEC 61360 classification metadata:
    -- {
    --   "iec_61360_class": "0112/2///62720#AAA123",
    --   "required_properties": ["capacitance", "voltage_rating", "tolerance"],
    --   "property_schemas": {
    --     "capacitance": { "type": "number", "unit": "F" },
    --     "voltage_rating": { "type": "number", "unit": "V" }
    --   }
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_category_path ON item_category(path text_pattern_ops);
CREATE INDEX idx_category_org ON item_category(organisation_id);

CREATE TABLE item (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    number          VARCHAR(100) NOT NULL,
    name            VARCHAR(500) NOT NULL,
    description     TEXT,
    category_id     UUID REFERENCES item_category(id),
    item_type       VARCHAR(50) NOT NULL DEFAULT 'part',
    uom             VARCHAR(20) NOT NULL DEFAULT 'EA',
    lifecycle_phase VARCHAR(50) NOT NULL DEFAULT 'design',
    gtin            VARCHAR(14),
    make_or_buy     VARCHAR(10) DEFAULT 'buy',

    -- *** JSONB extension point for domain-specific item attributes ***
    extended_attrs  JSONB DEFAULT '{}',
    -- Examples by industry:
    --
    -- Aerospace:
    -- {
    --   "cage_code": "1ABC2",
    --   "nsn": "5305-01-234-5678",        -- NATO Stock Number
    --   "criticality": "flight_safety",
    --   "export_control": "EAR99"
    -- }
    --
    -- Medical Device:
    -- {
    --   "device_class": "II",
    --   "fda_product_code": "QBJ",
    --   "udi_di": "08717648201234",        -- Unique Device Identifier
    --   "biocompatibility_tested": true
    -- }
    --
    -- Electronics:
    -- {
    --   "package_type": "QFN-48",
    --   "moisture_sensitivity_level": "3",
    --   "temperature_range": "-40C to +85C",
    --   "rohs_category": "category_1"
    -- }

    created_by      UUID NOT NULL REFERENCES app_user(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organisation_id, number)
);

CREATE INDEX idx_item_org ON item(organisation_id);
CREATE INDEX idx_item_lifecycle ON item(organisation_id, lifecycle_phase);
CREATE INDEX idx_item_gtin ON item(gtin) WHERE gtin IS NOT NULL;
CREATE INDEX idx_item_extended ON item USING GIN (extended_attrs);

CREATE TABLE item_revision (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    item_id         UUID NOT NULL REFERENCES item(id),
    revision_code   VARCHAR(20) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'in_work',
    effective_date  DATE,
    obsolete_date   DATE,
    release_notes   TEXT,
    released_by     UUID REFERENCES app_user(id),
    released_at     TIMESTAMPTZ,

    -- *** JSONB extension for revision-specific properties ***
    properties      JSONB DEFAULT '{}',
    -- Replaces the separate property_definition + item_property_value tables from Model 1.
    -- Validated at application level against category-defined property schemas.
    --
    -- Example (electronic capacitor):
    -- {
    --   "capacitance_uf": 10.0,
    --   "voltage_rating_v": 25,
    --   "tolerance_pct": 10,
    --   "dielectric": "X7R",
    --   "package": "0805",
    --   "weight_g": 0.012
    -- }
    --
    -- Example (mechanical part):
    -- {
    --   "material": "Stainless Steel 316L",
    --   "surface_finish": "Ra 1.6",
    --   "heat_treatment": "solution annealed",
    --   "weight_kg": 0.45,
    --   "drawing_number": "DWG-10042-B"
    -- }

    -- *** JSONB for compliance summary (denormalised from substance declarations) ***
    compliance_summary JSONB DEFAULT '{}',
    -- {
    --   "reach": { "status": "compliant", "last_checked": "2026-03-15", "svhc_count": 0 },
    --   "rohs": { "status": "exempt", "exemption_codes": ["6(c)"], "last_checked": "2026-03-15" },
    --   "conflict_minerals": { "status": "compliant", "cmrt_version": "6.32" }
    -- }

    created_by      UUID NOT NULL REFERENCES app_user(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(item_id, revision_code)
);

CREATE INDEX idx_revision_item ON item_revision(item_id);
CREATE INDEX idx_revision_status ON item_revision(item_id, status);
CREATE INDEX idx_revision_properties ON item_revision USING GIN (properties);
CREATE INDEX idx_revision_compliance ON item_revision USING GIN (compliance_summary);
```

### JSONB Query Examples

```sql
-- Find all items with a specific electronic package type
SELECT i.number, i.name, i.extended_attrs->>'package_type' AS package
FROM item i
WHERE i.organisation_id = :org_id
  AND i.extended_attrs @> '{"package_type": "QFN-48"}';

-- Find all revisions with REACH non-compliance
SELECT ir.id, i.number, ir.revision_code,
       ir.compliance_summary->'reach'->>'status' AS reach_status
FROM item_revision ir
JOIN item i ON i.id = ir.item_id
WHERE i.organisation_id = :org_id
  AND ir.compliance_summary @> '{"reach": {"status": "non_compliant"}}';

-- Find parts by capacitance range (property query)
SELECT i.number, i.name,
       (ir.properties->>'capacitance_uf')::NUMERIC AS capacitance
FROM item_revision ir
JOIN item i ON i.id = ir.item_id
WHERE i.organisation_id = :org_id
  AND ir.status = 'released'
  AND (ir.properties->>'capacitance_uf')::NUMERIC BETWEEN 4.7 AND 47.0
ORDER BY (ir.properties->>'capacitance_uf')::NUMERIC;
```

---

## Bill of Materials

```sql
CREATE TABLE bom (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    item_revision_id UUID NOT NULL REFERENCES item_revision(id),
    bom_type        VARCHAR(20) NOT NULL DEFAULT 'ebom',
    is_current      BOOLEAN NOT NULL DEFAULT true,

    -- *** JSONB for BOM-level manufacturing/process metadata ***
    manufacturing_attrs JSONB DEFAULT '{}',
    -- MBOM-specific (ISA-95 aligned):
    -- {
    --   "routing_id": "RTG-2026-001",
    --   "work_centre": "SMT Line 3",
    --   "setup_time_min": 45,
    --   "cycle_time_min": 2.5,
    --   "yield_pct": 98.5,
    --   "tooling_requirements": ["solder paste stencil rev C", "pick-and-place programme v3.2"]
    -- }
    --
    -- SBOM-specific (service):
    -- {
    --   "service_interval_months": 12,
    --   "field_replaceable": true,
    --   "special_tools": ["torque wrench 25Nm", "ESD mat"]
    -- }

    created_by      UUID NOT NULL REFERENCES app_user(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_bom_item_rev ON bom(item_revision_id);

CREATE TABLE bom_line (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    bom_id          UUID NOT NULL REFERENCES bom(id) ON DELETE CASCADE,
    line_number     INT NOT NULL,
    child_item_id   UUID NOT NULL REFERENCES item(id),
    child_revision_id UUID REFERENCES item_revision(id),
    quantity        NUMERIC(12,4) NOT NULL DEFAULT 1,
    uom             VARCHAR(20) NOT NULL DEFAULT 'EA',
    reference_designator VARCHAR(500),
    find_number     VARCHAR(50),
    notes           TEXT,
    is_substitute   BOOLEAN NOT NULL DEFAULT false,
    substitute_for  UUID REFERENCES bom_line(id),

    -- *** JSONB for line-level extended data ***
    line_attrs      JSONB DEFAULT '{}',
    -- Electronics (IPC-2581):
    -- {
    --   "layer": "top",
    --   "x_mm": 45.2,
    --   "y_mm": 12.8,
    --   "rotation_deg": 90,
    --   "solder_paste": true,
    --   "component_height_mm": 1.2
    -- }
    --
    -- Mechanical:
    -- {
    --   "torque_nm": 25,
    --   "thread_locker": "Loctite 243",
    --   "installation_sequence": 3
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(bom_id, line_number)
);

CREATE INDEX idx_bom_line_bom ON bom_line(bom_id);
CREATE INDEX idx_bom_line_child ON bom_line(child_item_id);
CREATE INDEX idx_bom_line_attrs ON bom_line USING GIN (line_attrs);
```

---

## Engineering Change Management

```sql
CREATE TABLE change_request (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    number          VARCHAR(50) NOT NULL,
    title           VARCHAR(500) NOT NULL,
    description     TEXT NOT NULL,
    reason_code     VARCHAR(50),
    priority        VARCHAR(20) NOT NULL DEFAULT 'medium',
    status          VARCHAR(30) NOT NULL DEFAULT 'draft',
    requested_by    UUID NOT NULL REFERENCES app_user(id),
    assigned_to     UUID REFERENCES app_user(id),
    target_date     DATE,
    closed_at       TIMESTAMPTZ,

    -- *** JSONB for change-request metadata ***
    request_attrs   JSONB DEFAULT '{}',
    -- {
    --   "customer_reference": "CR-2026-0042",
    --   "linked_capa_id": "...",
    --   "risk_assessment": {
    --     "safety_impact": "none",
    --     "cost_impact": "medium",
    --     "schedule_impact": "low"
    --   },
    --   "regulatory_impact": ["fda_submission_required", "notified_body_review"]
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organisation_id, number)
);

CREATE TABLE change_order (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    number          VARCHAR(50) NOT NULL,
    title           VARCHAR(500) NOT NULL,
    description     TEXT NOT NULL,
    change_request_id UUID REFERENCES change_request(id),
    change_type     VARCHAR(30) NOT NULL DEFAULT 'eco',
    status          VARCHAR(30) NOT NULL DEFAULT 'draft',
    priority        VARCHAR(20) NOT NULL DEFAULT 'medium',
    effective_date  DATE,
    initiated_by    UUID NOT NULL REFERENCES app_user(id),

    -- *** JSONB for change-order metadata ***
    order_attrs     JSONB DEFAULT '{}',
    -- {
    --   "effectivity_type": "date",
    --   "effectivity_serial_start": null,
    --   "implementation_plan": "Phase 1: Update BOM. Phase 2: ECN to production.",
    --   "cost_estimate_usd": 15000,
    --   "ai_impact_analysis": {
    --     "affected_assembly_count": 12,
    --     "affected_document_count": 5,
    --     "estimated_cycle_days": 8,
    --     "risk_score": 0.35,
    --     "generated_at": "2026-05-22T10:30:00Z"
    --   }
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organisation_id, number)
);

CREATE TABLE change_affected_item (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    change_order_id UUID NOT NULL REFERENCES change_order(id) ON DELETE CASCADE,
    item_id         UUID NOT NULL REFERENCES item(id),
    from_revision_id UUID REFERENCES item_revision(id),
    to_revision_id  UUID REFERENCES item_revision(id),
    disposition     VARCHAR(30) NOT NULL DEFAULT 'revise',
    notes           TEXT,
    UNIQUE(change_order_id, item_id)
);

CREATE TABLE approval_step (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    entity_type     VARCHAR(50) NOT NULL,
    entity_id       UUID NOT NULL,
    step_order      INT NOT NULL,
    role_required   VARCHAR(100),
    approver_id     UUID REFERENCES app_user(id),
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    decision_at     TIMESTAMPTZ,
    comments        TEXT,
    UNIQUE(entity_type, entity_id, step_order)
);

CREATE TABLE electronic_signature (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    signer_id       UUID NOT NULL REFERENCES app_user(id),
    signature_meaning VARCHAR(50) NOT NULL,
    signed_entity_type VARCHAR(50) NOT NULL,
    signed_entity_id UUID NOT NULL,
    signer_name     VARCHAR(255) NOT NULL,
    signer_title    VARCHAR(255),
    reason          TEXT,
    ip_address      INET,
    signed_at       TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_cr_org_status ON change_request(organisation_id, status);
CREATE INDEX idx_co_org_status ON change_order(organisation_id, status);
CREATE INDEX idx_cai_item ON change_affected_item(item_id);
CREATE INDEX idx_approval_entity ON approval_step(entity_type, entity_id);
CREATE INDEX idx_esig_entity ON electronic_signature(signed_entity_type, signed_entity_id);
```

---

## Document Management

```sql
CREATE TABLE document (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    number          VARCHAR(100) NOT NULL,
    title           VARCHAR(500) NOT NULL,
    doc_type        VARCHAR(50) NOT NULL,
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
    file_name       VARCHAR(500),
    file_size_bytes BIGINT,
    mime_type       VARCHAR(255),
    storage_key     VARCHAR(1000),
    checksum_sha256 VARCHAR(64),
    released_by     UUID REFERENCES app_user(id),
    released_at     TIMESTAMPTZ,

    -- *** JSONB for document-type-specific metadata ***
    regulatory_attrs JSONB DEFAULT '{}',
    -- Medical device DHF:
    -- {
    --   "dhf_section": "design_verification",
    --   "iso_13485_clause": "7.3.6",
    --   "validation_method": "bench_test",
    --   "acceptance_criteria": "Passes 100% of test cases in protocol TP-2026-042"
    -- }
    --
    -- Aerospace:
    -- {
    --   "classification": "ITAR",
    --   "distribution_statement": "D",
    --   "export_control_number": "ECCN 9A004"
    -- }

    created_by      UUID NOT NULL REFERENCES app_user(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(document_id, revision_code)
);

CREATE TABLE item_document (
    item_revision_id    UUID NOT NULL REFERENCES item_revision(id) ON DELETE CASCADE,
    document_revision_id UUID NOT NULL REFERENCES document_revision(id) ON DELETE CASCADE,
    link_type           VARCHAR(30) NOT NULL DEFAULT 'reference',
    PRIMARY KEY (item_revision_id, document_revision_id)
);

CREATE INDEX idx_doc_org ON document(organisation_id);
CREATE INDEX idx_doc_rev_doc ON document_revision(document_id);
CREATE INDEX idx_doc_rev_regulatory ON document_revision USING GIN (regulatory_attrs);
```

---

## Supplier & Compliance

```sql
CREATE TABLE supplier (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    name            VARCHAR(500) NOT NULL,
    code            VARCHAR(50),
    supplier_type   VARCHAR(30) NOT NULL DEFAULT 'manufacturer',
    status          VARCHAR(30) NOT NULL DEFAULT 'approved',
    country_code    CHAR(2),

    -- *** JSONB for supplier qualification data ***
    qualification_attrs JSONB DEFAULT '{}',
    -- {
    --   "duns_number": "123456789",
    --   "cage_code": "1ABC2",
    --   "iso_9001_certified": true,
    --   "iso_9001_expiry": "2027-06-30",
    --   "as9100_certified": false,
    --   "itar_registered": true,
    --   "quality_score": 92.5,
    --   "last_audit_date": "2025-11-15",
    --   "approved_processes": ["cnc_milling", "injection_molding", "pcb_assembly"]
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organisation_id, code)
);

CREATE TABLE manufacturer_part (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    item_id         UUID NOT NULL REFERENCES item(id),
    supplier_id     UUID NOT NULL REFERENCES supplier(id),
    mpn             VARCHAR(200) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'active',
    datasheet_url   VARCHAR(1000),
    lead_time_days  INT,
    min_order_qty   NUMERIC(12,2),

    -- *** JSONB for part-specific supply data ***
    supply_attrs    JSONB DEFAULT '{}',
    -- {
    --   "unit_price_usd": 0.0045,
    --   "price_breaks": [
    --     { "qty": 1000, "price": 0.0045 },
    --     { "qty": 10000, "price": 0.0032 }
    --   ],
    --   "packaging": "tape_and_reel",
    --   "country_of_origin": "TW",
    --   "tariff_code": "8532.24.0040",
    --   "reach_compliant": true,
    --   "rohs_compliant": true,
    --   "lifecycle_forecast": "active_through_2032"
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_supplier_org ON supplier(organisation_id);
CREATE INDEX idx_supplier_qual ON supplier USING GIN (qualification_attrs);
CREATE INDEX idx_mfr_part_item ON manufacturer_part(item_id);
CREATE INDEX idx_mfr_part_mpn ON manufacturer_part(mpn);
CREATE INDEX idx_mfr_part_supply ON manufacturer_part USING GIN (supply_attrs);

-- Compliance: uses typed relational columns for universal data,
-- JSONB for jurisdiction-specific details
CREATE TABLE substance_declaration (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    item_revision_id UUID NOT NULL REFERENCES item_revision(id),
    regulation_code VARCHAR(100) NOT NULL,
    cas_number      VARCHAR(20),
    substance_name  VARCHAR(500) NOT NULL,
    concentration_ppm NUMERIC(12,4),
    status          VARCHAR(30) NOT NULL DEFAULT 'declared',
    exemption_code  VARCHAR(50),

    -- *** JSONB for regulation-specific details ***
    declaration_attrs JSONB DEFAULT '{}',
    -- REACH:
    -- {
    --   "svhc_list_date": "2024-06-14",
    --   "authorisation_number": "REACH/21/4/0",
    --   "sunset_date": "2027-02-21"
    -- }
    --
    -- Conflict Minerals:
    -- {
    --   "mineral_type": "tantalum",
    --   "smelter_id": "CID001200",
    --   "smelter_name": "Global Advanced Metals",
    --   "rmap_status": "conformant",
    --   "country_of_origin": "AU"
    -- }

    declared_by     UUID REFERENCES app_user(id),
    declared_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_substance_item ON substance_declaration(item_revision_id);
CREATE INDEX idx_substance_regulation ON substance_declaration(regulation_code);
CREATE INDEX idx_substance_attrs ON substance_declaration USING GIN (declaration_attrs);
```

---

## Digital Product Passport

```sql
CREATE TABLE digital_product_passport (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    item_revision_id    UUID NOT NULL REFERENCES item_revision(id),
    dpp_identifier      VARCHAR(255) NOT NULL UNIQUE,
    product_category    VARCHAR(100) NOT NULL,

    -- DPP payload is inherently variable by product category.
    -- EU delegated acts define different required fields per category.
    -- Using JSONB allows supporting new categories without schema changes.
    passport_data       JSONB NOT NULL,
    -- Battery (EU Battery Regulation 2027):
    -- {
    --   "battery_type": "lithium_ion",
    --   "capacity_kwh": 75.0,
    --   "carbon_footprint_kg_co2e": 8500,
    --   "recycled_content": {
    --     "cobalt_pct": 16,
    --     "lithium_pct": 6,
    --     "nickel_pct": 6,
    --     "lead_pct": 85
    --   },
    --   "state_of_health_pct": 100,
    --   "expected_lifetime_cycles": 1500,
    --   "collection_rate_target_pct": 73,
    --   "responsible_economic_operator": {
    --     "name": "Acme Battery Corp",
    --     "address": "123 Industrial Way, Munich, DE"
    --   }
    -- }
    --
    -- Textile (EU ESPR):
    -- {
    --   "fibre_composition": [
    --     { "fibre": "organic_cotton", "pct": 60 },
    --     { "fibre": "recycled_polyester", "pct": 40 }
    --   ],
    --   "recyclability_pct": 85,
    --   "durability_cycles": 50,
    --   "microplastic_release_mg_per_wash": 12.5,
    --   "repairability_index": 7.2
    -- }

    schema_version      VARCHAR(20) NOT NULL DEFAULT '1.0',
    published_at        TIMESTAMPTZ,
    registry_url        VARCHAR(1000),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_dpp_item ON digital_product_passport(item_revision_id);
CREATE INDEX idx_dpp_data ON digital_product_passport USING GIN (passport_data);
```

---

## Quality Management

```sql
CREATE TABLE non_conformance_report (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    number          VARCHAR(50) NOT NULL,
    title           VARCHAR(500) NOT NULL,
    description     TEXT NOT NULL,
    severity        VARCHAR(20) NOT NULL DEFAULT 'minor',
    source          VARCHAR(50) NOT NULL,
    item_id         UUID REFERENCES item(id),
    item_revision_id UUID REFERENCES item_revision(id),
    supplier_id     UUID REFERENCES supplier(id),
    disposition     VARCHAR(30),
    status          VARCHAR(30) NOT NULL DEFAULT 'open',
    reported_by     UUID NOT NULL REFERENCES app_user(id),

    -- *** JSONB for NCR-specific details ***
    ncr_attrs       JSONB DEFAULT '{}',
    -- {
    --   "lot_number": "LOT-2026-0456",
    --   "quantity_affected": 250,
    --   "quantity_inspected": 1000,
    --   "defect_type": "dimensional_out_of_spec",
    --   "measurement_data": {
    --     "parameter": "outer_diameter_mm",
    --     "specification": { "nominal": 10.0, "tolerance": 0.05 },
    --     "measured": 10.12
    --   },
    --   "containment_action": "Quarantined remaining lot in Bay 3"
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organisation_id, number)
);

CREATE TABLE capa (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    number          VARCHAR(50) NOT NULL,
    title           VARCHAR(500) NOT NULL,
    description     TEXT NOT NULL,
    capa_type       VARCHAR(20) NOT NULL,
    ncr_id          UUID REFERENCES non_conformance_report(id),
    root_cause      TEXT,
    action_plan     TEXT,
    status          VARCHAR(30) NOT NULL DEFAULT 'open',
    due_date        DATE,
    owner_id        UUID NOT NULL REFERENCES app_user(id),

    -- *** JSONB for CAPA analysis data ***
    analysis_attrs  JSONB DEFAULT '{}',
    -- {
    --   "investigation_method": "5_why",
    --   "why_chain": [
    --     "Dimension out of spec",
    --     "Tool wear exceeded limit",
    --     "Tool change schedule not followed",
    --     "Operator training incomplete",
    --     "Training programme did not cover tool life tracking"
    --   ],
    --   "corrective_actions": [
    --     { "action": "Update training programme", "owner": "Training Manager", "due": "2026-07-01" },
    --     { "action": "Install tool wear sensor", "owner": "Maintenance", "due": "2026-08-15" }
    --   ],
    --   "effectiveness_check": {
    --     "method": "Sample inspection of next 3 lots",
    --     "due_date": "2026-09-01"
    --   }
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organisation_id, number)
);
```

---

## Audit Trail

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    user_id         UUID NOT NULL REFERENCES app_user(id),
    entity_type     VARCHAR(50) NOT NULL,
    entity_id       UUID NOT NULL,
    action          VARCHAR(30) NOT NULL,
    changes         JSONB,
    -- {
    --   "status": { "old": "in_work", "new": "in_review" },
    --   "properties.capacitance_uf": { "old": 10.0, "new": 22.0 }
    -- }
    -- JSONB diff supports both relational and JSONB field changes
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_org_time ON audit_log(organisation_id, created_at DESC);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organisation & Identity | 4 | `organisation`, `app_user`, `role`, `user_role` |
| Item & Part Management | 3 | `item_category`, `item`, `item_revision` (properties in JSONB, not separate tables) |
| Bill of Materials | 2 | `bom`, `bom_line` |
| Engineering Change | 4 | `change_request`, `change_order`, `change_affected_item`, `approval_step` |
| Electronic Signatures | 1 | `electronic_signature` |
| Document Management | 3 | `document`, `document_revision`, `item_document` |
| Supplier & Compliance | 3 | `supplier`, `manufacturer_part`, `substance_declaration` |
| Quality Management | 2 | `non_conformance_report`, `capa` |
| Digital Product Passport | 1 | `digital_product_passport` (content in JSONB) |
| Audit Trail | 1 | `audit_log` |
| **Total** | **24** | ~7 fewer than normalized model due to JSONB absorbing property/config tables |

---

## Key Design Decisions

1. **JSONB for variable fields, relational for universal fields.** Every column that is queried across all customers (number, name, status, lifecycle_phase) is a typed relational column with proper indexes. Fields that vary by industry, customer, or jurisdiction (IEC 61360 properties, IPC-2581 placement data, AS9100 criticality codes) are JSONB.

2. **No separate property_definition or item_property_value tables.** Custom properties live directly in `item_revision.properties` JSONB. This eliminates two tables and the complex pivot queries needed to reconstruct a property sheet from key-value rows. Application-level JSON Schema validation (stored in `item_category.classification_attrs`) enforces property structure per category.

3. **GIN indexes on all JSONB columns.** Every JSONB column has a GIN index to support `@>` containment queries. This makes queries like "find all items with package_type = QFN-48" performant without creating a dedicated column for every possible property.

4. **Compliance summary as JSONB on item_revision.** Rather than requiring a JOIN to a compliance status table for every item display, the compliance summary is denormalised into a JSONB column on `item_revision`. The authoritative substance declarations remain in a separate relational table; the summary is updated whenever declarations change.

5. **Digital Product Passport as JSONB payload.** DPP data requirements vary by product category (batteries, textiles, electronics) and EU delegated acts are still being finalised. A JSONB payload with a version field allows supporting new product categories by defining new JSON Schemas without schema migrations.

6. **Organisation.settings JSONB drives per-tenant configuration.** Revision naming scheme, number prefixes, required compliance regulations, and property validation schemas are all stored in the organisation settings JSONB. This eliminates per-customer database configuration tables.

7. **Roles store permissions as JSONB arrays.** Permission lists on roles are small (typically 5-20 entries) and always loaded in full. Storing them as a JSONB array (`["item:create", "bom:edit"]`) is simpler than a separate permission + role_permission junction for this scale.

8. **BOM line_attrs JSONB for domain-specific placement data.** IPC-2581 component placement coordinates (x, y, rotation, layer) are relevant only to electronics BOMs. Mechanical BOMs need torque specs and thread locker information. JSONB per bom_line handles both without NULL-heavy columns.

9. **Audit log captures JSONB field changes.** The `changes` JSONB column in the audit log can represent diffs for both typed columns (`"status": {"old": "...", "new": "..."}`) and JSONB property changes (`"properties.capacitance_uf": {"old": 10, "new": 22}`), providing unified change tracking.

10. **JSON Schema validation at the application layer.** Each `item_category` can define required properties and their types via `classification_attrs.property_schemas`. The application validates `item_revision.properties` against these schemas on write. This provides the structural guarantee that typed columns provide in Model 1, but with deploy-time rather than migration-time flexibility.
