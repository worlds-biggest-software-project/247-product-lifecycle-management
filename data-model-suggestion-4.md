# Data Model Suggestion 4: Graph-Relational Hybrid

> Project: Product Lifecycle Management (PLM) · Created: 2026-05-22

## Philosophy

The Graph-Relational Hybrid approach uses traditional relational tables for operational CRUD (creating items, managing revisions, tracking change orders) while maintaining a property graph layer for relationship-heavy queries. In PLM, the most expensive and most valuable queries are relationship traversals: "Where is this part used?", "What assemblies are affected by this change?", "Which suppliers provide alternatives for this end-of-life component?", "What is the full impact chain from this failed component to the customer products it ships in?" These are graph problems being forced into relational shapes.

This model implements the graph layer using PostgreSQL `graph_node` and `graph_edge` tables with JSONB properties, avoiding the need for a separate graph database (Neo4j, Amazon Neptune) while providing graph traversal capabilities via recursive CTEs with edge-type filtering. The graph is a secondary index over the relational data: the relational tables remain the source of truth for CRUD operations, while the graph layer is maintained by triggers or application-level event handlers and optimised for traversal queries.

The architecture is inspired by how Siemens Teamcenter uses its PIMANRELATION table to model typed relationships between workspace objects, and by how Aras Innovator's IOM (Item Object Model) exposes a relationship graph through its API. The difference is that this model makes the graph explicit and queryable rather than hiding it inside application logic.

**Best for:** PLM implementations where impact analysis, "Where Used" queries, supply chain risk traversal, and AI-powered change recommendation require fast multi-hop graph traversal across diverse entity types.

**Trade-offs:**
- (+) Multi-hop traversal queries (WHERE USED, impact analysis) are dramatically faster
- (+) Cross-entity relationship queries do not require complex multi-table JOINs
- (+) AI change impact analysis can traverse the graph directly for affected-entity discovery
- (+) New relationship types can be added without schema changes (just new edge types)
- (+) Conflict-of-interest and dependency analysis are natural graph operations
- (-) Dual-write overhead: relational tables AND graph edges must be maintained in sync
- (-) Graph consistency depends on application-level triggers or event handlers
- (-) Recursive CTEs on `graph_edge` are still slower than native graph databases for very deep traversals (>10 hops)
- (-) Developers must understand both relational and graph query patterns
- (-) Increased storage due to graph edge duplication of relationship data

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 10303 (STEP) | STEP product structure maps to graph edges of type `bom_contains`; STEP import populates both relational BOM tables and graph edges |
| OSLC Change Management 3.0 | OSLC CM relationships (affects, relatedChangeRequest, tracksRequirement) map to typed graph edges |
| IEC 62264 / ISA-95 | Manufacturing relationships (material-to-routing, routing-to-work-centre) are graph edges connecting ISA-95 Level 3/4 entities |
| ISO 13485 / FDA 21 CFR Part 11 | Design traceability (requirement -> design -> verification -> validation) is a graph path traversal |
| AS9100 Rev D | Configuration audit: traverse graph from top-level assembly to all leaf components and verify baseline consistency |
| REACH / RoHS | Compliance impact: traverse graph from non-compliant substance through all items that contain it to all assemblies that use those items |
| EU ESPR / DPP | Material composition aggregation: traverse BOM graph to compute total material weight percentages across multi-level assemblies |
| GS1 GTIN | Item-to-GTIN relationship is a graph edge connecting the internal item node to the external identifier |

---

## Relational Core (Operational CRUD)

```sql
-- ============================================================
-- ORGANISATION & USER (identical to other models)
-- ============================================================

CREATE TABLE organisation (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    settings        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE app_user (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    email           VARCHAR(320) NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'active',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organisation_id, email)
);

CREATE TABLE role (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    name            VARCHAR(100) NOT NULL,
    permissions     JSONB NOT NULL DEFAULT '[]',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organisation_id, name)
);

CREATE TABLE user_role (
    user_id         UUID NOT NULL REFERENCES app_user(id) ON DELETE CASCADE,
    role_id         UUID NOT NULL REFERENCES role(id) ON DELETE CASCADE,
    PRIMARY KEY (user_id, role_id)
);

-- ============================================================
-- ITEM & REVISION (relational source of truth)
-- ============================================================

CREATE TABLE item (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    number          VARCHAR(100) NOT NULL,
    name            VARCHAR(500) NOT NULL,
    description     TEXT,
    item_type       VARCHAR(50) NOT NULL DEFAULT 'part',
    uom             VARCHAR(20) NOT NULL DEFAULT 'EA',
    lifecycle_phase VARCHAR(50) NOT NULL DEFAULT 'design',
    gtin            VARCHAR(14),
    extended_attrs  JSONB DEFAULT '{}',
    created_by      UUID NOT NULL REFERENCES app_user(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organisation_id, number)
);

CREATE TABLE item_revision (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    item_id         UUID NOT NULL REFERENCES item(id),
    revision_code   VARCHAR(20) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'in_work',
    effective_date  DATE,
    properties      JSONB DEFAULT '{}',
    compliance_summary JSONB DEFAULT '{}',
    released_by     UUID REFERENCES app_user(id),
    released_at     TIMESTAMPTZ,
    created_by      UUID NOT NULL REFERENCES app_user(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(item_id, revision_code)
);

-- ============================================================
-- BOM (relational source of truth)
-- ============================================================

CREATE TABLE bom (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    item_revision_id UUID NOT NULL REFERENCES item_revision(id),
    bom_type        VARCHAR(20) NOT NULL DEFAULT 'ebom',
    is_current      BOOLEAN NOT NULL DEFAULT true,
    created_by      UUID NOT NULL REFERENCES app_user(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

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
    line_attrs      JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(bom_id, line_number)
);

-- ============================================================
-- CHANGE MANAGEMENT (relational source of truth)
-- ============================================================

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
    order_attrs     JSONB DEFAULT '{}',
    initiated_by    UUID NOT NULL REFERENCES app_user(id),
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
    UNIQUE(change_order_id, item_id)
);

CREATE TABLE approval_step (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    entity_type     VARCHAR(50) NOT NULL,
    entity_id       UUID NOT NULL,
    step_order      INT NOT NULL,
    approver_id     UUID REFERENCES app_user(id),
    role_required   VARCHAR(100),
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    decision_at     TIMESTAMPTZ,
    comments        TEXT
);

CREATE TABLE electronic_signature (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    signer_id       UUID NOT NULL REFERENCES app_user(id),
    signature_meaning VARCHAR(50) NOT NULL,
    signed_entity_type VARCHAR(50) NOT NULL,
    signed_entity_id UUID NOT NULL,
    signer_name     VARCHAR(255) NOT NULL,
    reason          TEXT,
    ip_address      INET,
    signed_at       TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- DOCUMENT MANAGEMENT
-- ============================================================

CREATE TABLE document (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    number          VARCHAR(100) NOT NULL,
    title           VARCHAR(500) NOT NULL,
    doc_type        VARCHAR(50) NOT NULL,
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
    storage_key     VARCHAR(1000),
    checksum_sha256 VARCHAR(64),
    released_at     TIMESTAMPTZ,
    created_by      UUID NOT NULL REFERENCES app_user(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(document_id, revision_code)
);

-- ============================================================
-- SUPPLIER & COMPLIANCE
-- ============================================================

CREATE TABLE supplier (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    name            VARCHAR(500) NOT NULL,
    code            VARCHAR(50),
    status          VARCHAR(30) NOT NULL DEFAULT 'approved',
    country_code    CHAR(2),
    qualification_attrs JSONB DEFAULT '{}',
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
    lead_time_days  INT,
    supply_attrs    JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE substance_declaration (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    item_revision_id UUID NOT NULL REFERENCES item_revision(id),
    regulation_code VARCHAR(100) NOT NULL,
    cas_number      VARCHAR(20),
    substance_name  VARCHAR(500) NOT NULL,
    concentration_ppm NUMERIC(12,4),
    status          VARCHAR(30) NOT NULL DEFAULT 'declared',
    exemption_code  VARCHAR(50),
    declared_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- QUALITY MANAGEMENT
-- ============================================================

CREATE TABLE non_conformance_report (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    number          VARCHAR(50) NOT NULL,
    title           VARCHAR(500) NOT NULL,
    severity        VARCHAR(20) NOT NULL DEFAULT 'minor',
    source          VARCHAR(50) NOT NULL,
    item_id         UUID REFERENCES item(id),
    supplier_id     UUID REFERENCES supplier(id),
    disposition     VARCHAR(30),
    status          VARCHAR(30) NOT NULL DEFAULT 'open',
    ncr_attrs       JSONB DEFAULT '{}',
    reported_by     UUID NOT NULL REFERENCES app_user(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organisation_id, number)
);

CREATE TABLE capa (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisation(id),
    number          VARCHAR(50) NOT NULL,
    title           VARCHAR(500) NOT NULL,
    capa_type       VARCHAR(20) NOT NULL,
    ncr_id          UUID REFERENCES non_conformance_report(id),
    status          VARCHAR(30) NOT NULL DEFAULT 'open',
    owner_id        UUID NOT NULL REFERENCES app_user(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(organisation_id, number)
);

-- Standard indexes on relational tables
CREATE INDEX idx_item_org ON item(organisation_id);
CREATE INDEX idx_item_lifecycle ON item(organisation_id, lifecycle_phase);
CREATE INDEX idx_rev_item ON item_revision(item_id);
CREATE INDEX idx_bom_rev ON bom(item_revision_id);
CREATE INDEX idx_bom_line_bom ON bom_line(bom_id);
CREATE INDEX idx_bom_line_child ON bom_line(child_item_id);
CREATE INDEX idx_co_org_status ON change_order(organisation_id, status);
CREATE INDEX idx_cai_item ON change_affected_item(item_id);
CREATE INDEX idx_mfr_part_item ON manufacturer_part(item_id);
CREATE INDEX idx_substance_item ON substance_declaration(item_revision_id);
```

---

## Graph Layer

```sql
-- ============================================================
-- GRAPH NODE TABLE
-- ============================================================

-- Every entity that participates in graph traversal gets a node.
-- Nodes are created automatically when relational entities are created.

CREATE TABLE graph_node (
    id              UUID PRIMARY KEY,
    -- Same UUID as the entity in the relational table (item.id, document.id, etc.)
    organisation_id UUID NOT NULL,
    node_type       VARCHAR(50) NOT NULL,
    -- 'item', 'item_revision', 'bom', 'document', 'document_revision',
    -- 'change_request', 'change_order', 'supplier', 'manufacturer_part',
    -- 'substance', 'ncr', 'capa', 'user'
    label           VARCHAR(500) NOT NULL,
    -- Human-readable label: item number + name, document title, etc.
    properties      JSONB DEFAULT '{}',
    -- Cached properties for graph queries without joining back to relational tables:
    -- { "number": "PRT-001234", "status": "released", "item_type": "part" }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_gn_org ON graph_node(organisation_id);
CREATE INDEX idx_gn_type ON graph_node(node_type);
CREATE INDEX idx_gn_org_type ON graph_node(organisation_id, node_type);
CREATE INDEX idx_gn_properties ON graph_node USING GIN (properties);
CREATE INDEX idx_gn_label ON graph_node USING GIN (label gin_trgm_ops);
-- Trigram index for fuzzy text search on labels

-- ============================================================
-- GRAPH EDGE TABLE
-- ============================================================

-- Typed, directed edges between nodes.
-- Edge types encode the semantic relationship.

CREATE TABLE graph_edge (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    source_id       UUID NOT NULL REFERENCES graph_node(id) ON DELETE CASCADE,
    target_id       UUID NOT NULL REFERENCES graph_node(id) ON DELETE CASCADE,
    edge_type       VARCHAR(100) NOT NULL,
    -- Edge type vocabulary:
    --
    -- BOM relationships:
    --   'bom_contains'          item_revision -> item (parent contains child)
    --   'bom_substitute'        item -> item (approved substitute)
    --
    -- Revision relationships:
    --   'has_revision'          item -> item_revision
    --   'supersedes'            item_revision -> item_revision (newer supersedes older)
    --
    -- Document relationships:
    --   'documented_by'         item_revision -> document_revision
    --   'specifies'             document_revision -> item_revision
    --
    -- Change relationships:
    --   'requests_change'       change_request -> item
    --   'implements_change'     change_order -> change_request
    --   'affects'               change_order -> item_revision (OSLC CM: affects)
    --   'produces_revision'     change_order -> item_revision (the new revision)
    --
    -- Supply chain relationships:
    --   'supplied_by'           item -> supplier
    --   'manufactured_by'       manufacturer_part -> supplier
    --   'has_manufacturer_part' item -> manufacturer_part
    --   'alternative_to'        manufacturer_part -> manufacturer_part
    --
    -- Compliance relationships:
    --   'contains_substance'    item_revision -> substance
    --   'regulated_by'          substance -> compliance_regulation
    --
    -- Quality relationships:
    --   'ncr_for'               ncr -> item
    --   'ncr_against_supplier'  ncr -> supplier
    --   'capa_for_ncr'          capa -> ncr
    --   'capa_triggers_eco'     capa -> change_order
    --
    -- Traceability relationships:
    --   'traces_to'             requirement -> design_element
    --   'verified_by'           design_element -> test_evidence
    --
    properties      JSONB DEFAULT '{}',
    -- Edge-specific data:
    -- For 'bom_contains': { "quantity": 4, "uom": "EA", "ref_designator": "R1-R4", "find_number": "5" }
    -- For 'affects': { "disposition": "revise", "from_revision": "B", "to_revision": "C" }
    -- For 'contains_substance': { "concentration_ppm": 850, "status": "exempt" }
    -- For 'supplied_by': { "lead_time_days": 14, "mpn": "LMK107BJ106MA-T" }
    weight          NUMERIC(12,4) DEFAULT 1.0,
    -- Numeric weight for shortest-path and ranking algorithms.
    -- For 'bom_contains': quantity. For 'alternative_to': preference score.
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(source_id, target_id, edge_type)
    -- Only one edge of each type between two nodes
);

CREATE INDEX idx_ge_source ON graph_edge(source_id);
CREATE INDEX idx_ge_target ON graph_edge(target_id);
CREATE INDEX idx_ge_type ON graph_edge(edge_type);
CREATE INDEX idx_ge_source_type ON graph_edge(source_id, edge_type);
CREATE INDEX idx_ge_target_type ON graph_edge(target_id, edge_type);
CREATE INDEX idx_ge_org ON graph_edge(organisation_id);
CREATE INDEX idx_ge_properties ON graph_edge USING GIN (properties);
```

---

## Graph Traversal Queries

### Where Used (Multi-Level)

```sql
-- Find all assemblies that use a given part, traversing the full BOM graph.
-- This replaces the recursive CTE on bom_line from Model 1.

WITH RECURSIVE where_used AS (
    -- Base: direct parents of the target item
    SELECT
        ge.source_id AS parent_node_id,
        gn.label AS parent_label,
        gn.properties->>'number' AS parent_number,
        ge.properties->>'quantity' AS quantity,
        1 AS depth,
        ARRAY[ge.target_id, ge.source_id] AS path
    FROM graph_edge ge
    JOIN graph_node gn ON gn.id = ge.source_id
    WHERE ge.target_id = :target_item_id
      AND ge.edge_type = 'bom_contains'
      AND ge.organisation_id = :org_id

    UNION ALL

    -- Recursive: parents of parents
    SELECT
        ge.source_id,
        gn.label,
        gn.properties->>'number',
        ge.properties->>'quantity',
        wu.depth + 1,
        wu.path || ge.source_id
    FROM where_used wu
    JOIN graph_edge ge ON ge.target_id = wu.parent_node_id
        AND ge.edge_type = 'bom_contains'
    JOIN graph_node gn ON gn.id = ge.source_id
    WHERE wu.depth < 20                    -- safety limit
      AND NOT ge.source_id = ANY(wu.path)  -- cycle detection
)
SELECT parent_node_id, parent_number, parent_label, depth
FROM where_used
ORDER BY depth, parent_number;
```

### ECO Impact Analysis (Multi-Entity Traversal)

```sql
-- Given a proposed change to an item, find ALL affected entities:
-- assemblies that use it, documents that reference it, ECOs that previously changed it,
-- suppliers that provide it, and NCRs filed against it.
-- This would require 5+ separate queries in a pure relational model.

WITH RECURSIVE impact AS (
    -- Start from the changed item
    SELECT
        :changed_item_id AS node_id,
        'origin' AS relationship,
        0 AS depth,
        ARRAY[:changed_item_id] AS path

    UNION ALL

    -- Traverse outward along all relevant edge types
    SELECT
        CASE WHEN ge.source_id = imp.node_id THEN ge.target_id ELSE ge.source_id END,
        ge.edge_type,
        imp.depth + 1,
        imp.path || CASE WHEN ge.source_id = imp.node_id THEN ge.target_id ELSE ge.source_id END
    FROM impact imp
    JOIN graph_edge ge ON (ge.source_id = imp.node_id OR ge.target_id = imp.node_id)
    WHERE imp.depth < 5  -- limit traversal depth
      AND ge.edge_type IN (
          'bom_contains',        -- assemblies using this part
          'documented_by',       -- documents referencing this part
          'affects',             -- previous ECOs that changed this part
          'supplied_by',         -- suppliers providing this part
          'ncr_for',             -- quality issues with this part
          'contains_substance',  -- substances in this part
          'has_manufacturer_part' -- manufacturer alternatives
      )
      AND NOT (CASE WHEN ge.source_id = imp.node_id THEN ge.target_id ELSE ge.source_id END) = ANY(imp.path)
)
SELECT
    gn.id,
    gn.node_type,
    gn.label,
    gn.properties,
    imp.relationship,
    imp.depth
FROM impact imp
JOIN graph_node gn ON gn.id = imp.node_id
WHERE imp.depth > 0  -- exclude origin
ORDER BY imp.depth, gn.node_type, gn.label;
```

### Compliance Impact Chain

```sql
-- A substance has been added to the REACH SVHC Candidate List.
-- Find ALL items and assemblies that contain this substance,
-- traversing from substance -> item_revision -> parent assemblies.

WITH RECURSIVE compliance_impact AS (
    -- Items directly containing the substance
    SELECT
        ge.source_id AS item_revision_id,
        gn.label AS item_label,
        gn.properties->>'number' AS item_number,
        ge.properties->>'concentration_ppm' AS concentration_ppm,
        1 AS depth,
        ARRAY[ge.source_id] AS path
    FROM graph_edge ge
    JOIN graph_node gn ON gn.id = ge.source_id
    WHERE ge.target_id = :substance_node_id
      AND ge.edge_type = 'contains_substance'

    UNION ALL

    -- Assemblies containing those items (via BOM graph)
    SELECT
        ge.source_id,
        gn.label,
        gn.properties->>'number',
        NULL,
        ci.depth + 1,
        ci.path || ge.source_id
    FROM compliance_impact ci
    -- Need to traverse from item_revision up to item, then find BOM parents
    JOIN graph_edge ge ON ge.target_id = (
        SELECT ge2.source_id FROM graph_edge ge2
        WHERE ge2.target_id = ci.item_revision_id AND ge2.edge_type = 'has_revision'
        LIMIT 1
    )
    JOIN graph_node gn ON gn.id = ge.source_id
    WHERE ge.edge_type = 'bom_contains'
      AND ci.depth < 15
      AND NOT ge.source_id = ANY(ci.path)
)
SELECT item_number, item_label, concentration_ppm, depth
FROM compliance_impact
ORDER BY depth, item_number;
```

### Component Substitution Discovery

```sql
-- Find all approved substitutes for an end-of-life component,
-- including alternatives sourced from different suppliers.

SELECT
    gn_alt.label AS alternative_label,
    gn_alt.properties->>'number' AS alternative_number,
    ge_alt.properties->>'preference_score' AS preference,
    gn_sup.label AS supplier_name,
    ge_sup.properties->>'lead_time_days' AS lead_time,
    ge_sup.properties->>'mpn' AS mpn,
    ge_mfr.properties->>'lifecycle_status' AS lifecycle_status
FROM graph_edge ge_alt
JOIN graph_node gn_alt ON gn_alt.id = ge_alt.target_id
-- Find suppliers for each alternative
LEFT JOIN graph_edge ge_mfr ON ge_mfr.source_id = gn_alt.id AND ge_mfr.edge_type = 'has_manufacturer_part'
LEFT JOIN graph_node gn_mfr ON gn_mfr.id = ge_mfr.target_id
LEFT JOIN graph_edge ge_sup ON ge_sup.source_id = gn_mfr.id AND ge_sup.edge_type = 'manufactured_by'
LEFT JOIN graph_node gn_sup ON gn_sup.id = ge_sup.target_id
WHERE ge_alt.source_id = :eol_item_id
  AND ge_alt.edge_type IN ('bom_substitute', 'alternative_to')
ORDER BY (ge_alt.properties->>'preference_score')::NUMERIC DESC NULLS LAST;
```

---

## Graph Maintenance (Trigger-Based Sync)

```sql
-- ============================================================
-- TRIGGERS TO SYNC RELATIONAL DATA TO GRAPH LAYER
-- ============================================================

-- When an item is created, create a graph node
CREATE OR REPLACE FUNCTION sync_item_to_graph() RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO graph_node (id, organisation_id, node_type, label, properties)
    VALUES (
        NEW.id,
        NEW.organisation_id,
        'item',
        NEW.number || ' - ' || NEW.name,
        jsonb_build_object(
            'number', NEW.number,
            'name', NEW.name,
            'item_type', NEW.item_type,
            'lifecycle_phase', NEW.lifecycle_phase,
            'uom', NEW.uom
        )
    )
    ON CONFLICT (id) DO UPDATE SET
        label = EXCLUDED.label,
        properties = EXCLUDED.properties,
        updated_at = now();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_item_graph
    AFTER INSERT OR UPDATE ON item
    FOR EACH ROW EXECUTE FUNCTION sync_item_to_graph();

-- When a BOM line is created, create graph edges
CREATE OR REPLACE FUNCTION sync_bom_line_to_graph() RETURNS TRIGGER AS $$
DECLARE
    v_parent_item_id UUID;
    v_org_id UUID;
BEGIN
    -- Find the parent item via bom -> item_revision -> item
    SELECT i.id, i.organisation_id INTO v_parent_item_id, v_org_id
    FROM bom b
    JOIN item_revision ir ON ir.id = b.item_revision_id
    JOIN item i ON i.id = ir.item_id
    WHERE b.id = NEW.bom_id;

    IF TG_OP = 'DELETE' THEN
        DELETE FROM graph_edge
        WHERE source_id = v_parent_item_id
          AND target_id = OLD.child_item_id
          AND edge_type = 'bom_contains';
        RETURN OLD;
    END IF;

    INSERT INTO graph_edge (organisation_id, source_id, target_id, edge_type, properties, weight)
    VALUES (
        v_org_id,
        v_parent_item_id,
        NEW.child_item_id,
        'bom_contains',
        jsonb_build_object(
            'quantity', NEW.quantity,
            'uom', NEW.uom,
            'line_number', NEW.line_number,
            'reference_designator', NEW.reference_designator,
            'find_number', NEW.find_number,
            'bom_id', NEW.bom_id
        ),
        NEW.quantity
    )
    ON CONFLICT (source_id, target_id, edge_type) DO UPDATE SET
        properties = EXCLUDED.properties,
        weight = EXCLUDED.weight;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_bom_line_graph
    AFTER INSERT OR UPDATE OR DELETE ON bom_line
    FOR EACH ROW EXECUTE FUNCTION sync_bom_line_to_graph();

-- When a change_affected_item is created, create 'affects' edge
CREATE OR REPLACE FUNCTION sync_eco_affected_to_graph() RETURNS TRIGGER AS $$
DECLARE
    v_org_id UUID;
BEGIN
    SELECT organisation_id INTO v_org_id FROM change_order WHERE id = NEW.change_order_id;

    INSERT INTO graph_edge (organisation_id, source_id, target_id, edge_type, properties)
    VALUES (
        v_org_id,
        NEW.change_order_id,
        NEW.item_id,
        'affects',
        jsonb_build_object('disposition', NEW.disposition)
    )
    ON CONFLICT (source_id, target_id, edge_type) DO UPDATE SET
        properties = EXCLUDED.properties;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_eco_affected_graph
    AFTER INSERT OR UPDATE ON change_affected_item
    FOR EACH ROW EXECUTE FUNCTION sync_eco_affected_to_graph();

-- Similar triggers for: item_revision, document, document_revision,
-- supplier, manufacturer_part, substance_declaration, ncr, capa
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
| Item & Revision | 2 | `item`, `item_revision` |
| Bill of Materials | 2 | `bom`, `bom_line` |
| Change Management | 4 | `change_request`, `change_order`, `change_affected_item`, `approval_step` |
| Electronic Signatures | 1 | `electronic_signature` |
| Document Management | 2 | `document`, `document_revision` |
| Supplier & Compliance | 3 | `supplier`, `manufacturer_part`, `substance_declaration` |
| Quality Management | 2 | `non_conformance_report`, `capa` |
| **Graph Layer** | **2** | **`graph_node`, `graph_edge`** |
| Audit Trail | 1 | `audit_log` |
| **Total** | **23** | Relational tables + 2 graph tables; graph maintained by triggers |

---

## Key Design Decisions

1. **Graph as secondary index, not primary store.** The relational tables remain the source of truth for all CRUD operations. The graph layer (`graph_node`, `graph_edge`) is a materialized relationship index maintained by PostgreSQL triggers. If the graph becomes corrupted, it can be rebuilt from the relational data.

2. **Typed edges with a controlled vocabulary.** Edge types (`bom_contains`, `affects`, `documented_by`, `supplied_by`, etc.) form a controlled vocabulary that maps to OSLC CM relationship types and PLM domain semantics. New relationship types (e.g., `traces_to` for MBSE requirements traceability) can be added without schema changes.

3. **JSONB properties on both nodes and edges.** Node properties cache frequently-accessed entity attributes (number, name, status) to avoid joining back to relational tables during graph traversal. Edge properties carry relationship-specific data (quantity, disposition, concentration).

4. **Cycle detection in recursive CTEs.** BOM graphs should be DAGs (directed acyclic graphs), but data errors can create cycles. The `path` array and `NOT ... = ANY(path)` guard prevent infinite recursion.

5. **Single-database architecture using PostgreSQL.** Avoids the operational complexity of running a separate graph database (Neo4j, Amazon Neptune) alongside PostgreSQL. For PLM workloads where graph traversal depth is typically 5-15 hops, PostgreSQL recursive CTEs with proper indexing are performant.

6. **Trigger-based synchronisation.** Using `AFTER INSERT/UPDATE/DELETE` triggers on relational tables ensures the graph is always consistent with the relational data within the same transaction. This is simpler and more reliable than application-level dual-write.

7. **Edge weight for ranking and optimisation.** The `weight` column on `graph_edge` enables shortest-path and ranking algorithms. For BOM edges, weight equals quantity. For substitution edges, weight can represent preference score. This supports AI-powered component recommendation.

8. **Trigram index on node labels.** The `gin_trgm_ops` index on `graph_node.label` enables fuzzy text search across all entity types. "Find anything related to 'capacitor'" becomes a single indexed query across items, documents, suppliers, and change orders.

9. **Multi-entity impact analysis in a single query.** The ECO Impact Analysis query above traverses across items, documents, suppliers, and quality records in one recursive CTE. In a pure relational model, this would require separate queries against 5+ tables and application-level aggregation.

10. **Graph enables future AI capabilities.** The explicit graph structure is directly consumable by graph neural networks (GNNs) for change impact prediction, by PageRank-style algorithms for identifying critical components, and by community detection algorithms for identifying product families and supply chain clusters.
