# Information Architecture — Databricks & Power BI

**Scope**: How information and data assets are structured, named, owned, described, secured and distributed across a Databricks lakehouse (Unity Catalog) and Power BI, from raw files through to reports, apps and AI experiences.

**Purpose**: Use this when designing a Unity Catalog namespace, organizing Power BI workspaces and semantic models, deciding where business logic and security live, or making assets findable and trustworthy. For modelling and performance, see [Power BI](powerbi.md) and [Databricks](databricks.md). For governance operating models, see [Data Governance](../core/governance.md). For records, retention and documents, see [Information Management](../core/information_management.md).

## Table of Contents

- [1. Modern Information Architecture](#1-modern-information-architecture)
- [2. Asset Inventory](#2-asset-inventory)
- [3. End-to-End Layering](#3-end-to-end-layering)
- [4. Unity Catalog Namespace Design](#4-unity-catalog-namespace-design)
- [5. Naming Conventions](#5-naming-conventions)
- [6. Metadata, Tags & Discoverability](#6-metadata-tags--discoverability)
- [7. Access Architecture](#7-access-architecture)
- [8. Semantic Layer: Where Business Logic Lives](#8-semantic-layer-where-business-logic-lives)
- [9. Power BI Content Architecture](#9-power-bi-content-architecture)
- [10. Connecting Databricks to Power BI](#10-connecting-databricks-to-power-bi)
- [11. Unstructured & AI Assets](#11-unstructured--ai-assets)
- [12. Lifecycle, Environments & Change](#12-lifecycle-environments--change)
- [13. Reference Blueprint](#13-reference-blueprint)
- [14. Health Metrics](#14-health-metrics)
- [15. Common Failure Modes](#15-common-failure-modes)

---

## 1. Modern Information Architecture

Traditional information architecture organized documents and sites so people could find them. Modern information architecture applies the same discipline to every **information asset**: tables, files, metrics, semantic models, reports, dashboards, ML models and AI agents, so that each one has a clear place, owner, meaning and access path.

### Principles

- **Assets are products**: Each published asset has an owner, a purpose, a contract and a support path (see [Data Product Framework](../core/governance.md#2-data-product-framework))
- **One governed path**: Data flows through one catalog and one semantic layer per subject, not parallel copies in each tool
- **Define meaning once**: Business definitions and metrics are defined in one place and reused by reports, dashboards and AI
- **Structure follows stable concepts**: Organize by domain and data product, not by team or project, which change more often
- **Findable by default**: Every published asset carries a description, owner, tags and lineage
- **Security travels with the data**: Access rules are defined as close to the data as possible and enforced consistently downstream
- **Environments are separate**: Development, test and production are isolated by structure, not by convention alone

---

## 2. Asset Inventory

| Layer | Databricks | Power BI |
|-------|-----------|----------|
| **Container** | Metastore → catalog → schema | Fabric domain → workspace |
| **Structured data** | Managed / external tables, views, materialized views, streaming tables | Semantic model tables (Import / Direct Lake) |
| **Files & documents** | Volumes (managed / external) | — |
| **Business logic** | Views, SQL functions, metric views | Semantic models (measures, relationships, calculation groups) |
| **Consumption** | AI/BI dashboards, Genie spaces, Databricks Apps, SQL queries | Reports, dashboards, apps, paginated reports |
| **AI / ML** | Registered models, feature tables, vector search indexes, agents | Copilot over semantic models |
| **Sharing** | Delta Sharing, Lakehouse Federation (foreign catalogs) | Shared semantic models, apps, external sharing |
| **Metadata** | Comments, tags, owners, lineage, system tables | Descriptions, endorsement, sensitivity labels, lineage view |

> **Rule of thumb**: Databricks is the system of record for data and its meaning at the table level. Power BI is the distribution layer for curated, business-facing analytics. Avoid rebuilding transformation logic in Power BI.

---

## 3. End-to-End Layering

```
  Sources ──▶ Bronze ──▶ Silver ──▶ Gold ──▶ Semantic ──▶ Consumption
              (raw)     (clean,    (data     (metrics,    (reports, apps,
                         conformed) products) models)      dashboards, AI)
  ─────────────── Databricks / Unity Catalog ───────────┬─── Power BI ───
                                                        │
                            metric views / gold views ──┘
```

| Layer | Audience | Contract | Typical assets |
|-------|----------|----------|----------------|
| **Bronze** | Data engineers | None; mirrors source | Raw tables, landing volumes |
| **Silver** | Engineers, analysts | Schema and quality checks | Cleaned, conformed, deduplicated tables |
| **Gold** | Analysts, BI, data science | Versioned data product contract and SLA | Star schemas, aggregates, feature tables |
| **Semantic** | Report authors, business users, AI | Certified metric definitions | Metric views, shared Power BI semantic models |
| **Consumption** | Business users | Endorsed, labelled, distributed via apps | Reports, apps, AI/BI dashboards, Genie spaces |

**Practices**:

- **Only gold and semantic assets are exposed to Power BI and business users**; bronze and silver stay engineering-facing
- **Gold is modelled for consumption**: Star schemas with conformed dimensions reduce work in every downstream semantic model
- **Each layer has an owner**: Platform team (bronze), domain engineering (silver/gold), BI or analytics engineering (semantic)

---

## 4. Unity Catalog Namespace Design

Unity Catalog uses a three-level namespace, `catalog.schema.object`, under one metastore per region. Privileges are inherited downward, so the hierarchy is also the security and ownership model.

### Catalog Strategy Options

| Pattern | Example | Strengths | Weaknesses |
|---------|---------|-----------|-----------|
| **Catalog per environment** | `prod.sales.orders` | Simple; clear environment isolation | Domain ownership lives only at schema level |
| **Catalog per domain** | `sales.gold.orders` | Clear domain ownership | Environments must be separated another way |
| **Catalog per domain and environment** | `sales_prod.gold.orders` | Clear ownership and isolation; workspace binding per environment | More catalogs to manage |
| **Catalog per layer** | `gold.sales.orders` | Easy layer-based access | Ownership split across catalogs; weak domain boundaries |

**Recommended default**: Catalog per domain and environment (`<domain>_<env>`), schemas by layer or by data product, plus shared catalogs for cross-domain assets (`shared_prod` for conformed dimensions, `sandbox_dev` for exploration).

### Schema Strategy

- **By layer**: `bronze`, `silver`, `gold` within each domain catalog. Simple and common
- **By data product**: `customer_360`, `order_fulfilment`. Better for mature data product operating models
- **Hybrid**: Layer schemas for engineering, product schemas for published gold assets

### Structural Controls

- **Workspace-catalog binding**: Bind production catalogs only to production workspaces
- **Managed tables by default**: Let Unity Catalog manage storage, layout and cleanup; use external tables only when other engines must own the files
- **Managed storage locations per catalog**: Isolate storage per domain and environment for cost attribution and blast-radius control
- **External locations and storage credentials**: Centrally governed; avoid direct storage paths in code
- **Foreign catalogs (Lakehouse Federation)**: Expose external databases in the same namespace for discovery and governance, without copying first

---

## 5. Naming Conventions

| Asset | Convention | Example |
|-------|-----------|---------|
| **Catalog** | `<domain>_<env>` | `finance_prod` |
| **Schema** | Layer or product, lowercase | `gold`, `customer_360` |
| **Fact table** | `fct_<process>` | `fct_invoice_line` |
| **Dimension table** | `dim_<entity>` | `dim_customer` |
| **Aggregate** | `agg_<grain>_<subject>` | `agg_daily_revenue` |
| **View (published contract)** | `vw_<subject>` or unprefixed product name | `vw_active_customers` |
| **Metric view** | `mv_<subject>_metrics` | `mv_revenue_metrics` |
| **Volume** | `<purpose>_files` | `landing_files`, `contracts_files` |
| **Columns** | `snake_case`, units and time zone explicit | `amount_cad`, `created_at_utc` |
| **Power BI workspace** | `<Domain> - <Content> [<Stage>]` | `Finance - Models [Prod]` |
| **Semantic model** | Business subject, no technical prefixes | `Finance Revenue` |
| **Report** | Audience and purpose | `Revenue - Executive Summary` |

**Practices**:

- **Lowercase `snake_case` in Unity Catalog** avoids quoting and case issues across engines
- **Business-friendly names in Power BI**: Rename columns and measures for the audience in the semantic model, not in gold tables
- **No environment or person names in object names** below the catalog level
- **Publish the convention** and check it automatically in CI (e.g., against system tables or bundle definitions)

---

## 6. Metadata, Tags & Discoverability

### Minimum Metadata for Published Assets

| Element | Databricks | Power BI |
|---------|-----------|----------|
| **Description** | Table and column comments | Model, table, column and measure descriptions |
| **Owner** | Object owner (a group, not a person) | Workspace admins and contact list |
| **Classification** | Tags (e.g., `sensitivity`, `pii`, `domain`) | Microsoft Purview sensitivity labels |
| **Trust signal** | Certification and deprecation tags | Endorsement: promoted, certified, master data |
| **Lineage** | Automatic table and column lineage | Lineage view and impact analysis |

### Practices

- **Governed tags**: Define allowed tag keys and values centrally so tags can drive policies and search
- **AI-generated comments as a draft**: Use them to bootstrap documentation, then have stewards review before certification
- **Certify sparingly**: Certification should mean an owner, contract, quality checks and SLA exist
- **Mark deprecations explicitly**: Tag and comment deprecated tables with a replacement and removal date
- **Inventory from system tables**: Query `system.information_schema` and lineage and audit system tables to find untagged, ownerless or unused assets
- **Power BI inventory**: Use the admin scanner APIs and usage metrics to find duplicate, orphaned and unused content
- **Business glossary**: Link glossary terms to gold columns and semantic model measures; use Microsoft Purview or another enterprise catalog if a glossary spans more than Databricks

---

## 7. Access Architecture

### Databricks

- **Grant to groups, never individuals**: Identity groups synced from Microsoft Entra ID
- **Grant at the highest sensible level**: `USE CATALOG` / `USE SCHEMA` plus `SELECT` on schemas for consumer groups; table-level grants only for exceptions
- **Row filters and column masks**: Enforce row-level and column-level security in Unity Catalog
- **Attribute-based access control (ABAC)**: Use tag-driven policies so new tables tagged `pii` are masked automatically
- **Service principals** for pipelines, jobs and Power BI connections; no personal tokens in production

### Power BI and the Security Boundary

Where security is enforced depends on the storage mode:

| Mode | Who queries Databricks | Unity Catalog row filters apply to report viewers? | Implication |
|------|------------------------|-----------------------------------------------------|-------------|
| **DirectQuery with SSO** | Each viewer's identity | Yes | Single security model in Unity Catalog; higher query load and latency |
| **DirectQuery with service principal** | Shared identity | No | Must replicate RLS in the semantic model |
| **Import** | Refresh identity only | No | Data is cached in Power BI; RLS must be defined in the semantic model |
| **Direct Lake (via Fabric mirroring of Unity Catalog)** | Fabric / OneLake identity | No | Security must be configured in Fabric/Power BI |

**Practices**:

- **Decide the security boundary per semantic model** and document it
- **When RLS is replicated in Power BI**, derive role rules from the same entitlement tables used by Unity Catalog rather than hand-maintaining them
- **Use object-level security (OLS)** in semantic models to hide sensitive columns that RLS cannot address
- **Workspace roles**: Viewers consume through apps; Contributors build; only a small group holds Admin
- **Sensitivity labels** applied to semantic models flow to downstream reports and exports

> **Note**: For detailed security controls, see [Data Security](../core/security.md).

---

## 8. Semantic Layer: Where Business Logic Lives

| Location | Best for | Watch for |
|----------|---------|-----------|
| **Gold tables and views** | Conformed entities, cleaned attributes, row-level business rules | Overloading views with report-specific logic |
| **Unity Catalog metric views** | Metrics defined once and reused by SQL, AI/BI dashboards, Genie and other tools | Coverage and support in each consuming tool; verify current Power BI integration |
| **Power BI shared semantic models** | Rich interactive analytics, DAX measures, time intelligence, Excel and Power BI consumers | Logic locked into Power BI; duplicate models across workspaces |
| **Report-level measures** | One-off visual tweaks only | Hidden, unmanaged business logic |

### Guidance

- **Push logic as far upstream as it remains reusable**: Row-level rules in gold; aggregations and metrics in the semantic layer
- **One shared semantic model per subject area**, consumed by many thin reports
- **Thin reports**: Reports connect live to shared models and contain no data of their own
- **Single metric definition**: If a metric exists in both a metric view and a Power BI model, designate one as the source of truth and test parity
- **Prepare models for AI**: Clear names, descriptions, synonyms and hidden technical fields improve Copilot and Genie answers as much as they help people

---

## 9. Power BI Content Architecture

### Workspace Patterns

| Pattern | Structure | Use when |
|---------|-----------|----------|
| **Domain-aligned** | `Finance - Models`, `Finance - Reports` | Default for enterprise BI |
| **Separate models from reports** | Data workspace holds certified semantic models; report workspaces hold thin reports | Many report authors reuse a few models |
| **Stage-separated** | Dev / Test / Prod workspaces linked by deployment pipelines or Git | Any production content |
| **Self-service sandbox** | Personal or team exploration workspaces | Exploration; never the distribution path |

### Distribution & Trust

- **Distribute through apps**: Use app audiences to tailor content per group instead of sharing individual reports
- **Endorsement**: Promoted for team-validated content; certified only through a defined review; master data for authoritative reference data
- **Fabric domains**: Group workspaces by business domain for discovery and delegated governance
- **Sensitivity labels and export controls**: Enforce consistent handling for downloaded and exported data

### Source Control & Deployment

- **Power BI Project format (PBIP) with TMDL**: Store semantic models and reports as text in Git for review and diff
- **Deployment pipelines or Git-based CI/CD**: Promote dev → test → prod with parameterized connections per environment
- **Parameterize catalog names**: Point models at `<domain>_dev`, `<domain>_test` or `<domain>_prod` without editing queries

---

## 10. Connecting Databricks to Power BI

| Approach | How | Best for |
|----------|-----|----------|
| **SQL warehouse connection** | Power BI connector to a Databricks SQL warehouse (serverless preferred) | Standard pattern for Import and DirectQuery |
| **Publish to Power BI from Unity Catalog** | Create a Power BI semantic model from Unity Catalog tables, carrying relationships and comments | Fast start with metadata preserved |
| **Fabric mirroring of Unity Catalog** | Mirror catalog metadata into Fabric and use Direct Lake against Delta data | Organizations standardized on Fabric/OneLake |
| **Delta Sharing** | Share data across organizations or platforms | Cross-tenant or partner scenarios |

### Practices

- **Dedicated SQL warehouses for BI** sized and monitored separately from engineering workloads
- **Refresh after data is ready**: Trigger semantic model refreshes from the Databricks job that publishes gold (e.g., a Power BI task in Databricks Jobs), not on a fixed clock
- **Import for most models**, DirectQuery for very large or near-real-time data or where Unity Catalog must enforce per-user security; composite models when both apply
- **Query only gold**: Connect Power BI to gold views or metric views, not to silver tables
- **Use views as the stable contract**: Underlying tables can change without breaking reports

> **Note**: For storage-mode performance trade-offs, see [Power BI Connection Modes](powerbi.md#2-power-bi-connection-modes).

---

## 11. Unstructured & AI Assets

- **Volumes for files**: Store documents, images, PDFs and exports in Unity Catalog volumes so they inherit catalog permissions, lineage and audit
- **Records obligations still apply**: Files in volumes may be records; apply retention and disposition per [Information Management](../core/information_management.md)
- **Vector search indexes**: Govern as derived assets of their source tables; they inherit sensitivity from the source
- **Models and agents in Unity Catalog**: Register ML models and AI functions alongside the data they use, with owners and lineage
- **Genie spaces and Copilot**: Curate which tables, metric views or semantic models they can access, plus instructions and verified example questions. AI answers are only as good as the descriptions and definitions behind them

---

## 12. Lifecycle, Environments & Change

- **Infrastructure as code**: Define catalogs, schemas, grants, jobs and pipelines with Databricks Asset Bundles or Terraform
- **Schema evolution as contract change**: Additive changes are routine; breaking changes require versioning (e.g., `vw_orders_v2`), notice to consumers, and a deprecation window
- **Impact analysis before change**: Use Unity Catalog lineage and Power BI impact analysis to identify downstream reports and owners
- **Decommissioning**: Remove access, tag as deprecated, monitor usage, archive, then drop. Apply the same steps to unused Power BI content
- **Sandbox expiry**: Sandbox schemas and personal workspaces have time limits and no production consumers

---

## 13. Reference Blueprint

```
Unity Catalog metastore (Canada Central)
├── finance_prod                     ← bound to prod workspace only
│   ├── bronze      raw_gl_entries, landing_files (volume)
│   ├── silver      gl_entries, vendors
│   └── gold        fct_invoice_line, dim_vendor, vw_ap_aging, mv_revenue_metrics
├── finance_dev / finance_test       ← same structure, bound to non-prod workspaces
├── shared_prod
│   └── gold        dim_date, dim_org_unit, dim_currency
└── sandbox_dev
    └── <user or team schemas, auto-expiring>

Power BI / Fabric
└── Domain: Finance
    ├── Finance - Models [Dev|Test|Prod]   ← certified "Finance Revenue" semantic model
    ├── Finance - Reports [Dev|Test|Prod]  ← thin reports connected to the shared model
    └── App: Finance Analytics             ← audiences: Executives, AP team, Controllers
```

---

## 14. Health Metrics

| Metric | Signal |
|--------|--------|
| **% gold assets with owner, description and tags** | Discoverability and accountability |
| **% semantic models endorsed** | Trust signals in use |
| **Duplicate semantic models per subject** | Logic fragmentation |
| **Reports connected to shared models vs own data** | Thin-report adoption |
| **Assets with no queries or views in 90 days** | Decommissioning candidates |
| **Direct grants to users (not groups)** | Access hygiene |
| **Power BI queries hitting silver or bronze** | Layering violations |

---

## 15. Common Failure Modes

- **Workspace-per-project sprawl**: Assets scattered across short-lived workspaces with no owner after the project ends
- **Logic in reports**: The same metric defined differently in dozens of report-level measures
- **Duplicate semantic models**: Each team imports the same gold tables into its own model
- **Security assumed to flow through**: Unity Catalog row filters relied on while Power BI uses Import mode, exposing all rows to viewers
- **Catalog mirrors the org chart**: Reorganizations force renames and break every downstream report
- **Untagged sensitive data**: Policies and labels cannot apply to data nobody classified
- **Direct access to silver**: Reports break whenever engineering refactors intermediate tables
- **Certification without criteria**: The certified badge loses meaning and users stop trusting it

---

> **Verify**: Unity Catalog, Fabric and Power BI features (metric views, ABAC, governed tags, mirroring, Publish to Power BI) evolve quickly and some may be in preview. Confirm availability against current Databricks and Microsoft documentation.

> **Related**: [Databricks](databricks.md) · [Power BI](powerbi.md) · [Fabric](fabric.md) · [Data Governance](../core/governance.md) · [Information Management](../core/information_management.md) · [Databricks Information Management](databricks_information_management.md) · [Analytics Engineering](../core/analytics_eng.md) · [Data Security](../core/security.md)
