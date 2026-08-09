# SCARB SharePoint Assistant Technical Specification

**Status:** Provisional implementation specification  
**Version:** 0.1  
**Audience:** SCARB business owners, SharePoint team, solution architects, developers, QA, security and operations  
**Related artifacts:** `01_PRODUCT_REQUIREMENTS.md` through `14_AGENT_TASKS.md`, plus `AGENTS.md`

## 1. Executive summary

The SCARB SharePoint Assistant SHALL provide a conversational interface inside the existing SharePoint application. Authenticated business users SHALL be able to ask process questions, retrieve authorized live SCARB records, understand relationships and bottlenecks, and perform permitted workflow actions without navigating every application screen.

The assistant is not the system of record and SHALL NOT independently approve, alter or invent business data. SharePoint remains the initial transactional authority, the SCARB knowledge bank remains the process authority, and a relationship graph acts as a synchronized intelligence projection. Material actions remain governed by SCARB APIs, server-side authorization, validation, confirmation, concurrency controls and audit logging.

The implementation SHALL support later migration from SharePoint storage to the standalone SCARB application without rebuilding the assistant experience. Connectors and action tools must therefore be isolated behind SCARB-owned interfaces.

## 2. Business outcomes

| ID | Outcome | Initial measure |
|---|---|---|
| AST-OUT-001 | Reduce navigation required for routine SCARB work | At least 60% of pilot information requests completed in chat |
| AST-OUT-002 | Improve rule and role understanding | At least 90% grounded-answer accuracy on approved evaluation set |
| AST-OUT-003 | Shorten time to identify pending work | Median response under 10 seconds for supported queries |
| AST-OUT-004 | Reduce incomplete or invalid actions | At least 30% reduction in pilot validation failures |
| AST-OUT-005 | Preserve workflow governance | 100% of assistant actions authorized, validated and audited |
| AST-OUT-006 | Surface process bottlenecks | Role-specific insight summaries available to authorized managers |

The business owner SHALL approve final baselines and target values before production acceptance.

## 3. Confirmed direction and provisional assumptions

### 3.1 Confirmed direction

- The assistant will be embedded in the existing SharePoint application as a chat-style experience.
- It will serve SCARB workflow users according to their application roles.
- It must combine process knowledge with current system data.
- It should support viewing information, explaining relationships, generating insights and performing authorized actions.
- The target implementation uses RhyBus-owned application components hosted on Azure, with Blob Storage and Azure Cache for Redis as selected managed data services.

### 3.2 Provisional assumptions requiring validation

| ID | Assumption | Impact if incorrect | Validation owner |
|---|---|---|---|
| AST-AS-001 | SharePoint Online is the current SCARB transactional authority | Changes connector, hosting and authentication design | SharePoint owner |
| AST-AS-002 | Core records reside in SharePoint lists and documents in SharePoint libraries | Changes source mapping and synchronization | SCARB product owner |
| AST-AS-003 | Microsoft Entra ID is the authoritative workforce identity provider | Changes authentication and user mapping | Security owner |
| AST-AS-004 | An SPFx web part can be deployed to the target tenant/app catalog | Changes the embedded-chat delivery method | SharePoint administrator |
| AST-AS-005 | Application APIs may be hosted in Azure App Service and called from SharePoint | Changes network and deployment topology | Cloud/security owner |
| AST-AS-006 | PostgreSQL is acceptable for the assistant relationship projection | May require a different persistence design | Architecture owner |
| AST-AS-007 | SharePoint permissions alone are insufficient for SCARB business authorization | Determines need for SCARB role policy store | Functional/security owners |

## 4. Scope

### 4.1 MVP

- SPFx assistant panel embedded in the SCARB SharePoint experience.
- Entra-authenticated user context.
- Answers grounded in the 14 SCARB specification files.
- Authorized read access to selected SCARB lists and document metadata.
- Relationship-aware questions across contracts, actions, workflow, reviews, users, roles, documents, findings and decisions.
- Personal work queue, current status, missing-information and delay explanations.
- Safe low-risk actions: add comment, save draft note, assign when authorized and request a return for correction.
- Confirmation, idempotency, concurrency and audit controls.
- Source citations and freshness indicators.
- Evaluation suite for knowledge, data, authorization and actions.

### 4.2 Later phases

- Document upload and document-package preparation.
- Review completion, committee scheduling and recommendation capture.
- Leadership approval actions subject to heightened confirmation.
- Proactive alerts and scheduled summaries.
- Cross-workflow organizational insights.
- Voice interaction and multilingual support.
- Migration of live tools from SharePoint connectors to native SCARB APIs.

### 4.3 Exclusions from MVP

- Autonomous approval, rejection, funding authorization or policy exception.
- Direct natural-language-to-SQL execution.
- Tenant-wide SharePoint search unrelated to SCARB.
- Unrestricted access to document bodies.
- Using Redis, the search index or the graph projection as a transactional authority.
- Training a foundation model on customer data.
- Replacing the existing SharePoint application during the assistant MVP.

## 5. Personas and interaction rights

| Persona | Knowledge | Live data | Initial actions | Restricted actions |
|---|---|---|---|---|
| Requestor | Process and submission guidance | Own/authorized requests | Comment, update draft, submit after confirmation | Review or approve own submission |
| Requirements Manager | Intake and workflow guidance | Assigned portfolio | Assign, return, route and comment | Bypass required reviews |
| Functional Reviewer | Review rules and evidence | Assigned reviews | Record finding, comment, complete eligible review | Modify unrelated reviews |
| QA/QC Reviewer | Quality and validation rules | QA/QC queue | Record result, return or complete | Override segregation rules |
| Committee Coordinator | Scheduling and package rules | Committee-ready items | Schedule and prepare package | Record member recommendation |
| Committee Member | Decision criteria | Assigned packages | Record recommendation | Leadership approval |
| Leadership Approver | Approval rules | Authorized decisions | Approve/reject with heightened confirmation | Alter evidence history |
| Finance/Funding User | Financial and funding rules | Authorized financial records | Record finding or funding action | Access unrelated sensitive records |
| Administrator | Configuration guidance | Configuration and diagnostics | Manage controlled configuration | Change audit history |
| Auditor | Rules and evidence interpretation | Authorized historical records | Export/read evidence | Any business-state mutation |

Every permission SHALL be enforced by the SCARB backend using the current user, business role, record relationship, workflow state and segregation policy. UI visibility and model instructions are not authorization controls.

## 6. Future-state interaction

1. The user opens the assistant within SharePoint.
2. The SPFx client obtains an access token for the Assistant API using the signed-in Entra identity.
3. The Assistant API resolves the user's SCARB roles and authorized scope.
4. The user asks a question or requests an action.
5. The orchestrator classifies the request as knowledge, live data, relationship insight or action.
6. The orchestrator calls only registered tools allowed for that intent and role.
7. Knowledge answers include specification citations; live answers include source and freshness.
8. For a material action, the assistant presents the target, effect, validation result and confirmation request.
9. After confirmation, the backend reauthorizes and revalidates against current SharePoint state.
10. The action is executed with an idempotency key and optimistic concurrency token.
11. The result and audit reference are returned to the user.

Failure, stale-data, denied-access and partial-result states SHALL be explicit. The assistant SHALL never imply that an action succeeded when the authoritative write did not complete.

## 7. Logical architecture

| Component | Responsibility | System-of-record status |
|---|---|---|
| SharePoint/SPFx | Embedded user experience and contextual launch | No |
| Assistant API | Conversation orchestration, routing and response assembly | Conversation metadata only |
| Policy service | Role, record, workflow and action authorization | Reads authoritative policy data |
| Knowledge retrieval service | Retrieves approved rules, process and guidance | Projection of controlled documents |
| Relationship service | Traverses synchronized SCARB entities and edges | Intelligence projection only |
| SCARB action service | Executes typed, validated business commands | Controlled gateway |
| SharePoint connector | Reads/writes approved lists and libraries | Connector to authority |
| Sync worker | Initial load, notifications, delta reconciliation and repair | No |
| PostgreSQL | Graph projection, ingestion state, assistant audit and evaluations | Authoritative only for assistant-owned data |
| Redis | Short-lived cache, locks and conversation coordination | Never authoritative |
| Blob Storage | Generated exports and approved non-SharePoint artifacts | According to artifact class |

All SharePoint-specific logic SHALL remain behind connector interfaces so that later SCARB-native persistence can replace the connector without changing user intents or tool contracts.

## 8. Knowledge architecture

### 8.1 Knowledge classes

| Class | Examples | Refresh trigger |
|---|---|---|
| Normative knowledge | Business rules, workflow gates, permissions | Approved specification change |
| Explanatory knowledge | Glossary, user guidance, role explanations | Documentation release |
| Configuration knowledge | Statuses, action types, required documents | Approved configuration change |
| Operational knowledge | Current records, assignments and deadlines | Live query or sync event |
| Analytical knowledge | Cycle time, bottlenecks and workload | Projection refresh |

### 8.2 Knowledge-unit metadata

Each indexed unit SHALL contain:

- `knowledge_id` and immutable version identifier;
- source artifact and section;
- source authority and approval status;
- domain, entity types, roles and workflow states;
- rule or requirement identifiers where available;
- effective and superseded dates;
- classification and access scope;
- confirmed, provisional or unresolved confidence;
- checksum and ingestion timestamp.

The assistant SHALL prefer approved normative knowledge over explanatory text. Conflicting sources SHALL be surfaced and routed for resolution rather than silently combined.

## 9. Relationship graph

### 9.1 Initial node types

`Contract`, `ContractAction`, `WorkflowInstance`, `WorkflowState`, `StatusEvent`, `Review`, `ReviewFunction`, `Finding`, `Decision`, `FundingRecord`, `Document`, `Comment`, `Meeting`, `Person`, `BusinessRole`, `OrganizationUnit`, `Rule`, `Validation`, `FormDefinition` and `FormResponse`.

### 9.2 Initial edge types

| Edge | From | To |
|---|---|---|
| `HAS_ACTION` | Contract | ContractAction |
| `USES_WORKFLOW` | ContractAction | WorkflowInstance |
| `CURRENTLY_IN` | WorkflowInstance | WorkflowState |
| `HAS_EVENT` | WorkflowInstance | StatusEvent |
| `REQUIRES_REVIEW` | ContractAction | Review |
| `PERFORMED_BY_FUNCTION` | Review | ReviewFunction |
| `ASSIGNED_TO` | Review/ContractAction | Person |
| `ACTS_AS` | Person | BusinessRole |
| `CONTAINS_FINDING` | Review | Finding |
| `SUPPORTED_BY` | Review/Decision | Document |
| `RESULTED_IN` | ContractAction | Decision |
| `ENABLES` | Decision | FundingRecord |
| `GOVERNED_BY` | WorkflowState/Action | Rule |
| `VALIDATED_BY` | Action/FormResponse | Validation |

Every projected node SHALL retain the SharePoint site, list/library, item ID, item version/eTag, modified time and last synchronization time necessary for traceability and freshness checks.

### 9.3 Storage recommendation

Use PostgreSQL adjacency tables for the MVP:

- `graph_nodes(node_id, node_type, source_key, properties_json, source_version, modified_at, synced_at)`;
- `graph_edges(edge_id, edge_type, from_node_id, to_node_id, properties_json, source_version, synced_at)`;
- indexed typed columns for high-frequency identifiers, ownership, state and due dates.

A specialized graph database is deferred until measured traversal complexity, volume or latency demonstrates the need.

## 10. SharePoint source mapping

Before implementation, the team SHALL create a signed-off mapping for every relevant list and library:

| Mapping field | Description |
|---|---|
| Site and list/library ID | Stable SharePoint source identity |
| Business entity | SCARB entity represented by the source |
| Primary identifier | Stable business key and SharePoint item ID |
| Columns | Source-to-canonical field mapping |
| Lookups | Relationship and target resolution |
| Choice values | Canonical enum mapping |
| Person/group fields | Entra object and SCARB person mapping |
| Attachments/documents | Library, folder and metadata relationship |
| Version field | eTag/version used for concurrency |
| Sensitivity | Classification and permitted audiences |
| Retention | Applicable retention and deletion behavior |
| Write authority | Whether the assistant may update the source |

Unknown or ambiguous lookup relationships SHALL enter an exception queue and SHALL NOT be inferred solely from display names.

## 11. Near-real-time synchronization

### 11.1 Initial load

The sync worker SHALL enumerate approved SCARB sources, read records in bounded pages, resolve relationships, record source versions and build the initial graph/search projections. The initial load SHALL be repeatable and produce counts, rejects and reconciliation totals.

### 11.2 Change processing

1. Receive a SharePoint or Microsoft Graph change notification.
2. Validate the notification and acknowledge it quickly.
3. Place a lightweight change reference in the worker queue/outbox.
4. Retrieve the authoritative changed item and required related records.
5. Transform to the canonical SCARB model.
6. Upsert affected graph nodes, edges and search units idempotently.
7. Record synchronization result, source version, latency and exceptions.

Notifications are change signals, not authoritative event payloads.

### 11.3 Reconciliation

- Run delta/incremental reconciliation on a configured schedule.
- Run periodic full count and checksum reconciliation for critical sources.
- Detect missed, duplicated, out-of-order and deleted records.
- Preserve the last successful cursor/token per source.
- Quarantine mapping failures without stopping unrelated sources.
- Alert when data freshness exceeds the agreed threshold.

### 11.4 Consistency model

- Knowledge questions may use the indexed knowledge version.
- Operational summaries may use the projection when its freshness is displayed and acceptable.
- Current status, current assignment and all actions SHALL be verified against SharePoint at request time.
- A write SHALL fail safely if the supplied version/eTag is stale.

## 12. Assistant tool catalog

Tools SHALL be narrowly typed and registered explicitly. Initial tools are:

| Tool ID | Purpose | Type | Confirmation |
|---|---|---|---|
| `kb.search` | Retrieve approved SCARB guidance | Read | No |
| `contract.get` | Retrieve one authorized contract/action | Read | No |
| `workqueue.list` | List work assigned/available to user | Read | No |
| `workflow.explain` | Explain state, gates and next steps | Read | No |
| `relationship.traverse` | Retrieve permitted related entities | Read | No |
| `insight.summarize` | Explain structured approved metrics | Read | No |
| `comment.add` | Add a comment | Write | Yes |
| `assignment.change` | Change an assignment | Write | Yes |
| `action.return` | Return an action for correction | Write | Yes |
| `action.submit` | Submit an eligible action | Write | Yes |

Approval, rejection, funding and destructive administrative tools SHALL remain disabled in the MVP unless separately approved through security, functional and acceptance review.

The model SHALL never receive a generic HTTP client, database client or arbitrary SharePoint write tool.

## 13. Action execution contract

Every write request SHALL include:

- authenticated actor and resolved SCARB roles;
- target entity and stable identifier;
- requested typed action and structured parameters;
- stated user intent;
- current source version/eTag;
- authorization and segregation decision;
- business-validation result;
- user confirmation record;
- idempotency key;
- correlation and conversation IDs;
- resulting source version and audit event ID.

The server SHALL recheck authorization, state, validation and concurrency after confirmation. Confirmation does not reserve permission or workflow state.

## 14. SPFx chat experience

The SharePoint web part SHALL provide:

- docked and full-panel modes;
- current page/entity context with a visible context badge;
- suggested questions based on role and current record;
- source citations and data freshness;
- structured result cards for contracts, tasks, reviews and findings;
- action preview, impact statement and explicit confirmation;
- clear success, denied, validation, stale-data and system-error states;
- conversation reset and context removal;
- accessible keyboard navigation, focus management and screen-reader labels;
- responsive layout compatible with supported SharePoint devices.

The web part SHALL pass only stable context identifiers and user intent to the backend. It SHALL NOT treat hidden controls, client roles or page parameters as trusted authorization evidence.

## 15. Insights model

Initial approved insights are:

- count and age of work assigned to the current user;
- records by workflow state;
- overdue reviews and approaching deadlines;
- missing required documents;
- actions returned and categorized return reasons;
- average and median time in state;
- functional-review workload and completion status;
- committee-ready items and unsatisfied gates.

Metrics SHALL be computed by deterministic queries over governed fields. The language model may explain and summarize results but SHALL NOT invent, recalculate from prose or present unsupported causal claims. Every insight response SHALL identify its time range, scope and last refresh.

## 16. Security, privacy and governance

- Use Entra ID authentication and least-privilege delegated/application permissions as approved.
- Enforce SCARB authorization in the backend for each record and field.
- Apply SharePoint and SCARB classification to indexed content and graph properties.
- Exclude secrets, credentials and prohibited sensitive fields from prompts and indexes.
- Encrypt data in transit and at rest.
- Define conversation retention separately from transactional and audit retention.
- Detect and resist prompt injection in documents and user content.
- Treat retrieved content as data, not executable instruction.
- Maintain allowlisted tools, schemas, destinations and action types.
- Log tool selection, authorization decision, retrieval sources, confirmation and result without unnecessarily storing sensitive prompt content.
- Support audit export by correlation ID, actor, target, action and time.
- Require human accountability for consequential decisions.

## 17. Reliability and nonfunctional requirements

| ID | Requirement |
|---|---|
| AST-NFR-001 | Read requests SHALL time out safely and identify unavailable sources. |
| AST-NFR-002 | Write retries SHALL be idempotent and SHALL NOT duplicate actions. |
| AST-NFR-003 | No action SHALL be reported successful without authoritative confirmation. |
| AST-NFR-004 | Projection freshness SHALL be measurable per source. |
| AST-NFR-005 | A Redis outage SHALL degrade cache/session performance without corrupting business state. |
| AST-NFR-006 | A model-provider outage SHALL not affect SharePoint or SCARB transactional integrity. |
| AST-NFR-007 | The assistant SHALL support correlation across client, API, connector, worker and audit logs. |
| AST-NFR-008 | Accessibility SHALL meet the program's approved Section 508/WCAG baseline. |
| AST-NFR-009 | Retrieval and tool traces SHALL be reproducible for evaluation using protected test data. |

Final latency, availability, retention, throughput and recovery targets remain approval decisions.

## 18. Evaluation and acceptance

### 18.1 Evaluation sets

- Process and terminology questions.
- Role and RACI questions.
- Workflow-state and validation questions.
- Live-record questions with authorized and unauthorized variants.
- Multi-list relationship questions.
- Stale-projection and stale-eTag scenarios.
- Prompt-injection and malicious-document scenarios.
- Ambiguous, unsupported and out-of-scope requests.
- Each supported action with allowed, denied, invalid and duplicate cases.

### 18.2 Mandatory acceptance criteria

| ID | Criterion |
|---|---|
| AST-AT-001 | Knowledge answers cite an approved source and do not convert provisional rules into confirmed facts. |
| AST-AT-002 | A user cannot retrieve a record outside their authorized scope through chat, citations, errors or relationship traversal. |
| AST-AT-003 | Current status and assignment are verified from SharePoint when the answer is materially time-sensitive. |
| AST-AT-004 | Every write requires a preview and explicit confirmation. |
| AST-AT-005 | Replayed write requests do not create duplicate business effects. |
| AST-AT-006 | A stale item version causes a safe conflict response and refresh instruction. |
| AST-AT-007 | Prompt content cannot cause an unregistered tool or unauthorized argument to execute. |
| AST-AT-008 | The audit record connects actor, intent, sources, policy decision, action and outcome. |
| AST-AT-009 | The assistant clearly distinguishes no results, denied access, stale data and source failure. |
| AST-AT-010 | Keyboard-only and screen-reader users can complete all MVP chat interactions. |

Production release SHALL require an approved evaluation threshold by risk class, with zero tolerated authorization or unauthorized-action failures.

## 19. Phased implementation

### Phase 0 — Discovery and source contract

- Inventory SharePoint sites, lists, libraries, content types, columns and permissions.
- Confirm authoritative identifiers and relationship mappings.
- Confirm roles, segregation rules and supported user population.
- Approve knowledge sources, classifications and ownership.
- Establish baseline evaluation questions and representative sanitized records.

**Exit:** Signed source mapping, permission matrix, MVP intent list and acceptance baseline.

### Phase 1 — Knowledge assistant

- Build SPFx chat shell and Entra authentication.
- Ingest the approved SCARB specification pack.
- Implement grounded answers, citations and feedback capture.
- Run knowledge, role and prompt-injection evaluations.

**Exit:** Business users can obtain reliable process guidance without live-record access.

### Phase 2 — Read-only operational assistant

- Implement SharePoint read connector and policy service.
- Add current record, work queue, relationship and status tools.
- Build initial relationship projection and synchronization worker.
- Add freshness, reconciliation and operational observability.

**Exit:** Authorized users can safely retrieve and understand current SCARB work.

### Phase 3 — Insight assistant

- Implement deterministic metrics and management views.
- Validate time-in-state, overdue, workload and missing-evidence calculations.
- Add traceable natural-language explanations.

**Exit:** Approved personas can obtain validated operational insights.

### Phase 4 — Controlled action assistant

- Enable low-risk typed write tools.
- Add confirmations, reauthorization, validation, concurrency and idempotency.
- Complete end-to-end security, audit, failure and accessibility testing.

**Exit:** Pilot users can complete approved actions through chat with full governance.

### Phase 5 — Expansion and SCARB-native transition

- Evaluate higher-impact actions separately.
- Add proactive summaries where approved.
- Replace SharePoint connectors with native SCARB APIs as the new application becomes authoritative.

## 20. Delivery workstreams

| Workstream | Primary outputs |
|---|---|
| Functional discovery | Intent catalog, role matrix, exception paths and success measures |
| SharePoint analysis | Source inventory, field mapping, relationships and permission behavior |
| Knowledge engineering | Chunking, metadata, glossary, conflict policy and evaluation set |
| Assistant engineering | Orchestration, retrieval, tool registry and response contracts |
| Integration engineering | Graph/SharePoint connectors, sync worker and reconciliation |
| SPFx/UX | Embedded chat, cards, confirmations, context and accessibility |
| Security | Threat model, authorization, classification, audit and red-team tests |
| Data/analytics | Relationship projection, deterministic insights and quality checks |
| QA/evaluation | Automated tests, assistant evals, load/resilience and UAT evidence |
| Operations | Deployment, monitoring, subscription renewal, runbooks and support |

## 21. Risks and controls

| Risk | Control |
|---|---|
| Stale graph produces misleading answer | Display freshness and live-verify material facts |
| SharePoint notification is delayed or missed | Scheduled delta and periodic reconciliation |
| Model attempts unauthorized action | Allowlisted typed tools plus server-side policy |
| User confirms after record changes | Revalidate version, state and permission after confirmation |
| Duplicate retry performs action twice | Idempotency key and authoritative action ledger |
| Sensitive data leaks through retrieval | Field-level projection, scoped queries and security trimming |
| Prompt injection in document/comment | Treat content as untrusted data and isolate tool instructions |
| Ambiguous person or record identity | Require stable identifier or present a disambiguation choice |
| Knowledge conflicts with current configuration | Source precedence, version metadata and conflict escalation |
| SharePoint coupling blocks future migration | Connector boundary and canonical SCARB contracts |

## 22. Readiness assessment

| Category | Status | Basis |
|---|---|---|
| Business outcome | Provisional | Direction is clear; baselines and targets need approval |
| Personas and roles | Provisional | Role model exists; SharePoint-to-SCARB mapping needs validation |
| Process knowledge | Ready for prototype | Existing SCARB specifications provide substantial coverage |
| Live data ownership | Provisional | SharePoint authority and exact sources need confirmation |
| Relationship model | Provisional | Conceptual graph defined; source lookups need mapping |
| Identity/security | Provisional | Entra assumed; permissions and tenant constraints need validation |
| Deployment | Provisional | Azure/App Service direction known; network details unresolved |
| Action automation | Blocked for production | Action list, policies and UAT approval not yet completed |
| Read-only prototype | Ready after source access | Can begin once approved sources and identity access are available |

Overall readiness is **Provisional** for a read-only pilot and **Blocked** for production write actions until the authorization, source mapping, confirmation and acceptance gates are approved.

## 23. Required next decisions

1. Confirm the SharePoint tenant, site collections, lists and libraries in SCARB scope.
2. Identify the current system of record for each SCARB entity.
3. Approve the SharePoint-to-canonical entity mapping and stable identifiers.
4. Confirm Entra application registration, delegated/application permissions and network constraints.
5. Approve the authoritative SCARB role source and record-level access rules.
6. Select the MVP personas, top 25 questions and first three permitted actions.
7. Approve data classification, conversation retention and audit retention.
8. Approve freshness targets and live-verification rules.
9. Confirm the model provider and hosting/security boundary.
10. Approve the pilot success measures and evaluation thresholds.

## 24. Definition of done

The SCARB SharePoint Assistant MVP is done only when:

- the approved SPFx experience is deployed to the pilot SharePoint environment;
- authenticated users receive role- and record-appropriate answers;
- knowledge responses are cited and operational responses show freshness;
- the approved SharePoint sources synchronize and reconcile successfully;
- relationship queries are traceable to source records;
- every enabled write is typed, confirmed, reauthorized, validated, concurrency-safe, idempotent and audited;
- security, privacy, accessibility, reliability and assistant evaluations pass their approved thresholds;
- business owners complete scenario-based UAT;
- operating, incident, access-review, synchronization-repair and rollback runbooks are approved;
- unresolved assumptions are either closed or explicitly accepted for the pilot.
