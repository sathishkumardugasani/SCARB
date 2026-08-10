# SCARB Business Rules Catalog

**Document ID:** SCARB-BR-001  
**Version:** 0.1

## 1. Rule execution standard

Each implemented rule has an immutable ID, version, trigger, conditions, outcome, severity, message, evidence, owner, and tests. Supported severity values are `Blocking`, `Warning`, and `Informational`. Rules execute server-side; client validation is an additional usability layer only.

## 2. Identity and lineage

| Rule | Requirement | Severity | Status |
|---|---|---|---|
| BR-ID-001 | SCA Number is mandatory after formal submission. | Blocking | Confirmed |
| BR-ID-002 | SCA Number is unique among active and historical contract actions. | Blocking | Recommendation |
| BR-ID-003 | SCA Number must not contain blank or `null` segments. | Blocking | Confirmed data-quality need |
| BR-ID-004 | Fiscal-year segment must agree with the stored fiscal year. | Blocking | Provisional |
| BR-ID-005 | Adjustment/addendum/option actions must reference a valid previous approved action where required. | Blocking | Confirmed/provisional applicability |
| BR-ID-006 | An action cannot reference itself or create a lineage cycle. | Blocking | Recommendation |

## 3. Action and term compatibility

| Rule | Requirement | Severity |
|---|---|---|
| BR-ACT-001 | `newcontract` normally uses `BASE`. | Blocking after validation |
| BR-ACT-002 | `optionyearcontract` uses OP1-OP5 and supplies the corresponding dates/cost. | Blocking |
| BR-ACT-003 | `adjustment` uses ADJ and requires prior SCA number, prior amount, and justification. | Blocking |
| BR-ACT-004 | `addendum` uses ADD and requires prior SCA number and purpose. | Blocking |
| BR-ACT-005 | Normalize lookup aliases such as MOD/MODS and BPA spacing variants before validation. | Blocking migration; warning UI |

## 4. Date and cost rules

- BR-DATE-001: POP start must be on or before POP end.
- BR-DATE-002: Base start must be on or before base end.
- BR-DATE-003: Each option start must be on or before its end.
- BR-DATE-004: Option periods must be sequential and nonoverlapping unless an approved exception exists.
- BR-DATE-005: A cost without its period dates, or dates without their required cost, is invalid.
- BR-COST-001: Costs and FTE quantities are numeric and nonnegative.
- BR-COST-002: Total project cost equals base plus applicable option costs unless an explicitly stored adjustment model applies.
- BR-COST-003: The system displays the calculation components and does not hide rounding.
- BR-COST-004: Changes to approved cost information create a new action or authorized correction, not silent replacement.

## 5. Forms

- BR-FRM-001: Submitted responses retain their form-definition version.
- BR-FRM-002: A parent question controls the visibility/applicability of configured children.
- BR-FRM-003: Hidden nonapplicable fields do not block completion.
- BR-FRM-004: Previously captured answers are not silently erased when a condition changes; the system records their disposition.
- BR-FRM-005: Answer value must conform to the configured answer type and allowed domain.
- BR-FRM-006: Help text is presentation guidance and is not stored as an answer.
- BR-FRM-007: Configuration changes require version, effective date, reason, and audit event.

## 6. Document requirements

- BR-DOC-001: Required documents are calculated from action type, contract term, form answers, and review rules.
- BR-DOC-002: Only active, accepted document versions satisfy blocking requirements.
- BR-DOC-003: Duplicate triggers map to one logical requirement when `Isduplicate` or an equivalent deduplication rule applies.
- BR-DOC-004: Missing blocking documents route or retain the action in Waiting for Documents.
- BR-DOC-005: Each uploaded file has a document type, hash, version, uploader, timestamp, and Blob reference.
- BR-DOC-006: Replacement creates a new version and preserves prior metadata.
- BR-DOC-007: Inactivation/deletion does not erase audit history.
- BR-DOC-008: `QuestionNumber = 0` migrates as a global/action-term rule, pending DEC-009 confirmation.
- BR-DOC-009: File name alone is not sufficient to identify document type.

Examples confirmed in the export include COR certification evidence, eCMRA evidence, J&A/competition documentation, IAA/7600A/B support, AT/OPSEC form, and BASE/OPTIONS document packages.

## 7. Functional review rules

- BR-REV-001: Applicability is evaluated before assignment and stored with the evaluated rule version.
- BR-REV-002: Only authorized users may complete their assigned review type.
- BR-REV-003: A reviewer cannot complete on behalf of another reviewer without audited delegation.
- BR-REV-004: A blocking finding prevents parent workflow advancement until resolved or formally waived.
- BR-REV-005: Completion requires outcome, rationale/comment, actor, and timestamp; review-specific evidence is configurable.
- BR-REV-006: Reopening a completed review requires reason and audit evidence.
- BR-REV-007: All blocking applicable reviews must complete before SCARB readiness.
- BR-REV-008: QA/QC coordination cannot itself substitute for a domain review.

## 8. Committee and approval rules

- BR-COM-001: Recommendation types are Status Quo, Reduce Level of Effort, and Terminate unless configuration is formally extended.
- BR-COM-002: Reduce LOE and Terminate require rationale.
- BR-COM-003: The effective-recommendation cardinality is **Blocked by DEC-002** because 24 historical contracts contain multiple active recommendations.
- BR-APR-001: Submitters cannot approve their own action.
- BR-APR-002: SCARB recommendation is not final COS approval.
- BR-APR-003: COS approval cannot modify original request content.
- BR-APR-004: Approval/disapproval requires an authorized role, current assignment, current state, and current row version.
- BR-APR-005: Administrative permissions do not confer business approval authority.

## 9. Funding and reporting

- BR-FND-001: Funding may occur only after final approval.
- BR-FND-002: Required financial identifiers are validated before Funded status.
- BR-FND-003: Pre-review RM and final funding responsibility must follow DEC-005 segregation decision.
- BR-FND-004: A funding action creates history, audit, and reporting/outbox records.
- BR-RPT-001: Generated PDFs and reports reference the exact contract-action version used.

## 10. Authorization and audit

- BR-SEC-001: Permission equals role + organization scope + record assignment + state + requested action.
- BR-SEC-002: Denied consequential actions are logged without exposing sensitive authorization detail to the caller.
- BR-SEC-003: Audit records are append-only.
- BR-SEC-004: Every administrative override captures reason, approver if required, before/after value, and correlation ID.
- BR-SEC-005: Redis and client-side state cannot authorize or commit business decisions.

## 11. Rule-engine constraints

Administrators may compose approved operators (equals, range, contains, empty, lookup exists, document exists, review complete, all, any). They may not enter arbitrary SQL, C#, JavaScript, or executable expressions. Every rule publication must pass schema validation, conflict detection, test examples, and authorization.
