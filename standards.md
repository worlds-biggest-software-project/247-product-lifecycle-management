# Standards & API Reference

> Project: Product Lifecycle Management (PLM) · Generated: 2026-05-03

## Industry Standards & Specifications

### ISO Standards

**ISO 10303 — STEP (Standard for the Exchange of Product model data)**
- URL: https://www.steptools.com/stds/step/ · https://en.wikipedia.org/wiki/ISO_10303
- The foundational standard for exchanging 3D CAD and product manufacturing information (PMI) between systems. Subdivided into approximately 700 underlying parts; AP242 is the current choice for CAD import/export between PLM and CAD tools. ISO 10303-233 specifically addresses PLM data exchange. An AI-native PLM must support STEP import/export to interoperate with design tools and comply with aerospace and defence programme requirements.

**ISO 8000 — Data Quality**
- URL: https://www.iso.org/standard/81745.html · https://eccma.org/what-is-iso-8000/
- Defines requirements for the exchange and quality of master data, including product data, supplier data, and asset data. ISO 8000-100 specifically addresses the exchange of characteristic data for master data. Relevant to PLM implementations migrating data from legacy systems or sharing part data across supply chains. Data is expressed in XML format for system interoperability.

**ISO 13485:2016 — Medical Devices Quality Management Systems**
- URL: https://www.iso.org/standard/59752.html
- The international standard for QMS in the design and manufacture of medical devices. Confirmed current in 2025; incorporated by reference into the US FDA Quality Management System Regulation (QMSR) effective February 2026, replacing 21 CFR Part 820. PLM systems serving medical device manufacturers must support design history file (DHF) management, document control with electronic signatures, and CAPA workflows in compliance with this standard.

**ISO 44001:2017 — Collaborative Business Relationship Management Systems**
- URL: https://www.iso.org/standard/72798.html
- Specifies requirements for establishing and managing collaborative business relationships, including supplier and contract manufacturer partnerships. Relevant to PLM supplier collaboration portals and multi-enterprise BOM sharing workflows.

### W3C & IETF Standards

**OSLC — Open Services for Lifecycle Collaboration**
- URL: https://open-services.net/
- An OASIS-governed set of RESTful web services specifications for integrating tools across the product and software lifecycle. Built on W3C RDF, HTTP, and Linked Data principles, OSLC defines domain-specific specs covering change management, requirements management, quality management, architecture management, and automation. Nearly all enterprise PLM vendors (Siemens, PTC, IBM, Aras) expose OSLC endpoints for integrating PLM with ALM, requirements tools, and test management. An AI-native PLM should implement OSLC Change Management and Requirements Management specs to participate in the standard enterprise toolchain.
- Specifications: https://open-services.net/specifications/

**RFC 6749 — The OAuth 2.0 Authorization Framework**
- URL: https://datatracker.ietf.org/doc/html/rfc6749
- The foundational IETF standard for delegated authorisation used by all modern PLM APIs. PLM REST APIs authenticate integrations (ERP, MES, CAD connectors) using OAuth 2.0 bearer tokens with client credentials or authorisation code flows. All vendor APIs surveyed (Arena, Windchill, Teamcenter, OpenBOM) use OAuth 2.0.

**RFC 7519 — JSON Web Token (JWT)**
- URL: https://datatracker.ietf.org/doc/html/rfc7519
- Defines the JWT format used as OAuth 2.0 access tokens in PLM API authentication. PLM systems encode role, organisation, and permission claims in JWTs to enforce fine-grained access control on product data.

**OpenID Connect 1.0**
- URL: https://openid.net/developers/how-connect-works/
- An identity layer on top of OAuth 2.0 that adds authentication and SSO. Enterprise PLM deployments integrate with corporate identity providers (Okta, Azure AD, Keycloak) via OIDC for single sign-on and user provisioning. A new PLM platform should support OIDC for enterprise SSO compatibility.

### Data Model & API Specifications

**OpenAPI Specification 3.x**
- URL: https://swagger.io/specification/
- The standard machine-readable description format for RESTful APIs. PTC Windchill REST Services expose a Swagger/OpenAPI catalogue; OpenBOM has published an OpenAPI specification explicitly to support AI-built integrations. An AI-native PLM should publish a complete OpenAPI 3.1 specification to enable code generation, documentation, and AI agent tool use.

**ISO 10303 AP242 — Managed Model-Based 3D Engineering**
- URL: https://www.steptools.com/stds/step/ap242.html
- The current Application Protocol for exchanging CAD geometry, GD&T, and product manufacturing information. The mandatory exchange format for aerospace (ASD, LOTAR) and automotive (ProSTEP) digital continuity programmes. Relevant to PLM CAD data ingestion and long-term archival requirements.

**IEC 61360 — Standard Data Element Types with Associated Classification Scheme**
- URL: https://cdd.iec.ch · https://en.wikipedia.org/wiki/ISO_13584 (related PLIB)
- Defines a classification scheme and property model for electrotechnical components. Used in PLM component libraries and classification catalogues to standardise part attributes (voltage, current rating, tolerance, package type) across the supply chain. IEC 61360-7:2024 introduces cross-domain concept dictionary. Relevant for electronics PLM and component management features.

**IPC-2581 — Generic Requirements for Implementation of Printed Board Assembly**
- URL: http://www.ipc2581.com/
- Open, vendor-neutral XML-based file format for transferring PCB design data (layer stack-ups, netlists, drill files, component placements) between EDA tools and manufacturing. IPC-2581C adds bidirectional DFX intelligence for Industry 4.0. An AI-native PLM targeting electronics manufacturers should support IPC-2581 import for ECAD BOM extraction alongside STEP for MCAD data.

### Manufacturing & Enterprise Integration Standards

**IEC 62264 / ANSI ISA-95 — Enterprise-Control System Integration**
- URL: https://www.isa.org/standards-and-publications/isa-standards/isa-95-standard · https://blog.ansi.org/ansi/ansi-isa-95-00-01-2025-enterprise-control-system/
- Eight-part international standard defining models and terminology for integrating ERP (Level 4) with MES and shop-floor control systems (Level 3). ANSI/ISA 95.00.01-2025 is the latest revision. Defines the MBOM/PBOM/routing data structures that PLM pushes to MES during manufacturing handoff. Compliance with ISA-95 data models ensures PLM-to-MES integration follows a standard contract rather than bespoke interfaces.

**GS1 General Specifications 25.0 (2025)**
- URL: https://www.gs1.org/standards/id-keys/gtin
- Defines Global Trade Item Numbers (GTIN) and barcode/Digital Link encoding for product identification across the supply chain. GTINs serve as the universal product identifier linking PLM item masters to ERP material masters, WMS, and customer catalogues. By 2027, GS1 Digital Link QR codes will replace traditional UPCs, embedding GTIN with additional product data attributes that PLM systems will need to populate and publish.

### Security & Compliance Standards

**FDA 21 CFR Part 11 / EU Annex 11 — Electronic Records and Electronic Signatures**
- URL: https://www.fda.gov/regulatory-information/search-fda-guidance-documents/part-11-electronic-records-electronic-signatures-scope-and-application
- US and EU regulatory requirements for electronic signatures and audit trails in regulated industries (pharmaceutical, medical device, food). PLM document control modules must comply with Part 11 to serve medical device and pharma customers, requiring time-stamped, non-repudiable electronic signature workflows with complete audit history.

**EU Ecodesign for Sustainable Products Regulation (ESPR) / Digital Product Passport**
- URL: https://www.circularise.com/blogs/dpps-required-by-eu-legislation-across-sectors
- The ESPR (in force July 2024) mandates Digital Product Passports for categories of products sold in the EU, rolling out 2026–2030. PLM is the natural source system for DPP data (materials, components, repairability, recyclability, compliance declarations). Eight harmonised standards for DPP data and interoperability are expected by 2026. The EU will deploy a central DPP registry with mandatory APIs by July 2026. Battery Passport is mandatory from February 2027 for EV/industrial batteries >2 kWh. An AI-native PLM should be architected to generate DPP outputs from the product data model.

**AS9100 Rev D / EN 9100:2018 — Aerospace Quality Management Systems**
- URL: https://www.sae.org/standards/content/as9100d/
- The aerospace and defence quality management standard that mandates rigorous configuration management, engineering change control, and traceability. PLM systems must support AS9100-compliant change workflows with baseline management and configuration audit capabilities to serve aerospace customers.

### MCP Server Specifications

**Model Context Protocol (MCP)**
- URL: https://modelcontextprotocol.io/
- Anthropic's open protocol for connecting AI assistants to data sources and tools. An AI-native PLM should expose an MCP server so that Claude and other AI agents can query BOM data, search the part catalogue, retrieve engineering change status, and initiate change request drafts directly from conversational AI interfaces without bespoke integrations. Relevant tool categories: resources (BOM lines, parts, documents), tools (search, create change request, check compliance status), and prompts (impact analysis templates).

---

## Similar Products — Developer Documentation & APIs

### Siemens Teamcenter

- **Description:** The market-leading enterprise PLM platform for discrete manufacturing, covering multi-domain BOM, engineering change, CAD data management, and digital thread.
- **API Documentation:** https://developer.siemens.com/apis.html · https://docs.plm.automation.siemens.com/docs/tc_mx/2.1/en_US/TcConnectorAPI/services_api_reference.html
- **SDKs/Libraries:** Siemens SDK Catalog at developer.siemens.com; PLMXML Java/C++ SDKs; Teamcenter ITK (Integration Toolkit) C API for server-side extensions
- **Developer Guide:** https://developer.siemens.com/docs.html — requires Siemens developer account; Teamcenter Services API Reference at docs.plm.automation.siemens.com
- **Standards:** REST (Teamcenter X and Cloud APIs); SOAP/WSDL (legacy on-prem); OSLC for ALM integration; PLMXML for data exchange
- **Authentication:** OAuth 2.0 (Teamcenter X); LDAP/SSO via Teamcenter Security Services (on-prem)

### PTC Windchill

- **Description:** Enterprise PLM with the deepest Creo CAD integration, strong BOM transformation, and aerospace/defence pedigree.
- **API Documentation:** https://support.ptc.com/help/windchill_rest_services/r2.0/en/windchill_rest_services/WCCG_RESTAPIsWRS.html · https://support.ptc.com/help/windchill_rest_services/r1.6/en/windchill_rest_services/API_catalog.html
- **SDKs/Libraries:** Windchill Customization SDK (Java); PTC Integration Toolkit (Java-based); Python API via dltHub community connector
- **Developer Guide:** PTC Support Portal (support.ptc.com) — requires PTC account; API Catalog accessible from running Windchill instance
- **Standards:** REST/OData with Swagger/OpenAPI catalogue; OSLC for external tool integration; SOAP (legacy WRS 1.x)
- **Authentication:** OAuth 2.0; SSO via SAML/OIDC with corporate IdP

### Arena PLM (PTC)

- **Description:** Cloud-native PLM + QMS for electronics and medical device manufacturers; fast time-to-value with strong FDA and IPC compliance.
- **API Documentation:** https://github.com/ptc-arena/arena-restapi-doc · https://www.arenasolutions.com/blog/introducing-arena-api-application-programming-interface/
- **SDKs/Libraries:** No official SDK; community JavaScript/Python examples on GitHub at github.com/ptc-arena; Prismatic component for low-code integration at prismatic.io/docs/components/arena-plm/
- **Developer Guide:** Arena Help Center developer documentation; GitHub REST API doc repository
- **Standards:** REST/JSON; supports integration via Arena Connect middleware layer
- **Authentication:** OAuth 2.0

### Dassault Systèmes 3DEXPERIENCE (ENOVIA)

- **Description:** Unified PLM, simulation, and MBSE platform; best-in-class for CATIA-centric and aerospace complex systems engineering.
- **API Documentation:** https://www.3ds.com/support/documentation/developer-guides · https://plmcoach.com/3dexperience-web-services-guide/
- **SDKs/Libraries:** CAA (Component Application Architecture) SDK for server-side extensions; 3DEXPERIENCE Web Services (REST-only from R2019x onwards); FCS (File Collaboration Server) SDK
- **Developer Guide:** 3DEXPERIENCE Developer Assistance Portal — requires 3DS Support account; 3DEXPERIENCE platform Openness overview at 3ds.com/3dexperience/openness
- **Standards:** REST/JSON (all public APIs from R2019x); RDF/OSLC for linked data; event-driven via JMS message bus for async workflows
- **Authentication:** OAuth 2.0 (Passport 3DS identity platform); SAML SSO with enterprise IdP

### Aras Innovator

- **Description:** Open-platform, low-code enterprise PLM with resilient upgrade architecture; strong in aerospace, defence, and automotive.
- **API Documentation:** https://aras.com/en/support/documentation · https://www.aras.com/community/DocumentationLibrary/ALL%20PDFs/DevOps/IOM%20SDK/15.0.1/Aras%20IOM%20SDK%20-%20Programmer's%20Guide.pdf
- **SDKs/Libraries:** IOM (Item Object Model) .NET SDK (primary); REST API (secondary, JSON); community Innovator.Client library at github.com/erdomke/Innovator.Client; ArasLabs GitHub at github.com/ArasLabs
- **Developer Guide:** Aras IOM SDK Programmer's Guide (Document D-009381, updated April 2025); Aras Innovator 2025 Release Notes and Programmer's Guide at aras.com/en/support/documentation
- **Standards:** REST/JSON and SOAP/AML (Aras Markup Language); no public OpenAPI spec
- **Authentication:** OAuth 2.0 (via Aras OAuth server); LDAP for on-prem deployments

### OpenBOM

- **Description:** Lightweight BOM collaboration and PDM-lite tool for hardware startups and SMBs; excellent CAD plugin ecosystem.
- **API Documentation:** https://help.openbom.com/api/ · https://help.openbom.com/openbom-rest-api-v1/
- **SDKs/Libraries:** No official SDK; REST API with JSON responses; Swagger/OpenAPI specification published 2025 (see blog.openbom.com)
- **Developer Guide:** OpenBOM Training Library at help.openbom.com; API base URL: https://developer-api.openbom.com/
- **Standards:** REST/JSON; OpenAPI specification published 2025; webhook support for event-driven workflows (save revision event)
- **Authentication:** Application Key header (X-OpenBOM-AppKey) plus access token; API key obtained from OpenBOM support

### Oracle Agile PLM / Fusion PLM

- **Description:** Enterprise PLM with the strongest compliance tooling and tightest Oracle ERP integration; AI component replacement agents in 2026.
- **API Documentation:** https://www.oracle.com/scm/product-lifecycle-management/technical-resources/documentation/agile/ · https://docs.oracle.com/cd/E83928_04/otn/pdf/integration/html_agaap/output/toc.htm
- **SDKs/Libraries:** Agile PLM Java SDK (legacy 9.x); Oracle Fusion PLM REST APIs via Oracle Integration Cloud; Oracle SCM Cloud REST API
- **Developer Guide:** Agile PLM SDK Developer Guide (Release 9.3.6) at docs.oracle.com; Oracle Fusion Cloud API reference at docs.oracle.com/en/cloud/saas/
- **Standards:** REST/JSON (Oracle Fusion PLM); SOAP/WSDL (Agile PLM legacy 9.x); Oracle Integration Cloud for middleware orchestration
- **Authentication:** OAuth 2.0 / SAML SSO (Fusion PLM); basic auth + session token (Agile PLM legacy)

### SAP PLM / SAP Integrated Product Development (IPD)

- **Description:** PLM deeply integrated with SAP S/4HANA ERP; unmatched data consistency from engineering BOM to production BOM for SAP customers.
- **API Documentation:** https://api.sap.com/ (SAP API Business Hub) — search "Product Lifecycle Management"
- **SDKs/Libraries:** SAP CAL (Cloud Acceleration Library); SAP BTP (Business Technology Platform) SDK for Java, Node.js, Python; ABAP SDK for on-prem extensions
- **Developer Guide:** SAP API Business Hub at api.sap.com provides OData and REST API specifications; SAP BTP Developer Guide at developers.sap.com
- **Standards:** OData v4 (primary SAP REST standard); REST/JSON for SAP BTP services; RFC/BAPI (legacy ABAP); IDoc XML for EDI integration
- **Authentication:** OAuth 2.0 (SAP BTP); SAML SSO; SAP Identity Authentication Service

---

## Notes

**Emerging and Evolving Standards**

- The EU Digital Product Passport (DPP) framework under ESPR is actively under development; eight harmonised interoperability standards are expected by 2026, and mandatory DPP APIs will be deployed by the European Commission by July 2026. Any PLM platform built today should design the data model with DPP output in mind.
- The Model Context Protocol (MCP) is early-stage but rapidly adopted; building an MCP server into a PLM platform from inception would provide a significant first-mover advantage in AI agent integration before incumbent vendors act.
- GS1 Digital Link QR codes (replacing UPC barcodes by 2027) will create a new integration requirement between PLM item masters and physical product identity.

**Gaps in Standards Coverage**

- There is no open standard for PLM REST API design (unlike OpenAPI-based REST for generic services). Each vendor has an idiosyncratic API surface. This is an opportunity for an open-source PLM to establish a reference API design that could itself become a de-facto standard.
- OSLC is the closest to a universal PLM integration standard but has limited adoption outside enterprise toolchains. A lighter-weight JSON/REST binding would improve SMB adoption.
- No standard covers AI agent access to PLM data (MCP addresses tool invocation but not PLM-specific data schemas). A PLM-specific AI data schema could be a valuable open contribution.
