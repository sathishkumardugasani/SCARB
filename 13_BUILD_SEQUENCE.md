# SCARB Build Sequence and Delivery Gates

**Document ID:** SCARB-PLAN-001  
**Version:** 0.1

## 1. Delivery strategy

Build vertical slices that include UI, API, domain, persistence, authorization, audit, tests, and deployment. Do not build all screens first. Do not parallelize write-heavy foundational work until shared contracts are stable.

## 2. Gate 0 — Decisions and repository readiness

Deliver approved/provisional decision register, repository, branch protections, cloud environment, pinned tool versions, secrets/environment contract, and exact build/test commands in `AGENTS.md`.

Exit: Codex can clone, restore, build a minimal solution, run tests, and report a diff in a reproducible environment.

## 3. Gate 1 — Platform skeleton

- Create .NET solution and React project.
- Establish Domain/Application/Infrastructure/API/Worker/Migration boundaries.
- PostgreSQL development environment and first migration.
- health, Problem Details, correlation, structured logging.
- authentication adapter stub/approved provider integration.
- Redis and Blob ports with development adapters.
- Terraform dev baseline and CI checks.

Exit: deployed API/Web and Worker health endpoints; CI green.

## 4. Gate 2 — Nine-day vertical slice

Implement create/save, minimal form, document requirement/upload, submit, RA assignment/approval, unauthorized rejection, state event, audit, outbox, Worker delivery stub, Detail timeline, and Playwright scenario.

Exit: development deployment demonstrates AT-VS-001 through AT-VS-006.

## 5. Gate 3 — Forms and document readiness

Versioned Sections A-H, parent/child logic, validation, action/term/lineage, period/cost, required-document rules, checklist, replacement/versioning, return-to-submit correction loop.

Exit: representative new, option, adjustment, and addendum scenarios pass.

## 6. Gate 4 — QA/QC and functional reviews

Resolve DEC-001/003/007 or maintain explicit pilot assumptions. Implement applicability, assignment, parallel reviews, findings, responses, completion/reopen/waiver, progress and blockers.

Exit: all applicable blocking reviews gate advancement deterministically.

## 7. Gate 5 — Committee and leadership

Resolve recommendation cardinality. Implement meetings, recommendation, DCOS, COS, disapproval, cancellation, return, reassignment, notification, and segregation tests.

Exit: full happy/exception paths pass without administrator impersonation.

## 8. Gate 6 — Funding, reporting, administration

Financial fields, funded outcome, report/PDF, settings, versioned publication, lookups, templates, schedules, delegations, operational notification center.

Exit: configuration changes are versioned/tested/audited; final decision and funding are distinct.

## 9. Gate 7 — Migration and hardening

Staging pipeline, mappings, quarantine, reconciliation, load/performance, security, accessibility, backup/restore, monitoring, runbooks, deployment slots and rollback.

Exit: rehearsal accepted and no critical issue open.

## 10. Gate 8 — Pilot and production

Business UAT, training, final migration/delta, cutover, legacy read-only, daily stabilization, formal acceptance.

## 11. Parallel-work guidance

Safe early parallel tasks: UX component exploration, test-harness setup, source-data profiling, threat-model review, Terraform module research. Avoid concurrent edits to shared domain contracts, schema, workflow runtime, and OpenAPI until maintainers assign nonoverlapping scopes.

## 12. Change control

Any change to workflow authority, role accountability, core entities, security boundary, cloud-service exclusions, or MVP scope requires an updated decision and affected specification/test IDs before implementation.
