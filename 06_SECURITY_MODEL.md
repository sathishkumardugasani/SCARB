# SCARB Security, Authorization, and Audit Model

**Document ID:** SCARB-SEC-001  
**Version:** 0.1  
**Compliance status:** Provisional pending deployment/ATO boundary

## 1. Security objectives

- authenticate every user and service;
- enforce least privilege and record scope;
- preserve segregation of duties;
- protect contract and document data in transit and at rest;
- make approvals, exceptions, and administrative changes attributable;
- fail closed for authorization and transition uncertainty;
- support accessibility without weakening security controls.

## 2. Trust boundaries

The browser is untrusted. React display state, hidden controls, cached roles, and WebAssembly output are never authorization evidence. The ASP.NET Core API is the policy-enforcement point. PostgreSQL is the durable authorization/business source; Redis may cache derived permission data with short TTL and explicit invalidation.

## 3. Authentication

Use an identity-provider adapter, initially Microsoft Entra ID. Validate issuer, audience, signature, lifetime, and required claims. Resolve the external subject to an internal user identity. CAC/federation requirements, tenant, login initiation, and exact claims are DEC-008.

Service-to-service access uses workload identity or environment-provided secrets; no secrets in source control or React bundles.

## 4. Authorization model

Decision inputs:

```text
authenticated subject
+ application role
+ organization/directorate scope
+ record/team/review assignment
+ current workflow state
+ requested action
+ active delegation
+ segregation rules
= allow or deny
```

The API returns server-computed `availableActions`. Endpoint policies independently re-evaluate permission at execution time.

## 5. Application roles

Submitter, Alternate Submitter, RA Reviewer, Business Office Reviewer, QA/QC Coordinator, each functional reviewer type, SCARB Member, SCARB Chair, DCOS Approver, COS Approver, Funding Manager, Auditor, and System Administrator.

Roles do not automatically imply global record access. Scope and assignment remain required unless an approved audit/read role applies.

## 6. Segregation and delegation

- A submitter cannot approve their own action.
- Administrative access cannot perform business approval.
- Recommendation, DCOS review, COS decision, and funding are distinct authorities.
- Delegation has grantor, delegate, roles/actions, scope, start/end, reason, approval if required, and audit trail.
- The system rejects a transition when the same-user prohibition applies.

## 7. Data and document controls

- TLS for all connections.
- Database and Blob encryption at rest.
- Blob access only through authorized API/proxy or time-limited scoped access.
- Validate filename, type, size, and content; calculate a hash.
- Never trust a client-provided Blob path.
- Protect exports and logs from excessive sensitive data.
- Define retention, legal hold, and deletion policies before production.

## 8. Audit events

Audit at minimum:

- login/security context resolution;
- create, submit, return, cancel, approve, disapprove, fund;
- review assignment/completion/reopen/waiver;
- document upload/replace/inactivate/accept/reject/download where required;
- role, delegation, team, rule, workflow, lookup, and template changes;
- administrative override;
- migration/import decision;
- authorization denial for consequential actions.

Audit event fields include actor, effective role, subject/action, outcome, reason, UTC time, correlation ID, source context, and structured before/after evidence. Audit is append-only.

## 9. Application security controls

- allowlist request DTOs; prevent over-posting;
- parameterized data access through EF Core;
- output encoding and content security policy;
- CSRF protection appropriate to token/cookie model;
- rate limits for sensitive endpoints;
- bounded upload and request sizes;
- idempotency for transitions and jobs;
- optimistic concurrency;
- safe error responses with Problem Details;
- dependency, secret, SAST, and container/package scans in CI;
- no production diagnostic detail returned to users.

## 10. Operational access

Separate environment access. Production data access is time-bounded, approved, logged, and limited. Database and Blob administrative access must not be necessary for normal application support. Break-glass procedures require alerting and retrospective review.

## 11. Required security tests

- horizontal and vertical privilege escalation;
- submitter self-approval;
- cross-directorate access;
- tampered role/action payload;
- stale-token/removed-assignment behavior;
- concurrency replay and duplicate transition;
- malicious file names/types/sizes;
- direct Blob access attempts;
- injection, XSS, CSRF, SSRF where applicable;
- audit omission/tampering attempts;
- Redis outage and cache poisoning resistance;
- administrative override boundaries.

## 12. Blocking decisions

- deployment cloud/impact level and system boundary;
- identity tenant, CAC/federation, claims, and lifecycle;
- data classification and document retention;
- monitoring/SIEM destination;
- external notification transport;
- required NIST/DoD control baseline and evidence ownership.

This file defines secure engineering behavior but does not claim compliance certification.
