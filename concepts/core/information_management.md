# Information Management — Best Practices

**Scope**: Managing information assets (records, documents, content, and the data inside them) across their full lifecycle: capture, classification, use, retention, access, preservation and disposition.

**Purpose**: Use this when designing an information management (IM) program, building records and retention practices, preparing for access-to-information requests, or setting up content platforms such as Microsoft 365. For structured-data governance (catalog, lineage, data products), see [Data Governance](governance.md). For security and privacy controls, see [Data Security](security.md). For the overview, see [Data Management](../../README.md).

## Table of Contents

- [1. Information Management vs Data Management](#1-information-management-vs-data-management)
- [2. Information Lifecycle](#2-information-lifecycle)
- [3. Governance & Operating Model](#3-governance--operating-model)
- [4. Records Management](#4-records-management)
- [5. Retention & Disposition](#5-retention--disposition)
- [6. Classification & Handling](#6-classification--handling)
- [7. Content Management & Information Architecture](#7-content-management--information-architecture)
- [8. Metadata, Taxonomy & Findability](#8-metadata-taxonomy--findability)
- [9. Access to Information & Privacy](#9-access-to-information--privacy)
- [10. Digital Preservation](#10-digital-preservation)
- [11. Information Management in Microsoft 365](#11-information-management-in-microsoft-365)
- [12. Metrics & Maturity](#12-metrics--maturity)
- [13. Common Failure Modes](#13-common-failure-modes)

---

## 1. Information Management vs Data Management

| Dimension | Data management | Information management |
|-----------|-----------------|------------------------|
| **Primary object** | Structured data (tables, events, files feeding analytics) | Records, documents, email, content, and the data within them |
| **Core question** | Is the data accurate, available and fit for use? | Is the information authentic, retained correctly and accessible when legally required? |
| **Key controls** | Quality rules, contracts, lineage, access policies | Classification, retention schedules, legal holds, disposition, recordkeeping metadata |
| **Typical drivers** | Analytics, operations, AI | Accountability, legislation (FOI, archives, privacy), litigation, audit |
| **Reference frameworks** | DAMA-DMBOK, DCAM | ISO 15489, ISO 30301, ARMA GARP, DMBOK (Document & Content Management) |

**Mental model**: Data management makes information *useful*; information management makes it *defensible*. Most organizations need both, under one governance model with shared classification and ownership.

---

## 2. Information Lifecycle

```
  Create/   ──▶  Classify  ──▶  Store &   ──▶  Use &   ──▶  Retain  ──▶  Dispose
  Capture        & Describe     Protect        Share                    or Archive
```

| Stage | Key practices |
|-------|---------------|
| **Create / capture** | Capture records at the point of business activity; declare official records in an approved repository |
| **Classify & describe** | Apply business classification, security classification and minimum metadata |
| **Store & protect** | Use approved repositories; apply access controls, encryption, backup |
| **Use & share** | Share links rather than copies; track versions; respect handling rules |
| **Retain** | Apply retention rules based on the retention schedule; suspend disposition under legal hold |
| **Dispose or archive** | Destroy securely with documented authority, or transfer to archives |

---

## 3. Governance & Operating Model

### Roles

- **Executive sponsor / CIO / CDO**: Accountable for the IM program and policy
- **Records / IM lead**: Owns the retention schedule, classification scheme, and recordkeeping standards
- **Information owners**: Business leaders accountable for information in their domain
- **Information custodians**: IT and platform teams operating the repositories
- **All staff**: Responsible for capturing and managing records they create

### Program Components

- **IM policy and directives**: What must be kept, where, by whom, and for how long
- **Business classification scheme (file plan)**: Function-based structure for records
- **Retention schedule**: Legally approved retention periods and disposition actions
- **Repository standards**: Approved systems of record versus collaboration spaces
- **Training and awareness**: Practical, role-based guidance rather than policy recitation
- **Compliance monitoring**: Periodic audits of capture, retention and disposition

> **Alignment**: Run information governance and data governance under one council with shared ownership, classification and sensitivity definitions. Separate programs produce conflicting rules for the same information.

---

## 4. Records Management

### What Makes a Record

A record is information created or received as evidence of a business activity. ISO 15489-1 identifies four characteristics of an authoritative record:

- **Authenticity**: It is what it claims to be, created by the stated author at the stated time
- **Reliability**: Its content can be trusted as an accurate account of the activity
- **Integrity**: It is complete and unaltered, or changes are authorized and tracked
- **Usability**: It can be located, retrieved, presented and interpreted

### Record Types

- **Official (business) records**: Evidence of decisions, transactions, obligations; must be retained per schedule
- **Transitory records**: Short-term value (drafts, convenience copies, routine notices); may be disposed of when no longer needed, unless subject to a request or hold
- **Vital records**: Records essential to continue operations or restore them after a disruption (see [Emergency Management & Business Continuity](emergency_and_continuity.md))

### Practices

- **Declare records in a system of record**, not in personal drives or chat threads
- **Capture decisions where they are made**: Meeting minutes, approvals, and decisions in chat or email need a capture path
- **Version control**: Keep final versions as records; retain drafts only where they show decision-making
- **Chain of custody**: Track transfers, migrations and format conversions

---

## 5. Retention & Disposition

### Retention Schedule

- **Basis**: Legal, regulatory, operational, fiscal and historical requirements
- **Structure**: Retention class → trigger event (e.g., contract end, file closure) → period → disposition action
- **Approval**: Retention schedules usually require formal approval; public bodies often need approval from an archival authority
- **Simplicity**: Fewer, broader retention classes ("big buckets") are easier to apply consistently than hundreds of granular rules

### Disposition

- **Actions**: Secure destruction, transfer to archives, or review
- **Authority**: Document who approved disposition and under which schedule item
- **Evidence**: Keep disposition certificates or logs as records themselves
- **Defensible disposition**: Consistent, documented, schedule-driven destruction reduces risk; ad hoc deletion increases it

### Legal Holds

- **Trigger**: Reasonably anticipated litigation, investigation, audit or an active access request
- **Effect**: Suspend disposition for all relevant information, regardless of schedule
- **Release**: Formally release the hold when the matter ends, then resume normal retention

---

## 6. Classification & Handling

### Classification Dimensions

| Dimension | Purpose | Example |
|-----------|---------|---------|
| **Business classification** | Where the record belongs and which retention applies | Function → activity → transaction (file plan) |
| **Security classification** | How sensitive the content is and how to protect it | Public / Internal / Confidential / Restricted; Government of Canada uses Protected A/B/C and Classified levels |
| **Privacy** | Whether it contains personal or health information | Personal information, personal health information |

### Handling Rules

- **Map each level to concrete controls**: Storage location, encryption, sharing limits, transmission, printing, disposal method
- **Default to a sensible level**: Default "internal" labels reduce unclassified sprawl
- **Classify at the container where possible**: Site, library or folder defaults scale better than per-document decisions
- **Reclassify on change**: Aggregation of low-sensitivity items can create higher-sensitivity collections

---

## 7. Content Management & Information Architecture

### Collaboration vs Record Spaces

- **Collaboration spaces**: Teams, shared workspaces, drafts; short retention by default
- **Record repositories**: Controlled libraries with retention, restricted deletion and audit trails
- **Promotion path**: Clear, low-friction way to move finals from collaboration to record spaces (or declare in place)

### Information Architecture Principles

- **Organize by function, not org chart**: Functions are stable; departments are reorganized
- **Shallow structures**: Deep folder trees hide content and break links
- **Content types and templates**: Standardize common documents (contracts, policies, minutes) with built-in metadata
- **Naming conventions**: Consistent, sortable names (e.g., `YYYY-MM-DD_topic_version`)
- **Single source of truth**: Link, don't attach; avoid duplicate copies across email and drives

> **Note**: For information architecture of data assets (Unity Catalog, Power BI), see [Information Architecture](../platform/information_architecture.md). For applying retention, deletion and holds on Databricks, see [Databricks Information Management](../platform/databricks_information_management.md).

---

## 8. Metadata, Taxonomy & Findability

- **Minimum recordkeeping metadata**: Title, creator, date, business classification, security classification, retention class, owner (ISO 23081 provides a reference model)
- **Taxonomy**: Controlled, hierarchical vocabulary for subjects, functions and document types
- **Controlled vocabularies vs free tagging**: Controlled terms for retention and security; free tags only for discovery aids
- **Auto-classification**: Use trainable classifiers and pattern matching to apply labels at scale; validate accuracy before enforcing destructive actions
- **Enterprise search**: Findability depends on metadata quality, permission hygiene and removal of redundant, obsolete and trivial (ROT) content

---

## 9. Access to Information & Privacy

- **Access-to-information readiness**: Freedom-of-information laws (e.g., FIPPA, MFIPPA, federal Access to Information Act) require locating responsive records within statutory timelines
- **Search and eDiscovery**: Know which repositories hold records, and be able to search them, including email and chat
- **Personal information inventories**: Maintain a register of personal information holdings and their purposes
- **Privacy Impact Assessments (PIAs)**: Assess new systems and changes that collect or use personal information
- **Data minimization**: Retaining information past its retention period increases breach impact and FOI scope without adding value

> **Note**: For privacy legislation and commissioners, see [Standards](../../resources/standards.md). For privacy controls (masking, RLS, encryption), see [Data Security](security.md).

---

## 10. Digital Preservation

- **Risk**: Format obsolescence, media decay, loss of context, and dependency on discontinued software
- **Preservation formats**: Prefer open, well-documented formats (e.g., PDF/A, CSV, XML, TIFF) for long-term records
- **Fixity**: Record checksums and verify them periodically to detect corruption
- **Migration**: Plan format and platform migrations with validation of completeness and integrity
- **Reference model**: ISO 14721 (OAIS) defines ingest, archival storage, data management, access and preservation planning functions
- **Archival transfer**: Coordinate with the archival authority for records with permanent value

---

## 11. Information Management in Microsoft 365

| Capability | Use |
|------------|-----|
| **Retention policies** | Broad retain/delete rules applied to locations (Exchange, SharePoint, OneDrive, Teams) |
| **Retention labels** | Item-level retention tied to retention schedule classes; can be auto-applied |
| **Record / regulatory record labels** | Declare items as records and restrict edits and deletion |
| **Disposition review** | Human review before items are permanently deleted |
| **Sensitivity labels** | Apply security classification, encryption and sharing restrictions |
| **Data loss prevention (DLP)** | Detect and block sharing of sensitive information |
| **eDiscovery and holds** | Search, hold and export content for requests and litigation |

**Practices**:

- **Map retention schedule classes to labels** before rolling out labels to users
- **Start with policies, add labels**: Broad policies provide a baseline; labels handle exceptions and records
- **Pilot auto-labelling** in simulation mode before enforcement
- **Govern Teams and site creation**: Naming, ownership, expiry and default labels prevent sprawl

> **Verify**: Microsoft Purview features and licensing change frequently. Confirm against current Microsoft documentation.

---

## 12. Metrics & Maturity

| Metric | Signal |
|--------|--------|
| **% of repositories with retention applied** | Coverage of the retention program |
| **% of content labelled (security and retention)** | Classification adoption |
| **Disposition backlog** | Content past retention awaiting action |
| **FOI request turnaround and extension rate** | Findability and readiness |
| **ROT volume reduction** | Storage, risk and search quality improvement |
| **Records in unapproved locations** | Policy compliance gaps |

**Maturity progression**: Ad hoc → policies defined → consistently applied → measured and audited → automated and integrated into business processes. ARMA's Information Governance Maturity Model is a common benchmark based on GARP.

---

## 13. Common Failure Modes

- **Policy without platform**: Retention rules exist on paper but are not configured in the systems that hold the information
- **Keep everything**: Indefinite retention increases legal, privacy and breach exposure, and degrades search
- **Over-granular schedules**: Hundreds of retention classes that staff cannot apply consistently
- **Records in chat and personal drives**: Decisions made in channels that are never captured
- **Auto-delete without review**: Destructive automation applied before classification accuracy is validated
- **IM and data governance in silos**: Conflicting classification and ownership for the same information
- **Migration without integrity checks**: Lost metadata, broken links and unverifiable records after platform moves

---

> **Related**: [Data Governance](governance.md) · [Data Security](security.md) · [Data Operations](operations.md) · [Emergency Management & Business Continuity](emergency_and_continuity.md) · [Standards](../../resources/standards.md)
