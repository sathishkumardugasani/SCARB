# SCARB Azure Deployment and Operations Specification

## 0. Solution architecture baseline

SCARB is a RhyBus-owned modular monolith hosted on Azure. Azure supplies managed hosting and infrastructure; application workflow, rules, authorization, audit, and domain behavior remain in the SCARB codebase.

Runtime components are:

- React web client hosted with the web application;
- ASP.NET Core HTTP API on Azure App Service;
- ASP.NET Core background worker on a separate App Service or WebJob process;
- PostgreSQL as the authoritative transactional store;
- Azure Blob Storage for document binaries;
- Azure Cache for Redis for cache, distributed coordination, and short-lived state only;
- Microsoft Entra ID for workforce authentication;
- transactional outbox for reliable asynchronous work.

The codebase SHALL use bounded modules for Contracts, Workflow, Forms, Documents, Reviews, Decisions, Funding, Collaboration, Administration, and Audit. Modules may share one deployment and database while retaining explicit service and persistence boundaries. Redis SHALL never be the system of record, and all state-changing operations SHALL commit domain data, workflow history, and outbox/audit records atomically where applicable.

Architecture fitness checks SHALL reject client-only authorization, direct cross-module table writes, unaudited workflow transitions, business state stored only in Redis, and asynchronous messages emitted without an outbox-backed transaction.

**Document ID:** SCARB-DEP-001  
**Version:** 0.1

## 1. Deployment model

Initial Azure deployment uses:

- App Service for React/static assets and ASP.NET Core API;
- separate always-on App Service for Worker;
- PostgreSQL;
- Azure Blob Storage;
- Azure Managed Redis-compatible service through a portable adapter;
- Terraform;
- Azure DevOps CI/CD.

Do not introduce Azure Functions, Logic Apps, Service Bus, Cosmos DB, or a cloud workflow engine without an approved ADR.

## 2. Environments

`dev`, `test`, `staging`, and `prod` use the same Terraform modules with environment-specific sizing, network, identity, settings, retention, and scaling. Begin with dev; create later environments when the vertical slice proves the module baseline.

No environment shares production business data, credentials, storage containers, database, or Redis namespace with another environment.

## 3. Terraform structure

```text
infrastructure/terraform/
  modules/app-service
  modules/postgresql
  modules/redis
  modules/blob
  modules/identity
  modules/network
  modules/monitoring
  environments/dev
  environments/test
  environments/staging
  environments/prod
```

Terraform state is protected, access controlled, backed up, and never committed. Plans are reviewed before apply. Production apply requires an approval gate.

## 4. CI pipeline

On pull request:

1. restore pinned dependencies;
2. format/lint/type-check;
3. compile backend and frontend;
4. unit and integration tests;
5. OpenAPI generation/lint and client compatibility;
6. database migration validation;
7. secret/dependency/SAST scans;
8. build immutable versioned artifacts;
9. publish test evidence.

## 5. CD pipeline

1. deploy infrastructure changes through reviewed plan;
2. backup/check database and apply compatible migration;
3. deploy API/Web and Worker to staging slot/environment;
4. run health and smoke tests;
5. run critical Playwright tests;
6. approve promotion;
7. swap/promote;
8. verify telemetry and business health;
9. rollback application or execute documented database recovery if gates fail.

Production database changes follow expand-migrate-contract; destructive changes require explicit data migration and recovery evidence.

## 6. Configuration and secrets

Environment variables/App Service settings supply endpoints and secrets. No secret appears in Git, Terraform source, React build, logs, test snapshots, or generated documentation. Production secret-management mechanism is an ADR if use of Key Vault is intentionally excluded.

## 7. Health and observability

- `/health/live`: process alive, no dependency fanout.
- `/health/ready`: database and required startup dependencies; Redis readiness may be degraded rather than fatal if correctness remains.
- structured logs with correlation/causation IDs;
- metrics for request latency/errors, transition outcomes, authorization denials, outbox age/failures, worker retries/dead letters, Blob errors, database saturation, Redis availability, and migration jobs;
- alerts have named operational owners and runbook links.

Monitoring destination is DEC-010 if Azure-native monitoring services are excluded.

## 8. Backup, recovery, and resilience

- PostgreSQL point-in-time/backup policy and tested restoration.
- Blob version/recovery policy appropriate to retention.
- Redis is rebuildable and not included as authoritative recovery data.
- Outbox and scheduled jobs recover from API/Worker restarts.
- Defined RPO/RTO before production.
- Quarterly or policy-required recovery exercise.

## 9. Go-live gates

- workflow/RACI decisions approved;
- security/identity boundary approved;
- production infrastructure reproduced from Terraform;
- migration rehearsal and reconciliation accepted;
- security/accessibility/performance critical tests pass;
- backup and restore demonstrated;
- support, incident, rollback, and data-correction runbooks active;
- Product Owner and deployment authority approve cutover.

## 10. Initial nine-day development milestone

Deploy one vertical slice: sign in; create/save contract; upload document; submit; assign RA; approve as RA; reject unauthorized actor; display status history/audit; process outbox notification intent. This is a development baseline, not production authorization.
