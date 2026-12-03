# Emergency Management & Business Continuity — Best Practices

**Scope**: Preparing for, responding to and recovering from disruptions: emergency management, business continuity management (BCM), IT disaster recovery (DR), and the data and information that each depends on.

**Purpose**: Use this when establishing a continuity program, running a business impact analysis, setting recovery objectives, designing DR for data platforms, or planning exercises. For backup and HA at the database level, see [Database](database.md). For platform DR specifics, see [Azure](../platform/azure.md), [Databricks](../platform/databricks.md) and [Streaming](../platform/streaming.md). For vital records, see [Information Management](information_management.md).

## Table of Contents

- [1. Concepts & Relationships](#1-concepts--relationships)
- [2. Emergency Management Components](#2-emergency-management-components)
- [3. Program Governance](#3-program-governance)
- [4. Hazard Identification & Risk Assessment](#4-hazard-identification--risk-assessment)
- [5. Business Impact Analysis](#5-business-impact-analysis)
- [6. Continuity Strategies](#6-continuity-strategies)
- [7. IT Disaster Recovery & Data Resilience](#7-it-disaster-recovery--data-resilience)
- [8. Incident Command & Escalation](#8-incident-command--escalation)
- [9. Crisis Communications](#9-crisis-communications)
- [10. Plans & Documentation](#10-plans--documentation)
- [11. Exercises & Testing](#11-exercises--testing)
- [12. Maintenance & Continuous Improvement](#12-maintenance--continuous-improvement)
- [13. Common Failure Modes](#13-common-failure-modes)

---

## 1. Concepts & Relationships

| Discipline | Question it answers | Typical owner |
|------------|---------------------|---------------|
| **Emergency management** | How do we protect life, property and the environment during an emergency? | Emergency management / facilities / public safety |
| **Crisis management** | How does leadership make strategic decisions and protect reputation under pressure? | Executive crisis team |
| **Business continuity** | How do critical services keep running at an acceptable level during disruption? | Business units, coordinated by a BC program |
| **IT disaster recovery** | How do we restore technology and data within agreed objectives? | IT / platform teams |
| **Incident response (security)** | How do we contain, eradicate and recover from a cyber incident? | Security operations |
| **Organizational resilience** | How does the organization absorb and adapt to change and disruption over time? | Executive leadership |

**Mental model**: Emergency management protects people first. Business continuity protects services. Disaster recovery restores the technology those services depend on. A disruption usually triggers all three, so plans must hand off cleanly between them.

---

## 2. Emergency Management Components

Ontario's emergency management framework uses five components; many frameworks group the first two together.

| Component | Focus | Examples |
|-----------|-------|----------|
| **Prevention** | Stop an emergency from occurring | Access controls, maintenance, cyber hygiene |
| **Mitigation** | Reduce the impact if it does occur | Redundant power, geo-redundant data, fire suppression |
| **Preparedness** | Be ready to respond | Plans, training, exercises, call trees, supplies |
| **Response** | Act during the event | Activate plans, incident command, protect life, communicate |
| **Recovery** | Return to normal or an improved state | Restore services, assess damage, lessons learned |

---

## 3. Program Governance

ISO 22301 structures a business continuity management system (BCMS) as a Plan-Do-Check-Act cycle.

| Stage | Activities |
|-------|-----------|
| **Plan** | Context, scope, policy, objectives, roles, executive commitment |
| **Do** | BIA, risk assessment, strategies, plans, exercises |
| **Check** | Monitoring, internal audit, management review |
| **Act** | Corrective actions, continual improvement |

### Roles

- **Executive sponsor**: Accountable for the program; approves risk appetite and recovery objectives
- **BC / EM coordinator**: Runs the program, methodology, plan quality, exercise schedule
- **Business continuity leads**: Own continuity plans for their services
- **IT DR lead**: Owns technical recovery plans and DR testing
- **Crisis management team**: Senior leaders who make strategic decisions during an event

### Scope Decisions

- **Which services, sites and suppliers are in scope**
- **Risk appetite**: How much disruption is tolerable, for which services
- **Integration**: Alignment with enterprise risk management, security, IM and procurement

---

## 4. Hazard Identification & Risk Assessment

A hazard identification and risk assessment (HIRA) identifies what could cause disruption and how likely and severe it is.

### Hazard Categories

- **Natural**: Severe weather, flooding, wildfire, pandemic, extreme heat
- **Technological**: Power or network outage, data centre failure, cloud region outage, software defect
- **Human-caused**: Cyber attack (including ransomware), insider threat, labour disruption, civil unrest
- **Supply chain**: Supplier failure, single-source dependencies, third-party service outages

### Practices

- **Assess likelihood and impact** with consistent scales shared with enterprise risk management
- **Focus on impacts, not just causes**: Loss of site, loss of people, loss of technology, loss of data, loss of a supplier. Plans built for impacts work across many causes
- **Map concentration risk**: Shared dependencies (one identity provider, one region, one supplier) that can take down many services at once
- **Revisit after major change**: New platforms, reorganizations and new suppliers change the risk profile

---

## 5. Business Impact Analysis

A business impact analysis (BIA) determines which activities are time-critical and what they need to recover. ISO/TS 22317 provides guidance.

### Key Measures

| Measure | Definition |
|---------|-----------|
| **MTPD** (maximum tolerable period of disruption) | Time after which impacts become unacceptable |
| **RTO** (recovery time objective) | Target time to resume an activity or system; must be shorter than the MTPD |
| **RPO** (recovery point objective) | Maximum acceptable data loss, measured as time before the disruption |
| **MBCO** (minimum business continuity objective) | Minimum service level acceptable during disruption |

### Impact Dimensions

Assess impact over time (e.g., 4 hours, 1 day, 3 days, 1 week, 1 month) across:

- **Safety and health**
- **Financial**
- **Legal and regulatory**
- **Service delivery and customers**
- **Reputation and public trust**

### Dependencies to Capture

- **People**: Key roles, skills, minimum staffing
- **Premises**: Sites, equipment, alternate locations
- **Technology**: Applications, infrastructure, identity, network
- **Information and data**: Systems of record, vital records, critical datasets and pipelines
- **Suppliers**: Third parties and their own continuity capability

### Tiering

| Tier | Example RTO | Example RPO | Typical services |
|------|-------------|-------------|------------------|
| **Tier 0** | Minutes | Near zero | Identity, core networking, safety systems |
| **Tier 1** | < 4 hours | < 15 minutes | Customer-facing and payment services |
| **Tier 2** | < 24 hours | < 4 hours | Core internal operations, operational reporting |
| **Tier 3** | Days | 24 hours | Analytics, non-critical internal tools |

> **Trade-off**: Shorter RTO/RPO costs more in architecture, licensing and operations. Set objectives from business impact, not from what the technology can do.

---

## 6. Continuity Strategies

| Resource lost | Strategy options |
|---------------|------------------|
| **Site** | Remote work, alternate site, reciprocal agreements, workload transfer |
| **People** | Cross-training, documented procedures, succession, surge staffing |
| **Technology** | Redundancy, failover, alternate region, manual workarounds |
| **Information** | Backups, replicated repositories, offline copies of vital records |
| **Supplier** | Alternate suppliers, contractual continuity requirements, inventory buffers |

**Practices**:

- **Manual workarounds**: Document how a service operates at minimum level without its primary system, and for how long
- **Supplier assurance**: Require suppliers to provide continuity plans, test results and recovery commitments in contracts
- **Cost vs recovery speed**: Choose the cheapest strategy that meets the RTO, not the fastest available

---

## 7. IT Disaster Recovery & Data Resilience

### DR Patterns

| Pattern | Recovery speed | Cost | Notes |
|---------|---------------|------|-------|
| **Backup & restore** | Hours to days | Low | Simplest; RTO depends on data volume and rebuild automation |
| **Pilot light** | Hours | Low–medium | Core components running at minimum; scale up on failover |
| **Warm standby** | Minutes to hours | Medium | Scaled-down full environment running in another region |
| **Active-active** | Near zero | High | Multi-region serving; complex consistency and conflict handling |

### Backup Practices

- **3-2-1 rule (or stronger)**: At least three copies, on two media types, one offsite; add an immutable or offline copy for ransomware resilience
- **Immutability and isolation**: Backups that attackers with admin credentials cannot delete or encrypt
- **Restore testing**: An untested backup is an assumption; test restores regularly and measure actual recovery time
- **Recovery order**: Restore in dependency order (identity → network → data stores → pipelines → applications → reports)

### Data Platform Considerations

- **Infrastructure as code**: Rebuild workspaces, pipelines and permissions from code rather than by hand
- **Metadata and configuration**: Back up catalogs, pipeline definitions, secrets references and access policies, not only data
- **Replay capability**: Retain raw/bronze data or source events long enough to rebuild downstream layers
- **Recovery validation**: Reconcile row counts, checksums and quality checks after restore before declaring recovery
- **Critical dataset inventory**: Know which datasets support tier 0–1 services, and their lineage

> **Note**: For platform specifics, see [Azure](../platform/azure.md), [Databricks](../platform/databricks.md), [Fabric](../platform/fabric.md) and [Infrastructure](../platform/infrastructure.md). For data SRE practices, see [Data Operations](operations.md).

---

## 8. Incident Command & Escalation

The Incident Command System (ICS), and Ontario's Incident Management System (IMS) based on it, provide a scalable structure:

| Function | Responsibility |
|----------|----------------|
| **Command** | Overall incident objectives and decisions; safety, liaison and public information officers support the commander |
| **Operations** | Tactical response activities |
| **Planning** | Situational awareness, incident action plans, documentation |
| **Logistics** | Resources, facilities, technology, supplies |
| **Finance / Administration** | Costs, procurement, time tracking, claims |

### Practices

- **Defined activation levels**: Monitoring → partial activation → full activation, with clear triggers
- **Escalation criteria**: Objective thresholds (duration, scope, safety, data loss, media attention) for escalating to crisis management
- **Single decision log**: Record decisions, rationale and time; needed for after-action review and potential legal scrutiny
- **Operational cadence**: Regular situation briefings with consistent format

---

## 9. Crisis Communications

- **Audience map**: Staff, customers or residents, regulators, suppliers, media, elected officials, partners
- **Pre-approved templates**: Holding statements for likely scenarios, ready to adapt
- **Single source of truth**: One owner for public messaging; consistent internal and external messages
- **Multiple channels**: Mass notification, email, SMS, website, social media; assume some channels are down
- **Regulatory notifications**: Know notification obligations and timelines (e.g., privacy breach reporting to the commissioner)
- **Cadence**: Commit to update times even when there is no new information

---

## 10. Plans & Documentation

| Plan | Content |
|------|---------|
| **Emergency response plan** | Life safety, evacuation, shelter-in-place, emergency contacts |
| **Crisis management plan** | Team membership, activation, decision authority, communications |
| **Business continuity plans** | Per-service recovery steps, minimum staffing, workarounds, dependencies |
| **IT DR plans / runbooks** | Technical recovery steps, recovery order, validation checks |
| **Crisis communications plan** | Audiences, templates, approvals, channels |

**Plan quality**:

- **Action-oriented**: Checklists and decision points, not narrative policy
- **Role-based**: Assign tasks to roles with named alternates
- **Available offline**: Plans must be accessible when primary systems, sites or identity providers are down
- **Version controlled**: Owner, review date and change history recorded

---

## 11. Exercises & Testing

| Type | Description | Validates |
|------|-------------|-----------|
| **Plan walkthrough** | Review plan steps with owners | Plan accuracy, awareness |
| **Tabletop exercise** | Discussion-based scenario with decision points | Roles, decision-making, coordination |
| **Functional exercise** | Simulated operations in real time without full deployment | Procedures, communication, EOC operations |
| **Technical DR test** | Restore or fail over systems | RTO/RPO achievability, runbooks |
| **Full-scale exercise** | Real deployment of people and resources | End-to-end capability |

### Practices

- **Exercise program**: Progress from simple to complex over a multi-year cycle; exercise every critical plan at least annually
- **Realistic scenarios**: Include loss of key people, loss of identity provider, and ransomware with corrupted backups
- **Measure, don't assume**: Record actual recovery times against RTOs
- **After-action reports**: Capture what went well, gaps and corrective actions with owners and due dates
- **Track corrective actions to closure**: Unresolved findings are the most common reason the same failure recurs

---

## 12. Maintenance & Continuous Improvement

### Review Triggers

- **Scheduled**: At least annually for BIA, risk assessment and plans
- **Change-driven**: New systems, reorganizations, new sites, new suppliers, migrations
- **Event-driven**: After real incidents and exercises

### Metrics

| Metric | Signal |
|--------|--------|
| **% critical services with current BIA and plan** | Program coverage |
| **% plans exercised in last 12 months** | Preparedness |
| **Actual vs target RTO/RPO in tests** | Recovery capability |
| **Open corrective actions (age)** | Improvement discipline |
| **Critical suppliers with verified continuity plans** | Third-party resilience |

---

## 13. Common Failure Modes

- **Plans that assume the systems are up**: Plans stored only in the system that failed, or requiring the identity provider to access
- **RTOs set by IT, not business impact**: Objectives that are either unaffordable or irrelevant to the service
- **Backups never restored**: Recovery time and integrity unknown until a real event
- **Backups reachable by attackers**: Ransomware encrypts or deletes backups along with production
- **Ignoring dependencies**: Application recovered but upstream identity, DNS, data feeds or suppliers are still down
- **Exercises without follow-through**: Findings recorded but never fixed
- **One-person knowledge**: Recovery depends on a single expert who may be unavailable

---

> **Related**: [Information Management](information_management.md) · [Database](database.md) · [Data Operations](operations.md) · [Data Security](security.md) · [Standards](../../resources/standards.md)
