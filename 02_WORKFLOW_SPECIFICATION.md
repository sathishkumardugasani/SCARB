# SCARB Workflow Specification

**Document ID:** SCARB-WF-001  
**Version:** 0.1  
**State-machine status:** Provisional

## 1. Workflow principles

1. The API is the sole authority for available actions and transitions.
2. A transition is allowed only when role, scope, assignment, state, concurrency, and business preconditions succeed.
3. Each transition is one database transaction containing state update, status event, audit event, and outbox messages.
4. Consequential decisions remain with named human roles.
5. Returned requests retain all prior events and evidence.
6. Definitions are versioned; an in-flight instance retains its workflow version unless an explicit migration is approved.

## 2. Canonical states

| ID | State | Type | Primary accountable role | Evidence status |
|---|---|---|---|---|
| WF-00 | Draft | Working | Business Office process owner; Submitter responsible | Recommended |
| WF-01 | Waiting for Documents | Working/blocked | Business Office / TC | Confirmed |
| WF-02 | RA Office Review | Review | RA Office | Confirmed |
| WF-03 | Requirement Verification | Review | Business Office / TC | Confirmed |
| WF-04 | QA/QC Coordination | Review | Business Office / TC | Confirmed; coordinator identity provisional |
| WF-05 | Functional Reviews | Parallel review | Business Office / TC | Confirmed |
| WF-06 | SCARB Review | Committee review | SCARB Committee | Confirmed |
| WF-07 | DCOS Review | Approval | DCOS | Confirmed |
| WF-08 | COS Decision | Approval | COS | Confirmed |
| WF-09 | Approved Awaiting Funding | Working | RM / Funding | Recommended split from historical status 8 |
| WF-10 | Funded | Terminal-success | RM / Funding | Confirmed |
| WF-X1 | RA Disapproved | Terminal/returnable | RA Office | Confirmed |
| WF-X2 | DCOS Disapproved | Terminal/returnable | DCOS | Configured; limited observed evidence |
| WF-X3 | COS Disapproved | Terminal/returnable | COS | Confirmed |
| WF-X4 | Canceled | Terminal | Authorized process owner | Confirmed |

## 3. Main transition path

| Transition | From | To | Responsible actor | Blocking conditions |
|---|---|---|---|---|
| TR-001 Save Draft | Draft | Draft | Submitter/Alternate | Valid record ownership and concurrency |
| TR-002 Submit | Draft | Waiting for Documents or RA Review | Submitter | Required fields; document calculation complete |
| TR-003 Documents Complete | Waiting for Documents | RA Review | Business Office / TC | All blocking documents accepted |
| TR-004 RA Approve | RA Review | Requirement Verification | Assigned RA Reviewer | RA checklist complete; comment |
| TR-005 Requirement Verified | Requirement Verification | QA/QC Coordination | Business Office / TC | Contract metadata, term, lineage, dates, costs valid |
| TR-006 Assign Reviews | QA/QC Coordination | Functional Reviews | QA/QC Coordinator | Applicable reviews calculated and assigned |
| TR-007 Reviews Complete | Functional Reviews | SCARB Review | QA/QC Coordinator | All applicable blocking reviews complete; findings resolved |
| TR-008 Record Recommendation | SCARB Review | DCOS Review | SCARB Committee/Chair | Valid committee outcome; comment; meeting evidence |
| TR-009 DCOS Complete | DCOS Review | COS Decision | DCOS | Review complete; comment |
| TR-010 COS Approve | COS Decision | Approved Awaiting Funding | COS | Final approval comment and record version valid |
| TR-011 Fund | Approved Awaiting Funding | Funded | RM / Funding | Required financial identifiers and funding evidence |

## 4. Exception transitions

- `RETURN_TO_SUBMITTER`: Any permitted review stage to Draft/Waiting for Documents with reasons and requested corrections.
- `DISAPPROVE_RA`: RA Review to RA Disapproved.
- `DISAPPROVE_DCOS`: DCOS Review to DCOS Disapproved.
- `DISAPPROVE_COS`: COS Decision to COS Disapproved.
- `CANCEL`: Nonterminal state to Canceled, limited to authorized roles and requiring a reason.
- `REASSIGN`: Same state; changes assignment without changing business status and creates audit/notification events.
- `ADMIN_CORRECT`: Does not impersonate an approval; requires reason, before/after values, elevated permission, and alert/audit.

## 5. Parallel functional review model

Each applicable review is its own record with these states:

`Not Assigned -> Assigned -> In Review -> Finding Raised -> Response Submitted -> Completed`

Alternative outcomes: `Not Applicable`, `Returned`, `Canceled`, `Reopened`.

The parent workflow may advance only when:

- all blocking applicable reviews are `Completed`;
- no blocking finding is open;
- completion evidence exists for every completed review;
- the QA/QC completion action is authorized.

Applicable review types include Legal, IM/IT, Resource Management QA, DCS Procurement, CMRA, IAA/Agreements, Space Utilization, Manpower, AT/OPSEC, and Optional SME.

## 6. Transition execution contract

Every action endpoint must:

1. Authenticate the caller.
2. Load the workflow instance and current row version.
3. Resolve effective application roles and record scope.
4. Confirm assignment and segregation-of-duty rules.
5. Validate action-specific input.
6. Evaluate all blocking rules server-side.
7. Update the instance using optimistic concurrency.
8. Append a status event and audit event.
9. Append outbox messages.
10. Commit once.
11. Return the new state, available actions, progress, and correlation ID.

## 7. Status event contract

Required fields:

- event ID and workflow instance ID;
- previous and new state;
- action ID and definition version;
- actor identity, effective role, organization, and assignment;
- UTC timestamp;
- required comment or decision rationale;
- correlation and causation IDs;
- source IP/device metadata when permitted;
- record version before and after;
- associated review, document, recommendation, or meeting ID.

Events are append-only and cannot be physically deleted through the application.

## 8. Progress computation

Return three independent measures:

- workflow stage: current ordinal and total applicable stages;
- documents: accepted blocking requirements / blocking requirements;
- reviews: completed blocking applicable reviews / blocking applicable reviews.

Return explicit blockers. Do not calculate one overall percentage unless a business-approved weighting model is supplied.

## 9. Legacy-state mapping

Historical IDs 1-14 map to canonical workflow states through a migration lookup. The value `1965` is not a valid target state and must be quarantined as a legacy sentinel with the source event preserved. Same-state events, including QA/QC-to-QA/QC, migrate as activity events unless business validation proves they were transitions.

## 10. Acceptance gates

- Every transition has positive, unauthorized, validation-failure, and concurrency tests.
- No API can directly overwrite current status.
- Every successful transition produces exactly one status event and at least one audit event.
- Retried commands are idempotent.
- A Redis outage cannot alter transition correctness.
- Browser manipulation cannot reveal or execute unauthorized actions.
