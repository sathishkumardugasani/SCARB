# SCARB RACI and Accountability Boundaries

**Document ID:** SCARB-RACI-001  
**Version:** 0.1

## 1. Legend

- **R:** performs the work.
- **A:** owns the outcome and decision; exactly one accountable business authority is preferred per activity.
- **C:** provides required input.
- **I:** receives status or outcome.
- **A/R:** same role is accountable and responsible.

RhyBus may be responsible for deterministic execution, validation, notification, and audit but is never accountable for consequential approval decisions.

## 2. Core RACI

| Activity | Submitter | RA | BO/TC | QA/QC | SMEs | SCARB | DCOS | COS | RM/Funding | Admin | RhyBus |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Create/save request | R | I | A | I | I | I | I | I | C | I | C |
| Complete form/metadata | R | C | A | C | C | I | I | I | C | I | C |
| Calculate document requirements | C | I | A | C | C | I | I | I | I | I | R |
| Upload documents | R | I | A | C | C | I | I | I | I | C | C |
| RA mission/completeness review | C | A/R | C | I | C | I | I | I | I | I | C |
| Requirement verification | C | C | A/R | C | C | I | I | I | C | I | C |
| Determine/assign reviews | I | C | A | R | C | I | I | I | C | I | C |
| Perform functional review | C | C | A | C | R | I | I | I | C | I | C |
| Confirm SCARB readiness | I | C | A/R | R | C | I | I | I | C | I | C |
| Committee recommendation | I | C | C | C | C | A/R | I | I | C | I | C |
| DCOS review | I | I | C | I | C | C | A/R | I | C | I | C |
| Final approval/disapproval | I | I | C | I | C | C | C | A/R | C | I | C |
| Validate funding/GFEBS data | I | I | C | I | C | I | I | I | A/R | I | C |
| Maintain configuration | I | I | C | C | C | I | I | I | I | A/R | C |
| Preserve audit and timeline | I | I | A | I | I | I | I | I | I | C | R |

## 3. Functional review ownership

| Review | Responsible | Accountable working assumption | Consulted | Status |
|---|---|---|---|---|
| Legal | Legal Reviewer | Business Office / TC | Submitter, RA | Confirmed activity; accountability provisional |
| IM/IT | IM/IT Reviewer | Business Office / TC | Submitter, Legal | Confirmed activity; accountability provisional |
| RM QA | RM Reviewer | Business Office / TC | Submitter, DCS Procurement | Confirmed; segregation decision open |
| DCS Procurement | DCS Procurement Reviewer | Business Office / TC | Legal, RM, Submitter | Confirmed; naming boundary open |
| CMRA | CMRA Reviewer | Business Office / TC | Submitter, Manpower, RM | Confirmed |
| IAA/Agreements | IAA Reviewer | Business Office / TC | Legal, RM, Submitter | Confirmed |
| Space | Space Reviewer | Business Office / TC | Submitter, RA | Confirmed activity |
| Manpower | Manpower Reviewer | Business Office / TC | Submitter, CMRA | Confirmed activity |
| AT/OPSEC | AT/OPSEC Reviewer | Business Office / TC | Submitter, Legal | Reviewer identity provisional |
| Optional SME | Assigned SME | Business Office / TC | Applicable reviewers | Provisional |

## 4. Segregation rules

1. Submitter/Alternate Submitter cannot approve their request.
2. Administrator cannot use administrative authority to make a business decision.
3. DCS Procurement review and DCOS leadership approval are separate responsibilities.
4. Recommendation and final approval are separate decisions.
5. RM QA and final funding may require different users; DEC-005 must decide.
6. Delegation is time-bounded, explicit, and audited.

## 5. Decision owners

| Decision | Owner required |
|---|---|
| QA/QC organizational ownership | Business Office Process Owner |
| Recommendation cardinality | SCARB Chair / Business Owner |
| Review applicability and completion evidence | Business Office + Functional Leads |
| Authorized bypass transitions | Business Office / SCARB Chair |
| RM segregation | RM Lead |
| Meeting scheduling ownership | SCARB Chair |
| Administrative overrides | System Owner + Security/Compliance |

No implementation task may convert a provisional accountability assignment into a production control without an approved decision record.
