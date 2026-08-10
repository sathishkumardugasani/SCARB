# SCARB Acceptance and Evaluation Specification

**Document ID:** SCARB-TEST-001  
**Version:** 0.1

## 1. Quality gates

Every feature task must include tests that fail before implementation where practical, then pass after implementation. Required suites: domain unit, application policy, database integration, API contract, React component, Playwright end-to-end, accessibility, security, and migration reconciliation as applicable.

## 2. Core vertical-slice acceptance

### AT-VS-001 Create and submit

Given an authorized Submitter, when they create a draft, enter required baseline data, upload required evidence, and submit, then the API persists the action, creates/advances the workflow, returns progress and available actions, and appends audit/outbox evidence.

### AT-VS-002 Missing documents

Given a blocking calculated document requirement without an accepted active version, submission or document-completion transition fails with `BR-DOC-004`, state does not advance, and no transition event is created.

### AT-VS-003 RA approval

Given a complete action assigned to an RA Reviewer in scope, approval advances to Requirement Verification and produces exactly one status event, audit event, and notification intent.

### AT-VS-004 Unauthorized approval

Given the Submitter or an out-of-scope reviewer, the same RA action returns 403, state does not change, and the denial is safely audited.

### AT-VS-005 Concurrency

Given a stale ETag/version, a transition returns 409 and displays current state without overwriting intervening changes.

### AT-VS-006 Idempotent retry

Given the same actor, idempotency key, and action payload retried after an uncertain response, the system returns the original result and does not duplicate events or notifications.

## 3. Workflow scenario matrix

For each transition TR-001 through TR-011 test:

- authorized happy path;
- unauthenticated and unauthorized role;
- wrong organization/assignment;
- wrong current state;
- missing comment/input;
- each blocking rule failure;
- stale version/concurrent update;
- duplicate request;
- database rollback before commit;
- postcommit notification/worker failure;
- audit and available-action results.

Exception transitions also require reason, permission, and history-preservation tests.

## 4. Business-rule tests

- SCA number uniqueness, format, fiscal-year agreement, and null-segment rejection.
- Action/term compatibility and lineage cycle prevention.
- POP/base/option date ordering and overlap.
- Costs nonnegative and total calculation.
- Form answer type, requiredness, parent/child visibility, and version retention.
- Required-document trigger, deduplication, acceptance, version replacement, and inactivation.
- Review applicability, assignment, blocking finding, completion evidence, reopen, and waiver.
- Recommendation type/rationale and final DEC-002 cardinality.
- Submitter self-approval and administrator approval prohibition.
- Funding only after approval with required financial data.

## 5. API and frontend tests

- OpenAPI lint and implementation conformance.
- Generated TypeScript client compiles.
- Problem Details and correlation ID contract.
- Pagination boundaries and record-scope enforcement.
- Over-posting is rejected/ignored according to DTO policy.
- React renders loading, empty, error, validation, unauthorized, and conflict states.
- React only displays API-provided available actions.
- Browser payload tampering cannot execute an unauthorized action.

## 6. Document tests

- allowed/blocked file type and maximum size;
- malicious/invalid filename normalization;
- hash generation and metadata correctness;
- interrupted upload and orphan cleanup;
- cross-record download denial;
- new version preserves old version;
- Blob unavailable behavior;
- no storage credential in browser source, logs, or API payload.

## 7. Redis resilience tests

- cache miss produces correct database-backed result;
- Redis unavailable degrades without business-state loss;
- stale permission cache is invalidated or server safely rechecks consequential actions;
- cache deletion does not alter workflow status, reviews, documents, or audit;
- lock expiry cannot duplicate durable job results.

## 8. Worker/outbox tests

- business transaction and outbox are atomic;
- worker claims once under concurrency;
- handler is idempotent;
- transient failure retries with backoff;
- permanent failure dead-letters and alerts;
- notification failure does not roll back completed approval;
- scheduled reminders use UTC and do not double-send.

## 9. Accessibility acceptance

- automated WCAG scan has no critical/serious violation in MVP routes;
- complete primary journeys using keyboard only;
- visible focus and logical order;
- form labels/instructions/error summary association;
- status not color-only;
- tables have semantic headers;
- modals manage focus and restore it;
- JAWS/manual review of Dashboard, List, Detail, Data Entry, and decision action.

## 10. Performance and reliability baseline

Provisional targets pending NFR approval:

- authorized list/detail p95 <= 2 seconds under expected pilot load excluding large file transfer;
- transition p95 <= 3 seconds before asynchronous delivery;
- no unbounded queries or payloads;
- health endpoints distinguish liveness/readiness;
- restart of API/Worker recovers durable jobs without manual data correction.

## 11. Definition of accepted feature

A feature is accepted only when requirements and rule IDs are traced, tests pass, no critical security/accessibility issue remains, database migration is reversible or has approved recovery, operational impacts are documented, and the Product Owner accepts the demonstrated behavior.
