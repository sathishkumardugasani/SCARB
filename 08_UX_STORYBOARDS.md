# SCARB UX Storyboards

**Document ID:** SCARB-UX-001  
**Version:** 0.1

## 1. Experience principles

- Built around how functional users perform the review, not around database lists.
- Current status, accountable owner, blockers, and next action are always visible.
- Server-authorized actions appear as top-level actions; unauthorized actions are not offered.
- KPI content belongs mainly on Dashboard and List.
- Detail screens prioritize decisions, evidence, documents, collaboration, status notes, and progress.
- Every screen supports loading, empty, success, validation, authorization, concurrency, and service-failure states.
- WCAG 2.1 AA and Section 508-aligned behavior is part of acceptance.

## 2. Frame 1 — Dashboard

**Roles:** all authenticated users, with scoped results.  
**Goal:** understand workload, urgency, bottlenecks, and upcoming decisions.

Regions:

- My Requests, My Reviews, Awaiting My Decision.
- Status distribution and aging.
- Missing-document and overdue-review queues.
- Upcoming SCARB meetings.
- Recent consequential activity.

Primary actions: create request; open assigned review; open saved view. Metrics are links to filtered lists and never reveal unauthorized counts.

Acceptance: keyboard reachable; counts reconcile to authorized list queries; no sensitive data in global cards; empty states explain next action.

## 3. Frame 2 — Contract List

**Goal:** find and act on authorized contract actions.

Columns: SCA Number, Project, Action Type, Directorate, Status, Owner/Assignee, workflow stage, document readiness, review completion, blocker, due/aging, last updated.

Filters: My Requests, My Reviews, status, action type, directorate, assignee, review type, fiscal year, SCARB month, blocker, date range. Support saved personal views without creating separate exported lists.

Row action opens 360-Degree Detail. Bulk approval is excluded from MVP. Export requires explicit permission and audit where required.

## 4. Frame 3 — 360-Degree Contract Detail

**Goal:** provide complete context for a functional decision.

Header:

- SCA Number and project name;
- current state and status tooltip;
- action type/term, directorate, owner;
- workflow, document, and review progress;
- explicit blockers;
- top-level available actions.

Tabs:

1. Summary — essential metadata, period/cost, classification, lineage.
2. Form — versioned Sections A-H and answers.
3. Period & Cost — base/options and calculation explanation.
4. Documents — requirement checklist, files, versions, review state.
5. Reviews — applicability, assignee, state, findings, evidence, due date.
6. Recommendations — meeting and committee outcomes.
7. Comments — contract/review/document threads.
8. Timeline — readable chronological business events.
9. Audit — authorized technical/business evidence.

Actions open a confirmation surface showing decision, required comment, unmet rules, and consequences. A stale-version response refreshes context and never silently overwrites.

## 5. Frame 4 — Data Entry

**Roles:** Submitter/Alternate and authorized returned-request editors.

Sections:

- action identity and lineage;
- organization and contracting metadata;
- period and cost;
- Sections A-H;
- required-document checklist;
- review-readiness summary.

Behavior:

- autosave may be used but must display saved/unsaved/error state;
- client validation provides immediate help; server validation is authoritative;
- conditional questions explain why shown when useful;
- changing an answer recalculates affected document/review requirements;
- submission displays all blocking issues grouped by section;
- submitted content is read-only unless returned or separately authorized.

## 6. Frame 5 — Settings

**Roles:** narrowly authorized administrators and configuration owners.

Areas: workflow versions, form versions, rule sets, document types/requirements, review types/applicability, lookups, contracting crosswalk, schedules, templates, notification definitions, roles/delegations.

Publishing requires validation summary, conflicts, effective date, reason, and confirmation. Published versions are not edited in place. Preview/test must be available before publication.

## 7. Distinct functional-review workspace

Use the 360 Detail Reviews tab plus a focused review route when the task needs extended evidence. Show review scope, required evidence, relevant form answers/documents, findings, responses, completion criteria, and history. A reviewer cannot edit unrelated contract data.

## 8. Notifications and collaboration

Notifications deep-link to the authorized record/action. The application notification center is source-of-truth for business notification intent; delivery adapters may send email. Notification failure does not roll back a completed business transition but is visible to support and retried.

## 9. Responsive/accessibility contract

- Support desktop and tablet widths; mobile may provide read/triage but full large-form authoring is not an MVP promise.
- Semantic headings, landmarks, labels, tables, and buttons.
- Visible focus, logical keyboard order, skip navigation.
- Status and validation not conveyed by color alone.
- Error summary links to fields.
- Accessible names for icons and file actions.
- No inaccessible custom controls where native behavior suffices.
- Test with automated tools plus keyboard and JAWS/manual assistive-technology review.

## 10. Traceability

Each implemented component references requirement IDs, business-rule IDs, API operations, and acceptance scenarios. Screens may not introduce new workflow actions or business fields without updating the governing specifications.
