# SCARB Product Requirements

**Document ID:** SCARB-PRD-001  
**Version:** 0.1  
**Status:** Provisional for implementation planning  
**Product:** SCARB Contract Review on RhyBus

## 1. Purpose

Build a cloud-portable SCARB contract review and approval application using RhyBus. The application will replace the behavior represented by the supplied `SCARB Data.xlsx` export while correcting its fragmented data model, implicit business rules, inconsistent identifiers, and limited progress visibility.

The product must provide organizational memory, governance, process understanding, and execution context. Azure is the initial hosting environment; workflow, forms, rules, authorization, audit, scheduling, notifications, and reporting remain RhyBus-owned capabilities.

## 2. Evidence baseline

The initial evidence is the 20-sheet SCARB export and the derived RACI analysis. The export contains 182 master contracts, 1,150 status events, 1,543 comments, 1,298 document-library records, 100 recommendations, 88 team records, form definitions, required-document rules, schedules, lookups, templates, reports, and role-related activity.

Evidence classifications used in this package:

- **Confirmed:** directly represented by configuration or consistently observed data.
- **Provisional:** supported by evidence but requires a named business decision.
- **Recommendation:** target-state design introduced to make the application secure, auditable, maintainable, or cloud portable.
- **Blocked:** implementation must not finalize until the stated decision is resolved.

## 3. Business outcome

SCARB will enable authorized functional users to prepare, review, approve, fund, and audit contract actions through one governed workspace.

Success means:

- current status, owner, blockers, documents, reviews, and decision history are visible in one 360-degree record;
- the system prevents invalid transitions and missing mandatory evidence;
- applicable functional reviews can execute in parallel without losing accountability;
- approvals and exceptions remain human decisions;
- all consequential actions are attributable and auditable;
- historical SCARB data can be reconciled to the new model;
- the application can be reproduced and deployed through automation.

## 4. Personas and roles

- Submitter and Alternate Submitter
- RA Office Reviewer
- Business Office / TC Requirement Reviewer
- QA/QC Coordinator
- Legal, IM/IT, RM, DCS Procurement, CMRA, IAA, Space, Manpower, AT/OPSEC, and optional SME reviewers
- SCARB Committee Member and Chair
- Deputy Chief of Staff Approver
- Chief of Staff Approver
- Funding Manager
- Auditor
- System Administrator

Role definitions and accountability are specified in `04_RACI.md`.

## 5. MVP capabilities

### 5.1 Contract intake

- Create and save a draft contract action.
- Support new contract, option-year, task-order, adjustment, and addendum actions.
- Preserve lineage to a previously approved SCA where applicable.
- Generate or validate the SCA business identifier.
- Capture contract metadata, periods, costs, classifications, organizations, and funding identifiers.

### 5.2 Dynamic form

- Render Sections A-H from versioned configuration.
- Support parent/child questions, help text, conditional visibility, answer types, and validation.
- Retain the form-definition version used for each submitted action.

### 5.3 Documents

- Calculate required documents from contract attributes and form answers.
- Upload, version, classify, download, replace, inactivate, and review documents.
- Store bytes in Azure Blob Storage and metadata in the relational database.
- Prevent submission or advancement when blocking document requirements are unmet.

### 5.4 Workflow and review

- Execute a versioned RhyBus state machine.
- Support return, rejection, cancellation, reassignment, and correction paths.
- Assign and complete applicable parallel functional reviews.
- Record findings, responses, disposition, comments, and completion evidence.
- Record SCARB recommendations and DCOS/COS decisions.
- Record funding and award outcomes.

### 5.5 Collaboration and visibility

- Dashboard, Contract List, 360-Degree Detail, Data Entry, and Settings.
- My Requests and My Reviews.
- Comments associated with the contract, workflow event, review, or document.
- Progress expressed separately as workflow stage, document readiness, and review completion.
- Timeline and audit views.

### 5.6 Administration

- Govern statuses, transitions, roles, lookups, questions, rules, required documents, review types, schedules, templates, and notifications.
- Version configuration and preserve its effective dates.
- Require explicit audit evidence for overrides.

## 6. Target technology

- React.js and TypeScript client.
- ASP.NET Core Web API as the authoritative server.
- Modular-monolith architecture.
- PostgreSQL initial system of record using EF Core and Npgsql.
- Redis behind a portable abstraction; Redis is never the sole business record.
- Azure Blob Storage for document bytes.
- Web/API and Worker deployed as separate Azure App Services.
- Transactional outbox for durable asynchronous work.
- Terraform and Azure DevOps pipelines.

## 7. Scope exclusions for MVP

- Azure Logic Apps, Functions, Service Bus, Cosmos DB, and workflow-native cloud services.
- Microservices decomposition.
- AI-generated approvals or autonomous consequential decisions.
- Direct production GFEBS write integration unless an approved interface is supplied.
- Digital signatures unless policy and identity requirements are supplied.
- Replacing enterprise identity governance.
- Supporting PostgreSQL and SQL Server simultaneously in the first certified release.

## 8. Product constraints

- Browser logic must not be authoritative for workflow or authorization.
- PostgreSQL is the durable business source of truth.
- Redis loss must not lose or corrupt business state.
- A workflow transition must atomically write current state, status history, audit, and outbox records.
- Historical approvals and audit events are append-only.
- Every action must be evaluated against role, organization, assignment, current state, and record version.
- Accessibility target is WCAG 2.1 AA and Section 508-aligned behavior.

## 9. Initial success measures

- 100% of authorized transitions have automated positive and negative tests.
- 100% of migrated master contracts have a reconciliation outcome.
- No unresolved critical orphan is silently discarded.
- Every consequential action creates an audit event.
- A functional user can determine current owner and blocker without opening multiple screens.
- The development environment is reproducible through Terraform and repository setup instructions.
- One complete vertical slice is deployed by the first nine-working-day milestone.

## 10. Critical open decisions

- DEC-001: Is QA/QC Coordinator separate from Business Office?
- DEC-002: May multiple committee recommendations remain active for one SCA?
- DEC-003: Which reviews are mandatory by request type and answer condition?
- DEC-004: Which QA/QC bypass paths are authorized?
- DEC-005: Is RM pre-review segregated from final funding?
- DEC-006: Who owns SCARB meeting scheduling?
- DEC-007: What authoritative evidence completes each functional review?
- DEC-008: What target impact level, identity boundary, and ATO controls apply?

The package is ready for a vertical-slice build under stated assumptions but provisional for production authorization.
