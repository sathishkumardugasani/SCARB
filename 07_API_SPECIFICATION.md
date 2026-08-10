# SCARB API Specification

**Document ID:** SCARB-API-001  
**Version:** v1 draft

## 1. API standards

- Base path `/api/v1`.
- JSON over HTTPS except file streams.
- OpenAPI committed and reviewed.
- Generated TypeScript client used by React.
- RFC-style Problem Details for errors.
- `X-Correlation-Id` returned for every request.
- `ETag`/row-version required for mutable aggregate commands.
- `Idempotency-Key` required for transitions and document initiation.
- Server computes authorization and available actions.

## 2. Error contract

```json
{
  "type": "https://errors.scarb/validation",
  "title": "The action cannot be completed",
  "status": 400,
  "correlationId": "uuid",
  "errors": [
    {"code": "BR-DOC-004", "field": null, "message": "Two required documents are missing."}
  ]
}
```

Do not expose stack traces, SQL, secrets, or sensitive authorization internals.

## 3. Identity and context

- `GET /me`: identity, application roles, organization scope, delegations, and non-sensitive capabilities.
- `GET /lookups/{type}`: effective governed lookup values.

## 4. Contracts

- `POST /contracts`: create draft.
- `GET /contracts`: authorized paginated list with filters.
- `GET /contracts/{id}`: 360-degree summary and available actions.
- `PATCH /contracts/{id}`: update permitted draft/returned fields with ETag.
- `POST /contracts/{id}/submit`: execute submit action.
- `GET /contracts/{id}/timeline`: status/review/comment/document activity.
- `GET /contracts/{id}/audit`: auditor-authorized audit view.

List filters: status, action type, directorate, assignee, review type, review month, blocker, fiscal year, search term, created/updated ranges. Apply bounded page sizes.

## 5. Forms

- `GET /contracts/{id}/form`: effective form definition plus responses and validation state.
- `PUT /contracts/{id}/form/responses`: save responses with row version.
- `POST /contracts/{id}/form/validate`: full validation without transition.

The client never supplies executable rule expressions.

## 6. Documents

- `GET /contracts/{id}/document-requirements`.
- `POST /contracts/{id}/documents/uploads`: authorize/initiate upload.
- `POST /contracts/{id}/documents/uploads/{uploadId}/complete`: validate and commit metadata.
- `GET /documents/{id}/download`: authorized download/redirect.
- `POST /documents/{id}/versions`: replace with new version.
- `POST /documents/{id}/accept`, `/reject`, `/inactivate`.

The server resolves Blob locators. Original filename is metadata only.

## 7. Workflow

- `GET /contracts/{id}/workflow`: state, progress, blockers, assignments, available actions.
- `POST /contracts/{id}/workflow/actions/{actionCode}`: execute one authorized action.

Request:

```json
{
  "expectedVersion": "opaque-etag",
  "comment": "Required rationale",
  "decisionData": {},
  "clientRequestId": "uuid"
}
```

Response includes new state, row version, progress, blockers, available actions, and correlation ID.

## 8. Reviews and findings

- `GET /contracts/{id}/reviews`.
- `POST /contracts/{id}/reviews/calculate-applicability`.
- `POST /contracts/{id}/reviews/assign`.
- `GET /reviews/{id}`.
- `POST /reviews/{id}/start`, `/complete`, `/return`, `/reopen`.
- `POST /reviews/{id}/findings`.
- `POST /findings/{id}/respond`, `/resolve`, `/waive`.

Waiver requires separate approved permission and reason.

## 9. Committee, approval, funding

- `POST /contracts/{id}/recommendations`.
- `GET /contracts/{id}/recommendations`.
- Leadership decisions execute through workflow actions rather than generic record updates.
- `PUT /contracts/{id}/funding-details` under funding authorization.
- `POST /contracts/{id}/workflow/actions/fund`.

## 10. Collaboration and administration

- Comments: list/create/reply; edit policy to be decided, with edit history if enabled.
- Team: add/remove/delegate with audit.
- Meetings: list/create/update/assign contracts.
- Admin: versioned endpoints for forms, rules, workflow, lookups, document types, review types, schedules, templates, and notification definitions.
- Published configuration versions are immutable; change creates a new version.

## 11. HTTP behavior

- 200 read/action result; 201 create; 202 accepted background work; 204 permitted no-content mutation.
- 400 business/validation; 401 unauthenticated; 403 unauthorized; 404 hidden/not found; 409 concurrency/state/idempotency conflict; 413 size; 415 type; 422 structurally valid but unprocessable only if the project standard adopts it.

## 12. Acceptance requirements

- OpenAPI lint passes.
- Contract tests verify API implementation and generated client.
- Every mutation documents role/policy, validations, audit, and side effects.
- Every list enforces record scope and pagination.
- Transition endpoints are idempotent and concurrency protected.
- File endpoints never expose persistent storage credentials.
