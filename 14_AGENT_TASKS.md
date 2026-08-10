# SCARB Codex Task Catalog

**Document ID:** SCARB-TASK-001  
**Version:** 0.1

## Task contract

Every task prompt must specify goal, context files, requirement/rule/test IDs, allowed scope, exclusions, deliverables, checks, and done condition. One task should create one reviewable change. Codex must stop on a listed blocked decision rather than invent production behavior.

## SCARB-001 Repository scaffold

**Goal:** create the solution/repository layout and baseline checks.  
**Read:** Product, Deployment, Security, `AGENTS.md`.  
**Deliver:** .NET solution/projects, React TypeScript project, test projects, formatter/lint configs, README commands.  
**Exclude:** SCARB business feature implementation.  
**Done:** clean restore/build/test/lint; repository commands update AGENTS.

## SCARB-002 Development persistence

**Goal:** establish PostgreSQL EF Core infrastructure and first schema for contract/action/workflow/audit/outbox.  
**Read:** Data Model, Workflow, Architecture.  
**Deliver:** entities/configurations, migration, constraints/indexes, integration-test database fixture.  
**Done:** migration up on disposable DB; constraints/concurrency tests pass.

## SCARB-003 API foundation

**Goal:** implement versioning, Problem Details, correlation, health, auth context port, ETag and idempotency foundations.  
**Read:** API, Security, Acceptance.  
**Exclude:** business transitions.  
**Done:** contract tests and negative error-leakage tests pass.

## SCARB-004 React application shell

**Goal:** implement accessible routing/layout for Dashboard, List, Detail, Data Entry, Settings and generated API client setup.  
**Read:** UX, API, Security.  
**Exclude:** invented workflow actions and production styling finalization.  
**Done:** routes, loading/error/unauthorized patterns, keyboard smoke tests pass.

## SCARB-005 Contract create/save

**Goal:** create and update an authorized draft with baseline metadata.  
**IDs:** BR-ID-001/002/003, AT-VS-001.  
**Deliver:** use cases, API, React form, persistence, audit, tests.  
**Done:** ownership/scope, validation, over-posting, concurrency tests pass.

## SCARB-006 Document requirement/upload

**Goal:** calculate one representative requirement and securely upload/version a document.  
**IDs:** BR-DOC-001-009, AT-VS-002.  
**Deliver:** Blob port/adapter, metadata, hash, endpoints, React checklist, failure cleanup, tests.  
**Done:** missing document blocks; cross-record access and credential exposure tests pass.

## SCARB-007 Workflow runtime and submit

**Goal:** implement versioned state/transition execution and submit.  
**IDs:** TR-001/002, workflow execution contract, AT-VS-001/005/006.  
**Deliver:** runtime, policies, status/audit/outbox atomicity, API available-actions, tests.  
**Done:** no direct state update path; concurrency/idempotency/rollback pass.

## SCARB-008 RA review vertical slice

**Goal:** assign and approve/disapprove RA review end to end.  
**IDs:** TR-003/004, BR-APR-001/004/005, AT-VS-003/004.  
**Deliver:** API, UI decision, timeline, notification intent, authorization tests.  
**Done:** correct role+scope+assignment required; self/out-of-scope approval rejected.

## SCARB-009 Worker and outbox

**Goal:** durable idempotent outbox processing with retry and dead letter.  
**Read:** Architecture, Deployment, Acceptance.  
**Deliver:** claim/lock, handlers, retry policy, metrics, tests.  
**Done:** concurrent workers and failure/restart scenarios pass without duplication.

## SCARB-010 Dynamic forms

**Goal:** versioned Sections A-H with parent/child logic and response persistence.  
**IDs:** BR-FRM-001-007.  
**Deliver:** configuration model, API, React rendering, validation, tests.  
**Done:** historical response version retained and hidden nonapplicable fields do not block.

## SCARB-011 Action lineage, periods, costs

**Goal:** implement action/term compatibility, previous-action lineage, periods and totals.  
**IDs:** BR-ID-004-006, BR-ACT, BR-DATE, BR-COST.  
**Done:** cycle/date/overlap/cost positive and negative tests pass.

## SCARB-012 Functional review engine

**Goal:** applicability, assignment, parallel state, findings, completion and blockers.  
**Blocked by:** production-final DEC-001/003/007. Pilot assumptions must be explicit.  
**IDs:** BR-REV-001-008.  
**Done:** only completed blocking applicable reviews allow advancement.

## SCARB-013 Committee and leadership

**Goal:** recommendation, DCOS, COS, returns/disapprovals/cancellation.  
**Blocked by:** DEC-002 recommendation cardinality and authorized bypass decisions.  
**Done:** separation and all exception paths tested and audited.

## SCARB-014 Funding/reporting

**Goal:** financial validation, Funded transition, report/PDF reference to exact action version.  
**Blocked by:** DEC-005 RM segregation and PDF ADR.  
**Done:** funding cannot precede approval; required codes and audit/outbox pass.

## SCARB-015 Administration

**Goal:** versioned forms/rules/workflow/lookups/review/document configuration with preview and publication controls.  
**Done:** no in-place published edits; admin cannot perform business approval; publication audited.

## SCARB-016 Migration pipeline

**Goal:** stage/transform/load/quarantine/reconcile all 20 sheets.  
**Read:** Data Model and Migration.  
**Done:** every source row has a disposition; known exception classes reported; representative 360 records reconcile.

## SCARB-017 Terraform development deployment

**Goal:** reproducible dev App Services, PostgreSQL, Redis, Blob and settings/connectivity.  
**Read:** Architecture, Security, Deployment.  
**Done:** plan reviewed, apply succeeds, API/Worker health and smoke tests pass; no secrets in output/source.

## SCARB-018 Production hardening

**Goal:** security, accessibility, performance, backup/restore, monitoring, runbooks and cutover readiness.  
**Blocked by:** approved environment/security/identity boundary.  
**Done:** all production go-live gates in Deployment Specification have evidence and owners.
