# Data Management

Data management concepts for enterprise environments, aligned to DAMA-DMBOK and related standards: governance, engineering, operations, security, analytics, information management, business continuity, and cloud data platforms (Azure, Microsoft Fabric, Databricks, Power BI).

> **Note:** Content is AI-assisted and complements, but does not replace, official documentation, formal training and your organization's standards. Verify against authoritative sources.

---

## Structure

| Folder | Contents |
|--------|----------|
| [concepts/core/](concepts/core/) | Platform-agnostic data, information and continuity management |
| [concepts/platform/](concepts/platform/) | Cloud architecture and vendor platforms |
| [strategy/](strategy/) | [Critical thinking](strategy/critical_thinking.md) and [systems thinking](strategy/systems_thinking.md) for data management |
| [resources/](resources/) | [Standards](resources/standards.md) and [tools](resources/tools.md) |
| [terminology.md](terminology.md) | Glossary |

---

## Core: Data Management Discipline

| Doc | Focus |
|-----|-------|
| [governance](concepts/core/governance.md) | Operating model, catalog, lineage, data products |
| [operations](concepts/core/operations.md) | Quality, integrity, lifecycle, SRE, observability |
| [dataops](concepts/core/dataops.md) | DataOps methodology, culture, automation |
| [engineering](concepts/core/engineering.md) | Pipelines, ETL/ELT, orchestration |
| [database](concepts/core/database.md) | RDBMS design, indexing, backup, HA |
| [data_stores](concepts/core/data_stores.md) | OLTP/OLAP, NoSQL, object storage |
| [security](concepts/core/security.md) | Data security and privacy |
| [analytics](concepts/core/analytics.md) | Analytical methods, statistics, experimentation |
| [analytics_eng](concepts/core/analytics_eng.md) | Transformation layer, semantic layer, BI modelling |

## Core: Information & Resilience

| Doc | Focus |
|-----|-------|
| [information_management](concepts/core/information_management.md) | Records, retention and disposition, classification, content architecture, access to information, preservation, Microsoft 365 |
| [emergency_and_continuity](concepts/core/emergency_and_continuity.md) | Emergency management, BIA, RTO/RPO, continuity strategies, IT DR and data resilience, incident command, exercises |

## Platform: Cloud & Vendor

| Doc | Focus |
|-----|-------|
| [architecture](concepts/platform/architecture.md) | Cloud application architecture (identity, networking, API, SRE) |
| [infrastructure](concepts/platform/infrastructure.md) | Containers, CI/CD, serverless, compliance |
| [optimization](concepts/platform/optimization.md) | Performance, cost, developer experience |
| [azure](concepts/platform/azure.md) | Azure data platform and services |
| [fabric](concepts/platform/fabric.md) | Microsoft Fabric |
| [databricks](concepts/platform/databricks.md) | Databricks |
| [streaming](concepts/platform/streaming.md) | Real-time streaming (Azure, Fabric, Databricks) |
| [powerbi](concepts/platform/powerbi.md) | Power BI modelling and optimization |
| [information_architecture](concepts/platform/information_architecture.md) | Structuring, naming, securing and distributing data assets across Unity Catalog and Power BI |
| [databricks_information_management](concepts/platform/databricks_information_management.md) | Classification, retention and disposition, deletion requests, legal holds, audit evidence and records in volumes on Databricks |

---

## Companion Repositories

- [Software Engineering](https://github.com/George-API/software-engineering): architecture, design, DevOps, security, language references
- [Enterprise Strategy](https://github.com/George-API/enterprise-strategy): learning approach, complexity, critical and systems thinking, quantitative reasoning, project management, research

See [CONTRIBUTING.md](CONTRIBUTING.md) for content standards.
