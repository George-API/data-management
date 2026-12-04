# Databricks Information Management — Best Practices

**Scope**: Applying information management (IM) obligations on Databricks: classification, retention and disposition, deletion and correction requests, legal holds, audit evidence, unstructured records in volumes, sharing and preservation, using Unity Catalog and Delta Lake.

**Purpose**: Use this when Databricks holds information subject to privacy, records or audit requirements and you need to prove it is classified, kept for the right time, deleted when required, and accessed appropriately. For IM principles (records, retention schedules, legal holds), see [Information Management](../core/information_management.md). For namespace design, naming and Power BI distribution, see [Information Architecture](information_architecture.md). For platform patterns, see [Databricks](databricks.md).

## Table of Contents

- [1. IM on a Lakehouse: What Changes](#1-im-on-a-lakehouse-what-changes)
- [2. Control Map](#2-control-map)
- [3. Classification & Tagging](#3-classification--tagging)
- [4. Delta Retention Mechanics](#4-delta-retention-mechanics)
- [5. Retention Schedules & Disposition](#5-retention-schedules--disposition)
- [6. Deletion & Correction Requests](#6-deletion--correction-requests)
- [7. Legal Holds & Preservation Snapshots](#7-legal-holds--preservation-snapshots)
- [8. Unstructured Records in Volumes](#8-unstructured-records-in-volumes)
- [9. Access, Audit & Evidence](#9-access-audit--evidence)
- [10. Sharing & Disclosure](#10-sharing--disclosure)
- [11. Quick Reference](#11-quick-reference)
- [12. Trade-offs](#12-trade-offs)
- [13. Health Metrics](#13-health-metrics)
- [14. Common Failure Modes](#14-common-failure-modes)

---

## 1. IM on a Lakehouse: What Changes

A lakehouse keeps many copies and versions of the same information by design. IM obligations apply to all of them, not just the current table.

| Lakehouse behaviour | IM consequence |
|---------------------|----------------|
| **Medallion layers copy data** (bronze → silver → gold) | Retention and deletion must cover every layer, not only gold |
| **Delta keeps old versions** for time travel | "Deleted" data stays recoverable until history and files expire |
| **Clones, extracts and Power BI Import models** duplicate data | Each copy inherits the obligation; lineage is the inventory |
| **Volumes hold files** (PDFs, images, exports) | Documents in a lakehouse can be official records |
| **Notebooks, queries and dashboards** contain logic and results | They are information assets too; some are records of decisions |

**Mental model**: In a lakehouse, information is a *family* of copies linked by lineage. Classify the family once, then apply retention, deletion and access to every member.

> **Not a records system**: Databricks has no native retention schedule, records declaration or disposition approval workflow. You build those controls from tags, jobs, table properties and audit logs, or keep the official record in a recordkeeping system and treat Databricks as a copy.

---

## 2. Control Map

| IM requirement | Databricks control | Evidence |
|----------------|--------------------|----------|
| **Know what you hold** | Unity Catalog inventory, `information_schema`, lineage | Asset register query |
| **Classify** | Governed tags on catalogs, schemas, tables, columns; data classification where available | Tag coverage report |
| **Restrict access** | Group grants, row filters, column masks, attribute-based policies | `SHOW GRANTS`, policy definitions |
| **Retain for the right period** | Retention-class tags + scheduled disposition jobs; Delta retention properties | Disposition log |
| **Delete when required** | `DELETE` + `REORG ... APPLY (PURGE)` + `VACUUM`, across every layer and copy | Request log with versions |
| **Preserve under hold** | Hold tag + deep clone snapshot; suspend disposition jobs | Hold register |
| **Audit access** | System tables (audit, lineage) exported to long-term storage | Access reports |
| **Share and disclose safely** | Delta Sharing, aggregated or masked views | Share and recipient audit |

---

## 3. Classification & Tagging

Tags are the backbone: they drive search, policies, retention jobs and reporting. Define them centrally before teams start tagging.

### Recommended Tag Keys

| Tag key | Example values | Drives |
|---------|---------------|--------|
| **`sensitivity`** | `public`, `internal`, `confidential`, `restricted` | Masks, sharing limits, export controls |
| **`pi`** | `none`, `personal`, `health` | Privacy policies, deletion scope, PIA inventory |
| **`retention_class`** | Schedule item code, e.g. `FIN-07` | Disposition job selection |
| **`record_status`** | `official`, `transitory`, `copy` | Whether disposition needs approval |
| **`legal_hold`** | Matter ID | Excludes the asset from disposition |
| **`owner_group`** | Accountable group | Escalation and review |

### Practices

- **Governed tags**: Restrict tag keys and allowed values so policies and reports can trust them
- **Tag columns, not just tables**: Personal information lives in columns; masks and deletion scope need column tags
- **Inherit where sensible**: Tag at catalog or schema for defaults; override at table or column level
- **Automated discovery as a draft**: Use data classification or pattern scans to propose tags; a steward confirms them
- **Propagate through lineage**: Check that derived tables carry the tags of their sensitive sources
- **Tags outside Databricks**: Map tag values to Microsoft Purview sensitivity labels so Power BI and Microsoft 365 apply the same handling

---

## 4. Delta Retention Mechanics

Delta Lake keeps a transaction log and old data files so earlier versions can be queried. These settings decide how long "deleted" or changed data really survives.

| Setting / command | Default | What it controls |
|-------------------|---------|------------------|
| **`delta.logRetentionDuration`** | 30 days | How long version history (time travel metadata) is kept |
| **`delta.deletedFileRetentionDuration`** | 7 days | Minimum age before `VACUUM` may remove unreferenced data files |
| **`VACUUM`** | 7-day threshold | Physically removes old data files; ends time travel beyond the threshold |
| **Predictive optimization** | On for many Unity Catalog managed tables | Runs `OPTIMIZE` and `VACUUM` automatically, so file removal happens without anyone running it |
| **Deletion vectors** | Enabled on many new tables | `DELETE` marks rows as removed instead of rewriting files; data stays in files until purged |
| **`UNDROP TABLE`** | Managed tables, limited window | Recovers a dropped managed table; dropped data is not gone immediately |

**Implications**:

- **Erasure is not immediate**: After `DELETE`, the rows remain in old files and history until purged and vacuumed
- **Time travel is not an archive**: History expires on schedule; never rely on it for retention obligations
- **Longer history costs storage**: Extending retention keeps every changed file for longer

> **Verify**: Defaults, predictive optimization behaviour and deletion vector defaults vary by runtime and table type. Confirm with `SHOW TBLPROPERTIES` and current Databricks documentation.

---

## 5. Retention Schedules & Disposition

Retention is implemented as data, metadata and a scheduled job: tag each asset with its retention class, store the rules in a table, and let a job apply them.

### Disposition Patterns

| Pattern | How | Best for |
|---------|-----|----------|
| **Row-level age-out** | Scheduled `DELETE WHERE event_date < cutoff`, then purge and vacuum | Transactional facts with per-row retention |
| **Partition or table drop** | Drop whole periods or tables when the class expires | Period-based extracts and snapshots |
| **Aggregate then delete detail** | Keep de-identified aggregates; dispose of row-level personal information | Statistics that must outlive the detail |
| **Archive then delete** | Export to an archival system or tier with fixity checks, then dispose | Records with archival value |

### Practices

- **Rules as a table**: `retention_class → trigger field → period → action → approval required`
- **Driven by tags**: The job reads `retention_class` and `legal_hold` tags to select assets; untagged assets are reported, not silently skipped
- **Approval for official records**: Generate a disposition list for review before deleting assets tagged `record_status = official`
- **Disposition log as a record**: Capture asset, rows affected, rule, approver, table version and timestamp in a separate, long-retained table. Delta history expires; the log must not
- **All layers**: Apply the same rule to bronze, silver, gold and known downstream copies (identified through lineage)

---

## 6. Deletion & Correction Requests

Privacy or records obligations may require deleting or correcting specific individuals' information. On Delta this is a multi-step process.

### Procedure

| Step | Action | Watch for |
|------|--------|-----------|
| **1. Scope** | Find every table and column holding the subject's data (tags + lineage) | Copies outside Databricks (Power BI Import, extracts) |
| **2. Hold check** | Confirm no legal hold or active access request covers the data | Deleting under hold destroys evidence |
| **3. Delete or correct** | `DELETE` / `UPDATE` / `MERGE` in every affected table, upstream first | Bronze reloads re-introduce deleted rows |
| **4. Purge** | `REORG TABLE ... APPLY (PURGE)` where deletion vectors are enabled | Rows otherwise remain in files |
| **5. Vacuum** | `VACUUM` after the retention threshold passes | Old versions still readable until then |
| **6. Refresh copies** | Refresh downstream tables, semantic models and extracts | Cached copies keep the old data |
| **7. Record** | Log request ID, tables, versions before and after, completion time | Do not log the personal information itself |

- **Prevent reintroduction**: Maintain a suppression list that ingestion checks, so reprocessing raw data doesn't restore deleted records
- **Correction vs deletion**: Many public-sector privacy laws give a right to correct, not to erase; apply the request type the law actually provides

---

## 7. Legal Holds & Preservation Snapshots

A legal hold suspends disposition for information relevant to litigation, investigation, audit or an access request.

| Approach | How | Trade-off |
|----------|-----|-----------|
| **Suspend disposition** | Set `legal_hold` tag; disposition job skips tagged assets | Table still changes through normal loads |
| **Point-in-time snapshot** | `CREATE TABLE ... DEEP CLONE source VERSION AS OF n` into a restricted hold schema | Independent copy; storage cost; must itself be governed |
| **Extend history** | Raise `delta.logRetentionDuration` and `delta.deletedFileRetentionDuration` | Keeps everything for everyone; expensive and imprecise |

- **Deep clone, not shallow clone**: A deep clone is an independent copy; a shallow clone still depends on the source table's files
- **Restricted hold schema**: Only legal and IM leads can read it; audit its access
- **Release formally**: Remove the tag, drop or archive the snapshot per instructions, and log the release

---

## 8. Unstructured Records in Volumes

Unity Catalog volumes store files (documents, images, exports) with catalog permissions and audit.

- **Classify volumes**: Tag volumes with sensitivity, retention class and record status like tables
- **No table-style history for files**: Volumes don't give files Delta time travel; back up or version important records explicitly
- **Metadata table alongside files**: Keep a Delta table of file path, document type, owner, created date, retention class and checksum
- **Fixity**: Store checksums and re-verify periodically for records with long retention
- **Derived assets**: Text extracted from documents, embeddings and vector search indexes inherit the source's classification and deletion obligations
- **System of record**: If an approved records system exists, store the official record there and treat the volume copy as transitory

---

## 9. Access, Audit & Evidence

Auditors and privacy officers ask who accessed what, when, and under which authority. System tables answer that, within their retention.

| Question | Source |
|----------|--------|
| **Who can access this table?** | `SHOW GRANTS ON TABLE`; policy definitions; group membership in the identity provider |
| **Who read or changed it?** | `system.access.audit` (Unity Catalog events) |
| **What feeds it and what reads from it?** | `system.access.table_lineage`, `system.access.column_lineage`, Catalog Explorer lineage |
| **What changed in the data?** | `DESCRIBE HISTORY` (within log retention) |

### Practices

- **Export audit and lineage**: System tables keep a limited history; copy relevant events into your own long-retained tables for multi-year evidence
- **Restrict system table access**: Audit data is itself sensitive; grant to security and IM roles only
- **Access reviews**: Quarterly review of grants on tables tagged `pi` or `restricted`; remove direct user grants
- **Break-glass access**: Time-bound, approved and logged elevation for incident or legal needs

---

## 10. Sharing & Disclosure

| Mechanism | Use | IM controls |
|-----------|-----|-------------|
| **Delta Sharing** | Share tables with other organizations or platforms without copying | Share aggregated or masked views; review recipients; audit share access |
| **Clean rooms** | Joint analysis without exposing raw data to the other party | Approved notebooks and outputs only |
| **Exports and downloads** | Ad hoc extracts to files or Excel | Restrict for `restricted` data; exported files leave the catalog's controls |
| **Open data publication** | Public datasets | Small-cell suppression, de-identification review, approval |

- **Prefer sharing over copying**: A share can be revoked and audited; a file sent by email cannot
- **Disclosure log**: Record what was shared, with whom, under what authority, and when

---

## 11. Quick Reference

```sql
-- Classify: table and column tags
ALTER TABLE finance_prod.gold.fct_payment SET TAGS ('sensitivity' = 'confidential', 'retention_class' = 'FIN-07');
ALTER TABLE finance_prod.gold.fct_payment ALTER COLUMN payee_name SET TAGS ('pi' = 'personal');  -- one column per statement

-- Inventory: personal information columns in a catalog
SELECT schema_name, table_name, column_name, tag_value
FROM finance_prod.information_schema.column_tags
WHERE tag_name = 'pi' AND tag_value <> 'none'
ORDER BY schema_name, table_name, column_name;

-- Retention: inspect and set history and file retention
SHOW TBLPROPERTIES finance_prod.gold.fct_payment;
ALTER TABLE finance_prod.gold.fct_payment SET TBLPROPERTIES (
    'delta.logRetentionDuration' = 'interval 90 days',
    'delta.deletedFileRetentionDuration' = 'interval 30 days'
);

-- Deletion request: delete, purge soft-deleted rows, then vacuum after the threshold
DELETE FROM finance_prod.silver.payment WHERE payee_id = :payee_id;
REORG TABLE finance_prod.silver.payment APPLY (PURGE);
VACUUM finance_prod.silver.payment;

-- Legal hold: preserve a point-in-time copy in a restricted schema
CREATE TABLE legal_prod.holds.fct_payment_matter_2291
DEEP CLONE finance_prod.gold.fct_payment VERSION AS OF 418;
ALTER TABLE finance_prod.gold.fct_payment SET TAGS ('legal_hold' = 'MATTER-2291');
```

> **Verify**: Tag syntax, `information_schema` tag views, `REORG ... APPLY (PURGE)` and system table schemas are current as of writing; confirm against Databricks documentation before automating.

---

## 12. Trade-offs

| Tension | Default | Switch when |
|---------|---------|-------------|
| Long time travel vs data minimization | Short history (defaults) | Audit or reprocessing needs a longer window → extend on specific tables only |
| Delete detail vs keep for analytics | Aggregate, then delete personal detail at end of retention | Law or approved schedule requires the detail longer |
| Snapshot vs suspend disposition for holds | Suspend disposition (tag) | Data changes through loads and the matter needs a fixed point → deep clone |
| Official record in Databricks vs records system | Records system holds the official record | No records system covers this data → implement full controls in Databricks |
| Automated tagging vs steward review | Automated proposal, steward confirmation | Low-risk, high-volume internal data → auto-apply with sampling checks |

---

## 13. Health Metrics

| Metric | Signal |
|--------|--------|
| **% tables and volumes with `sensitivity` and `retention_class` tags** | Classification coverage |
| **% `pi` columns with a mask or restricted access** | Privacy control coverage |
| **Assets past retention with no disposition action** | Over-retention risk |
| **Deletion requests closed within target, all layers** | Request handling |
| **Direct user grants on sensitive tables** | Access hygiene |
| **Audit events exported vs retained in system tables** | Evidence continuity |

---

## 14. Common Failure Modes

- **Deleting only in gold**: Personal information remains in bronze and silver and returns on the next rebuild
- **Assuming `DELETE` erases**: Rows persist in old files and history until purged and vacuumed
- **Time travel as backup or archive**: History expires; predictive optimization vacuums on its own schedule
- **Shallow clones for legal holds**: The preserved copy still depends on the source table's files and lifecycle
- **Untagged derived tables**: Sensitive columns lose their classification after a join or extract
- **Audit evidence lost to retention**: System table history ages out before the auditor asks
- **Forgotten copies**: Power BI Import models, notebooks' cached results and exported files keep data after the source is cleaned

---

> **Related**: [Information Management](../core/information_management.md) · [Information Architecture](information_architecture.md) · [Databricks](databricks.md) · [Data Security](../core/security.md) · [Data Governance](../core/governance.md) · [Emergency Management & Business Continuity](../core/emergency_and_continuity.md)
