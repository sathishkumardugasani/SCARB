# SCARB Data Model and Migration-Oriented Dictionary

**Document ID:** SCARB-DATA-001  
**Version:** 0.1

## 1. Modeling standards

- Internal primary keys are UUIDs.
- `sca_number` is a unique business identifier, not the primary key.
- All timestamps are `timestamptz` in UTC.
- Configurations, workflows, forms, and rules are versioned.
- Historical event/audit tables are append-only.
- Foreign keys are enforced.
- User-facing deletions in retained domains are soft inactivations.
- Every mutable aggregate has an optimistic concurrency token.

## 2. Core entities

### `contracts`

Stable business subject across actions. Fields: `id`, canonical project name, owning organization/directorate, created timestamps, active flag, row version.

### `contract_actions`

One submission/review action: `id`, `contract_id`, `sca_number`, action type, contract term, fiscal year, primary staff, classification, category, type, status/workflow link, previous action ID, justification, submission fields, row version.

Constraints: unique `sca_number`; no lineage cycles; submitted action has required organization and fiscal-year data.

### `contract_periods`

`id`, action ID, period type (`BASE`, `OP1`-`OP5`, `OTHER`), start/end, cost, sequence. Unique action+period type; start <= end.

### `financial_attributes`

Action ID, POP/total/labor costs, estimated FTE, appropriation, BAG, MDEP, AMSCO, WBS, PR, funding and award references.

## 3. Workflow entities

- `workflow_definitions`: logical workflow identity.
- `workflow_versions`: published immutable version and effective dates.
- `workflow_states`: state code, title, type, ordinal, tooltip.
- `workflow_transitions`: action, source/target, role/policy, rule set, comment requirement.
- `workflow_instances`: aggregate ID, workflow version, current state, assignment, started/completed timestamps, row version.
- `workflow_status_events`: append-only before/after state and actor evidence.

No business API may directly update `workflow_instances.current_state_id` outside the workflow runtime.

## 4. Forms and rules

- `form_definitions`, `form_versions`, `form_sections`, `form_questions`, `question_options`.
- `form_response_sets` and `form_responses` reference the exact form version.
- `rule_sets`, `rule_versions`, `rule_conditions`, `rule_outcomes`.
- `rule_evaluations` may retain consequential evaluation evidence.

Questions support parent ID, display order, answer type, help text, conditional rule, and required rule.

## 5. Documents

- `document_types`: canonical governed type.
- `document_requirement_rules`: condition-to-required-type mapping, blocking flag, deduplication key.
- `document_requirements`: evaluated requirement for one action with rule version and status.
- `documents`: logical document tied to action and type.
- `document_versions`: Blob locator, sanitized/original filename, MIME type, byte size, hash, uploader, timestamps, active/accepted state.
- `document_reviews`: reviewer, decision, comment, timestamp.

Blob credentials and raw file bytes are never stored in these tables.

## 6. Reviews and decisions

- `review_types`: Legal, IMIT, RM, DCS Procurement, CMRA, IAA, Space, Manpower, AT/OPSEC, Optional SME.
- `review_applicability`: evaluated result, rule version, explanation.
- `review_assignments`: action, type, assignee/group, due date, state, blocking flag.
- `review_findings`: severity, description, status, response, disposition, actor evidence.
- `review_events`: append-only review activity.
- `committee_recommendations`: type, rationale, author/member, meeting, active/effective markers.
- `approval_decisions`: decision type, authority role, outcome, rationale, timestamp, workflow event.

Recommendation cardinality remains configurable and blocked for final production design by DEC-002.

## 7. Collaboration, scheduling, and operations

- `comments`: parent comment, subject entity type/ID, type, body, author, timestamp.
- `contract_team_members`: user, role, active period, added/removed evidence.
- `review_meetings`: month/year, date, description, status, owner.
- `notifications`: business notification intent and delivery state.
- `outbox_messages`: durable asynchronous event.
- `scheduled_jobs`: due/lock/retry/dead-letter fields.
- `audit_events`: actor, action, subject, before/after or structured changes, reason, correlation, timestamp.

## 8. Lookup governance

Replace the column-oriented metadata export with `lookup_types` and `lookup_values`. Fields include code, label, aliases, active/effective dates, display order, and source. Lookup aliases support migration normalization but new records persist the canonical value ID.

Contracting command and office are separate entities with a one-to-many relationship.

## 9. Source mapping

| Source sheet | Primary targets |
|---|---|
| SCAContractsMasterList | contracts, actions, periods, financial attributes, workflow instance |
| SCAContractStatusHistoryList | workflow status events/activity events |
| SCAContractCommentsList | comments |
| SCAContractDocumentsLibrary | documents and versions |
| SCAContractPDFLibrary | generated document versions |
| SCAContractTeamMembersList | team members/events |
| SCAContractCommitteeRecommendations | recommendations |
| SCAFormSectionQuestionsList | form definition/version/questions |
| SCARequiredDocumentNamesList | document requirement rules |
| SCAStatusInfoLogicList | workflow states/reference mapping |
| SCAContractMetadataPropertiesList | governed lookups |
| SCAFormContractingCommandCrossWalk | commands/offices |
| SCALinesofEffort | action-line-of-effort association |
| SCARBMonthlyReviewSchedule | review meetings |
| SCAReportsMasterList | financial/reporting records |
| SCASavedContractsList | draft/action staging evidence |

## 10. Data-quality controls

Quarantine malformed SCA numbers, orphan children, conflicting active recommendations, invalid status `1965`, unknown lookup aliases, and unresolvable document folders. Preserve source sheet, row number, raw payload, error codes, proposed resolution, owner, and disposition.

## 11. Required indexes

- unique normalized SCA number;
- action by contract and action date;
- workflow by state, assignee, organization, due date;
- reviews by action/type/state/assignee;
- documents by action/type/active;
- events/audit by aggregate and timestamp;
- outbox by status/next attempt/lock;
- case-insensitive search indexes for approved searchable identifiers and names.
