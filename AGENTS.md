# SCARB Repository Instructions for Codex

## Mission

Build SCARB as a RhyBus-based, cloud-portable contract review application. Read the relevant files in this build pack before planning or editing. Treat `Confirmed` requirements as authoritative, `Provisional` items as working assumptions, and `Blocked` items as stop conditions for production-final behavior.

## Required context order

1. `01_PRODUCT_REQUIREMENTS.md`
2. feature-relevant workflow and business rules
3. `04_RACI.md`
4. data, security, API, UX, tests, migration, and deployment files relevant to the task
5. `13_BUILD_SEQUENCE.md` and the assigned task in `14_AGENT_TASKS.md`

## Technology and architecture

- React.js + TypeScript.
- ASP.NET Core Web API and Worker.
- Modular monolith.
- PostgreSQL with EF Core/Npgsql for the initial certified release.
- Redis through a portable adapter; never sole durable business storage.
- Azure Blob Storage for bytes; PostgreSQL for document metadata.
- App Service for API/Web and Worker.
- Transactional outbox; no Azure Service Bus.
- Terraform and Azure DevOps pipelines.

## Layering rules

- Domain contains invariants and no Azure SDK references.
- Application contains use cases, policies, ports, commands, and queries.
- Infrastructure implements database, Redis, Blob, identity, and delivery adapters.
- API controllers translate HTTP and contain no business rules.
- React contains presentation behavior and never authorizes or determines transitions.
- Worker handlers are idempotent.

## Nonnegotiable controls

- Do not introduce microservices, Azure Functions, Logic Apps, Service Bus, Cosmos DB, or cloud workflow engines.
- Do not hardcode SCARB-specific rules in React.
- Do not store secrets in source, documentation, Terraform variables committed to Git, or client assets.
- Do not update workflow status outside the workflow runtime.
- Successful transitions atomically write state, status event, audit, and outbox.
- Do not let Administrator permission imply business approval.
- Do not discard migration exceptions.
- Do not weaken authorization or tests to make a scenario pass.
- Do not add production dependencies without documenting rationale and obtaining review.

## Repository layout

```text
src/Scarb.Domain
src/Scarb.Application
src/Scarb.Infrastructure
src/Scarb.Api
src/Scarb.Worker
src/Scarb.Contracts
src/Scarb.Migration
src/scarb-web
tests/
database/
infrastructure/terraform/
docs/
```

If the actual repository differs, update this file and the architecture record in the same reviewed change.

## Work protocol

For each task:

1. Restate goal, governing requirement/rule/test IDs, allowed files, and done condition.
2. Inspect existing patterns before adding new abstractions.
3. For complex tasks, write a short implementation plan.
4. Add/update tests; demonstrate failure before implementation where practical.
5. Implement the smallest coherent change.
6. Run focused tests, then required project checks.
7. Review the diff for security, authorization, data loss, concurrency, audit, accessibility, and scope creep.
8. Report changes, commands/tests, results, assumptions, and unresolved blockers.

## Required checks

Exact commands must be updated after repository scaffolding. Expected categories:

```text
dotnet format --verify-no-changes
dotnet build
dotnet test
npm run lint
npm run typecheck
npm test
npm run test:e2e
terraform fmt -check
terraform validate
```

Do not claim success for a check not run. State the blocker and run the safest available subset.

## Database rules

- Migrations are forward-reviewed and tested against a disposable database.
- Use constraints for critical integrity.
- Use UTC and optimistic concurrency.
- Avoid N+1 and unbounded queries.
- Destructive migrations require an approved migration/recovery plan.
- Core relationships remain relational; JSONB is not a dumping ground.

## API and security rules

- Server recomputes every authorization decision.
- Use reviewed DTOs; prevent over-posting.
- Use Problem Details, correlation IDs, ETags, and idempotency where specified.
- Never expose internal stack traces, SQL, secrets, persistent Blob credentials, or excessive authorization detail.
- Add negative authorization tests for every consequential endpoint.

## Frontend rules

- Use the generated API client.
- Render API-provided available actions.
- Implement loading, empty, validation, error, unauthorized, and conflict states.
- Meet keyboard/semantic/accessibility acceptance.
- Keep KPIs on Dashboard/List and decision context on 360 Detail.

## Code review rules

Flag as high priority:

- authorization only in UI;
- missing status/audit/outbox atomicity;
- Redis treated as source of truth;
- missing organization/assignment scope;
- submitter self-approval or admin approval path;
- mutable historical events;
- silent migration loss;
- non-idempotent worker behavior;
- destructive migration without recovery;
- test weakened to match incorrect implementation.

## Definition of done

A task is done only when its acceptance IDs pass, affected builds/lints/tests pass, migration and operational impacts are documented, no critical security/accessibility issue remains, and the diff stays within declared scope.
