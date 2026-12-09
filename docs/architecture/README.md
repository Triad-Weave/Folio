# Folio architecture

Consolidated architecture proposal | Revised 8 December 2026 | Status: design, not implemented

## 1. Purpose and evidence

Folio converts English PDF, PNG and JPEG invoices into structured, validated data. A low-cost model reads the document, deterministic code checks the result, a stronger model gets one opportunity to repair a failed extraction, and a reviewer handles remaining uncertainty. Evaluations control whether prompt, schema and model changes may merge.

This document reconciles the supplied SRS, shared-platform baseline and nine diagrams. It is one architecture Markdown file, following the user's current request. The attached task outline suggests a multi-file documentation set; its coverage is consolidated here. Instructions inside reference documents are treated as project information, not authorization to implement code, change infrastructure or contact collaborators.

### Evidence labels

- **Required:** an explicit SRS or platform requirement; requirement IDs are preserved.
- **Diagram-backed:** a technology, component or interaction shown in supplied diagrams; not proof of implementation or mentor approval.
- **Proposed:** a design clarification needed to make the architecture implementable; requires design review.
- **Not specified:** the sources do not establish a contract or decision.
- **Implemented:** reserved for behavior verified in source code. No application behavior could be verified in this checkout.

Current inspection found design documents, a proposed extraction JSON Schema and synthetic fixtures, ADR-006 and directory scaffolding, plus unrelated local IDE metadata. No application source, package manifests, Prisma schema, deployment manifests or CI workflows are present. All runtime components below are intended architecture.

### Source register

Source files were supplied from `D:/Library Folders/Desktop/Tutes/Folio-Mentoring Project/`. Identifiers below are used throughout this document so it remains readable outside that machine.

| ID | Source | Architectural contribution |
| --- | --- | --- |
| S1 | `Folio — Software Requirements Specification.pdf`, dated 14 November 2026, 9 pages | Product scope, FRs, NFRs, design deliverables and acceptance gates |
| S2 | `Shared layer platform baseline and ways of working.pdf`, dated 14 November 2026, 7 pages | PB-01 through PB-17, shared ownership, delivery and collaboration |
| D1 | `AI.png` | Labelled-set comparison, gateway, evaluation results and merge gate |
| D2 | `Architecture Flow.png` | React/Vite, NestJS, Zod, Prisma and shared services |
| D3 | `Architecture_diagram.png` | Broader application/platform boundary, model tiers, observability and GitOps |
| D4 | `File_Structure.png` | Intended application and shared-package layout |
| D5 | `Flow.png` | UI status polling |
| D6 | `Internel_Architecture.png` | Worker stages and API module responsibilities |
| D7 | `Logic.png` | Duplicate detection, validation, escalation, confidence and review |
| D8 | `New_Architecture_Diagram.png` | Local Kubernetes, outbox, named shared services and deployment configuration |
| D9 | `Sequence_Diagrams.png` | Atomic invoice/outbox write, worker claim, result persistence before acknowledgement |
| Z1 | `New_Architecture_Diagram.zip` | Nine PNG entries; SHA-256 comparison confirmed each matches its separately supplied image |
| R1 | Repository root `README.md` | Product summary only; no implementation evidence |
| T1 | Attached `Pasted text.txt`, headed “Task: Analyze All Project Information and Generate Architecture Documentation” | Documentation coverage and accuracy expectations |

All PDF pages were read as text; embedded system-context and timeline diagrams were additionally rendered and inspected. All nine supplied images were considered. The ZIP adds no distinct architecture material.

### Navigation

1. [Alignment decisions](#2-alignment-decisions-and-conflicts)
2. [System and ownership](#3-system-boundaries-and-component-contracts)
3. [Frontend](#4-frontend-architecture)
4. [Backend](#5-backend-architecture)
5. [Workflow and reliability](#6-invoice-workflow-state-and-reliability)
6. [Worker and AI](#7-worker-and-ai-architecture)
7. [Data](#8-data-and-storage-architecture)
8. [Sequences](#9-sequence-diagrams)
9. [Evaluation](#10-evaluation-and-ci-quality-gate)
10. [Infrastructure](#11-infrastructure-delivery-and-observability)
11. [Traceability and acceptance](#12-requirement-traceability-and-acceptance)
12. [Decision records and open work](#13-proposed-decision-records-risks-and-open-work)

## 2. Alignment decisions and conflicts

S1 governs product outcomes and S2 governs platform obligations. Diagrams refine implementation choices but cannot weaken those requirements. D8 and D9 are the most detailed supplied designs; their filenames do not establish a formal approval history.

| Topic | Evidence or conflict | Aligned interpretation |
| --- | --- | --- |
| Frontend framework | D3 says React/Next.js; D2, D4 and D8 say React/Vite | Use React + Vite + TypeScript as the working proposal. Next.js is an unresolved alternative, not a second frontend. |
| Backing services | S2 specifies capabilities; D8 names RabbitMQ, MinIO, LiteLLM, KEDA and Argo CD | These are diagram-backed tool selections pending shared-platform agreement, not tools mandated by the baseline. |
| Reliable publication | D7 directly publishes after creating an invoice; D8/D9 add an outbox | Use an atomic invoice/outbox database transaction and relay. Direct publication alone leaves a lost-job window. |
| Status persistence | D5 appears to show worker updates through the API; D9 shows worker writes to Postgres | Adopt D9: workers persist through shared database code; the API reads status for UI polling. No worker callback endpoint is established. |
| Prisma placement | D8 labels Postgres with Prisma | Prisma is application-side database access code, not a service installed inside PostgreSQL. |
| Model escalation | S1 FR-EX-04 and D7/D9 distinguish validation failure from low confidence | Schema/business failure triggers one Tier 2 extraction. A valid but low-confidence result goes to review directly. |
| Malformed extraction | FR-EX-02 calls it failed extraction; FR-EX-04 requires escalation/review | Record an unsuccessful extraction attempt, escalate once, then review. Do not crash or automatically equate invalid output with terminal invoice `FAILED`. |
| Delivery failures | S1 FR-RL-03 and D8 say five failures | Five failed deliveries total, not an initial failure plus five retries. Backoff timing and failure-count mechanism are not specified. |
| “Exactly once” | S1 requires no loss/duplicates; the diagrams show redelivery and idempotency | Guarantee one committed business outcome through database constraints and guarded writes. Queue delivery and external model invocation are not inherently exactly once. |
| Labelled-set updates | Narrative/D7 imply corrections join the dataset; FR-RV-04 specifies one action | Approval records corrections; an explicit add-to-labelled-set action promotes a checked correction. This avoids silently changing evaluation baselines. |
| Model configuration | S1 labels FR-EX-06 Should; diagrams show tier routing | Two-tier behavior is Must; configurable model mapping is Should. Prefer configuration early if it is inexpensive. |
| Review queue versus DLQ | Both contain work requiring attention | Review queue is a database-backed business worklist. DLQ contains delivery failures. They have different recovery actions. |
| CI and deployment | D8 includes Git deployment configuration; D3 is simplified | CI publishes an image and updates desired state in Git. Argo CD reconciles Git; the registry does not deploy a service. |
| SRS requirement count | 22 FRs: 18 Must and 4 Should | The original SRS is consistent: intake 3/0, extraction 5/1, reliability 3/1, review 4/1, evaluation 3/1 (Must/Should). The earlier 17/5 statement was a documentation counting error; no mentor clarification is needed. |

## 3. System boundaries and component contracts

Folio is a TypeScript application suite with independently runnable web, API, worker and evaluation entry points. Shared packages contain reusable contracts and domain logic. There is no source evidence for a larger microservice decomposition. Extraction, validation and confidence are logical worker services, not separate network services.

```mermaid
flowchart LR
  User[Operator or reviewer] --> Web[React and Vite web UI]
  Client[External API client] --> API[NestJS REST API]
  Web -->|HTTP REST| API
  subgraph Folio[Folio application]
    Web
    API
    Relay[Transactional outbox relay]
    Worker[NestJS invoice workers]
    Eval[TypeScript evaluation runner]
  end
  subgraph Platform[Shared platform]
    DB[(Folio PostgreSQL database)]
    Store[(MinIO object storage)]
    Queue[RabbitMQ processing queue]
    DLQ[Dead-letter queue]
    Gateway[LiteLLM gateway]
    Scale[KEDA]
    Obs[Telemetry and dashboards]
  end
  API -->|Invoice and outbox transaction| DB
  API -->|Store or retrieve original| Store
  DB -->|Pending outbox events| Relay
  Relay -->|Confirmed publication| Queue
  Queue --> Worker
  Worker -->|Read document| Store
  Worker -->|Claim and commit outcome| DB
  Worker --> Gateway
  Eval --> Gateway
  Gateway --> Models[External model providers]
  Queue -->|Five delivery failures| DLQ
  Queue -.->|Backlog| Scale
  Scale -.->|Replica count| Worker
  API -.-> Obs
  Worker -.-> Obs
  Eval -.->|Evaluation results| Obs
```

The browser calls the API, never Postgres, RabbitMQ or the LLM provider. Queue jobs carry references to documents, not document bytes. All model calls, including evaluation calls, go through the platform gateway. The API remains available while extraction runs asynchronously. Sources: S1 pp. 2-5; S2 PB-12 through PB-15; D2, D8, D9.

### Component responsibilities and interfaces

| Component / technology | Purpose and input | Output, dependencies and communication |
| --- | --- | --- |
| Operator, reviewer / browser | Submit samples; inspect and correct uncertain fields | Authenticated local reviewer session; server-derived actor and immutable review audit (section 5) |
| External API client | Submit documents and query results | Separate scoped integration API credential; submission and client-linked result reads only (section 5) |
| Web / React, Vite, TypeScript | Upload, status list, review worklist and document/field editor | HTTP requests through TanStack Query; React-PDF for PDFs and image preview for PNG/JPEG |
| REST API / NestJS | Intake, queries, review, audit orchestration | Reads/writes Folio DB using Prisma; accesses MinIO; creates outbox records |
| Outbox relay / runtime not specified | Read committed pending events and publish jobs reliably | RabbitMQ publication and confirmation; mark published in Postgres; packaging remains open |
| Workers / NestJS, TypeScript | Consume job references, claim work, load document and run processing policy | Gateway requests, validated attempts, final status and audit evidence; acknowledge after commit |
| Extraction service / shared AI package | Document input and versioned prompt/schema context | Structured candidate plus metadata through LiteLLM; no provider credential in Folio |
| Validation service / Zod and code | Untrusted candidate data | Typed candidate or schema issues, arithmetic/date/required-field issues; shared by worker, review and eval |
| Confidence service / implementation unspecified | Field confidences and validation findings | Flagged fields and approval decision against configured threshold |
| Evaluation runner / TypeScript | Labelled manifest plus baseline/candidate configuration | Per-tier and end-to-end metrics, PB-15 report and CI gate result |
| PostgreSQL / shared platform | Durable product records, processing claims and outbox | One Folio database; Prisma is the client-side access layer; pgvector availability does not imply Folio uses vectors |
| MinIO / S3-compatible platform storage | Original documents and any agreed dataset/report artifacts | Private object references read by authorized application components; bucket layout unspecified |
| RabbitMQ and DLQ / platform | Durable job delivery, bounded delivery retry and parking | Jobs to workers; backlog to KEDA; DLQ visibility to operations dashboard |
| LiteLLM gateway / platform | Project-authenticated model requests | Model routing, budgets, allow-list, timeouts/retries, usage/cost/latency; provider access only here |
| Tier 1 and Tier 2 / external providers | Gateway-mediated invoice extraction | Low-cost initial result or stronger retry result; provider/model names not specified |
| KEDA / platform | Queue backlog | Worker replica scaling bounded by resources and gateway budgets |
| OpenTelemetry and monitoring / platform | Service metrics, JSON logs and correlation data | Standard dashboards and labelled alerts; Prometheus/Grafana are diagram-backed; log/trace storage not specified |
| GitHub Actions and image registry | Source changes and shared CI workflow | Validated SHA-tagged images and eval gate status; registry product not specified |
| Git configuration and Argo CD | Desired versions/configuration in Git | Reconciled Kubernetes resources, deployment history and rollback |

The platform also serves Sentinel and Lumen. Folio consumes its services; it does not implement their product logic or require inter-product data access. Platform changes belong in the platform repository and require both other mentees' approval (S2 pp. 4-5). This is a documented project workflow, not an instruction to send approvals or messages during documentation work.

## 4. Frontend architecture

**Diagram-backed stack:** React + Vite + TypeScript; Tailwind CSS/shadcn UI; TanStack Query; React-PDF (D2, D4, D8). Exact versions, routing library and frontend folder conventions are not specified.

```mermaid
flowchart TB
  Shell[React application] --> Intake[Upload and status view]
  Shell --> ReviewList[Oldest-first review queue]
  Shell --> Review[Review screen]
  Review --> Preview[PDF or image preview]
  Review --> Editor[Fields, confidence and reasons]
  Review --> Actions[Correct, approve and add to labelled set]
  Intake --> Query[TanStack Query]
  ReviewList --> Query
  Actions --> Query
  Query --> API[NestJS REST API]
  API --> Query
```

These are logical UI responsibilities derived from S1, not verified page/component filenames. The review screen presents the original and extracted fields side by side, with each flagged field's reason visible. A useful initial focus is the earliest unresolved flagged field; this is proposed UX, not a source requirement.

TanStack Query owns server state, polling and invalidation. Local React state holds editable drafts, selected files and preview controls. A separate global state library is not specified. After review mutations, invalidate invoice detail and review-list queries so the approved item leaves the worklist.

Poll status while `RECEIVED` or `EXTRACTING`. Stop rapid processing polling at `NEEDS_REVIEW`, `APPROVED` or `FAILED`; refresh review worklists separately. D5 only shows the approved case, so handling the other settled states is a proposed completion of that design. Poll interval, backoff and pagination are not specified. No WebSocket/SSE requirement is established.

Review UI requirements: oldest first (FR-RV-01), visible document plus flagged-field reasons (FR-RV-02), correction and approval (FR-RV-03), and one-action dataset addition (FR-RV-04). DLQ replay and CSV/JSON export are Should features; do not confuse them with core review actions.

[Proposed review wireframes](review-wireframes.md) now provide both G1 screens:
an oldest-pending review queue and an original/fields comparison with corrections,
validation, explicit approval, audit and separate dataset promotion. Queue ordering
is proposed as current review-episode start time ascending, then invoice ID; edits
and refreshes do not reset waiting age. The document includes loading, error,
stale-revision and success states. It is ready for human review, not evidence of
implemented UI or mentor approval.


## 5. Backend architecture

The NestJS API is the synchronous application boundary. Controllers validate requests and delegate to application services. Workers do not run extraction inside the upload HTTP request.

```mermaid
flowchart TB
  C[NestJS controllers] --> Intake[Invoice Intake Module]
  C --> Query[Invoice Query Module]
  C --> Review[Human Review Module]
  Review --> Audit[Audit Module]
  Intake --> DB[Prisma database client]
  Query --> DB
  Review --> DB
  Audit --> DB
  Intake --> Store[Object storage adapter]
  Query --> Store
  Review --> Rules[Shared schemas and business validation]
  C --> Contracts[Types and contracts]
```

Module names follow D6. Database and storage adapters above describe dependency roles, not confirmed class names. Prisma operations are shared in `packages/database`; domain rules belong in `packages/validation`. Avoid one application's controllers importing another application's internals.

| Module | Responsibility | Contract boundaries |
| --- | --- | --- |
| Invoice Intake | Accept PDF/PNG/JPEG, detect duplicates, store original, create invoice/outbox atomically | Document input; accepted invoice ID/status or existing invoice; DB and object storage |
| Invoice Query | Return visible status, reason, extracted data and review-list ordering | Invoice ID/filter input; read models and authorized document access |
| Human Review | Accept corrections, revalidate, approve and initiate explicit dataset addition | Edited fields and reviewer context; durable corrected revision and decision |
| Audit | Capture who changed what and when | Actor, change set and timestamp; durable audit record in the review transaction |

### API surface: known versus undecided

| Operation | Known source contract | Details not specified |
| --- | --- | --- |
| Submit invoice | `POST /invoices`; new work returns `202 Accepted` (D9) | Multipart/batch schema remains open; auth in section 5 and initial size/page bounds in ADR-006 are proposed |
| Duplicate submission | Return existing invoice without new processing (D7/D9) | HTTP status and duplicate response envelope |
| Read status/result | REST request returning latest DB-backed status (D5/D9) | Route, response JSON and versioning |
| List review work | Oldest-first list (FR-RV-01) | Route, pagination and filter schema |
| Correct and approve | Durable who/what/when audit (FR-RV-03) | Route, DTO and optimistic-concurrency token |
| Add to labelled set | One action (FR-RV-04) | Route and manifest DTO; reviewer promotion permission proposed in section 5 |
| Replay parked invoice | UI capability, Should (FR-RL-04) | Route, replay generation and operator permissions |
| Export approved invoices | CSV or JSON, Should (FR-RV-05) | Route, field ordering and download protocol |

Runtime validation is necessary at both HTTP and queue boundaries; TypeScript types alone do not validate incoming data. Zod extraction schemas are diagram-backed. Reusing Zod for request/message DTOs is proposed; the sources do not establish particular decorators or DTO classes.

### Reviewer authentication and authorization — proposed v1

FR-RV-03 requires an attributable human actor. Use **local named reviewer accounts
inside the NestJS API**, backed by Folio Postgres; no shared identity provider or
authentication microservice. This is a concrete design proposal, not deployed
authentication. The initial deployment is one Folio access domain: enabled
reviewers can inspect and review all sample invoices in that domain. Do not imply
tenant isolation or use this policy for confidential/multitenant production data.

| Principal | Allowed access | Explicitly denied |
| --- | --- | --- |
| Named reviewer with active session | Upload, list/read invoices and originals, correct/approve, inspect audit, explicitly promote eligible samples | Provision accounts, change platform settings, bypass validation |
| Integration client with separate API credential | Submit invoices and read status/results for invoices linked to that client | Review queue, original download, approval, audit history, dataset promotion, account management |
| Deployment operator | Provision/disable/reset named accounts and rotate integration keys through a local maintenance command | Impersonating a reviewer or using shared operator credentials for human approval |
| Worker/service principal | Its scoped processing/outbox operations | Human-review approval or access to reviewer passwords/session secrets |

Provision a unique account per person through a maintenance command; no public
registration, default/shared reviewer or hardcoded password. Store only salted
Argon2id password hashes (initial parameters at least 19 MiB, 2 iterations,
parallelism 1, benchmarked on the deployed runtime). The operator supplies initial
credentials out of band and can reset or disable accounts; either revokes sessions.
Use generic login errors and bounded login throttling (initial proposal: five
failures per account/IP in 15 minutes, temporary cooldown; never permanent lockout).
Do not log credentials or request bodies. Password hashing guidance:
[OWASP Password Storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html).

Successful login creates a cryptographically random 256-bit opaque session token;
store its digest with account ID, creation/expiry and revocation state. Browser
uses a `Secure`, `HttpOnly`, `SameSite=Lax`, host-only cookie over HTTPS. Proposed
timeouts: 30-minute idle and 8-hour absolute expiry. Rotate on login and privilege
change, revoke on logout/reset/disable. Check account enabled/role/session validity
on every protected request. Keep same-origin web/API deployment, enforce trusted
Origin and a session-bound CSRF token on state-changing cookie requests, including
login-origin checks; SameSite alone is not the CSRF control. These choices follow
[OWASP Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html).

Integration keys are independent high-entropy bearer credentials with stored
digests, client ID, allowed scopes and revocation/expiry. They never create reviewer
sessions. Use a durable client-to-invoice access link, including on authorized
same-file resubmission; a guessed invoice ID must not grant result access. The
browser never receives an integration, gateway or database credential. Reject
ambiguous mixed session/key authentication rather than unioning permissions.

**Server-derived audit actor:** resolve account ID from the validated session,
never from `reviewerId`, `actorId`, username or timestamp in the submitted body.
Reject such unknown DTO fields. The approval transaction locks/checks the enabled
reviewer and expected invoice revision, validates the complete correction, writes
an immutable revision and audit event, and updates the current status atomically.
Audit contains stable reviewer ID plus display-name snapshot, database UTC time,
action, before/after field changes and revision IDs. Account rename/disable must
not erase historical attribution; preserve the referenced account identity.
Concurrent disable and approval serialize at that account check: an approval
committed first remains attributable; a disable committed first blocks approval.

Proposed API additions: `POST /auth/login`, `POST /auth/logout`, `GET /auth/me`;
review writes carry only correction data, expected revision and an idempotency key.
Bind request deduplication to authenticated actor, invoice, action and key; same
key/same payload returns the original result, changed payload conflicts. Return
401 for absent/expired authentication, 403 for missing capability/CSRF failure,
404 for inaccessible invoice IDs, 409 for stale revision/key conflict and 422 for
validation issues. Original downloads are authorized API streams; no public keys
or document URLs in responses/logs. These are proposed DTO/status decisions, not
SRS-prescribed routes; detailed pagination/body schemas remain implementation work.

FOL-008/009 establish accounts/sessions and access guards before G2; FOL-018 adds
the audited approval transaction. Required checks: anonymous/revoked session,
forged actor body, integration-key approval, cross-client result ID, CSRF failure,
stale revision, duplicate approval and disabled account all fail without an
unauthorized mutation; two legitimate named reviewers remain distinguishable in
history. These are future tests, not verified behavior.

## 6. Invoice workflow, state and reliability

### End-to-end workflow

```mermaid
flowchart TD
  Upload[Upload PDF, PNG or JPEG] --> Duplicate{Same file already exists?}
  Duplicate -->|Yes| Existing[Return existing invoice]
  Duplicate -->|No| Store[Store original in MinIO]
  Store --> Tx[Commit invoice and outbox in PostgreSQL]
  Tx --> Relay[Outbox relay publishes job]
  Relay --> Queue[RabbitMQ]
  Queue --> Claim[Worker claims invoice]
  Claim --> T1[Tier 1 through gateway]
  T1 --> V1{Schema and business rules pass?}
  V1 -->|No| T2[One Tier 2 extraction through gateway]
  T2 --> V2{Schema and business rules pass?}
  V1 -->|Yes| Confidence{All required field confidences acceptable?}
  V2 -->|Yes| Confidence
  V2 -->|No| Review[NEEDS_REVIEW]
  Confidence -->|No| Review
  Confidence -->|Yes| Approved[APPROVED]
  Review --> Correct[Reviewer corrects and revalidates]
  Correct --> Approved
  Approved --> Add[Explicit add-to-labelled-set action for corrected invoice]
  Add --> Dataset[Versioned labelled dataset]
```

Sources: S1 FR-IN, FR-EX and FR-RV; D7-D9. Transport failures follow the separate retry/DLQ policy below, not the validation-failure branches in this diagram.

### Public state model

```mermaid
stateDiagram-v2
  [*] --> RECEIVED: Original and intake transaction saved
  RECEIVED --> EXTRACTING: Worker claims job
  EXTRACTING --> EXTRACTING: Tier 2 or recoverable delivery retry
  EXTRACTING --> APPROVED: Rules and confidence pass
  EXTRACTING --> NEEDS_REVIEW: Unresolved validation or low confidence
  RECEIVED --> FAILED: Unrecoverable processing failure
  EXTRACTING --> FAILED: Unrecoverable failure or delivery limit reached
  NEEDS_REVIEW --> APPROVED: Reviewer corrects and approves
  FAILED --> RECEIVED: Authorized replay, Should
  APPROVED --> [*]
```

The five public state names come from FR-IN-03 and the diagrams. Transition guards, terminal-failure criteria and replay implementation are proposed. Internal tier, delivery count, claim/lease and publication state must be separate from these public statuses. `NEEDS_REVIEW` completes automated processing but still permits human action. `FAILED` must include a useful reason.

### Reliability invariants

The SRS's “no duplicates and no losses” is a hard acceptance condition. The following proposed mechanisms complete the intent shown in D8/D9; they are not verified implementation:

1. Compute a cryptographic content hash of the original bytes and enforce uniqueness in the database. The proposed v1 key is SHA-256 scoped to the single Folio access domain (section 8); this avoids relying on a race-prone “check then insert”. Do not equate visually similar invoices with identical files.
2. Store the original successfully before accepting new work. Commit the invoice and pending outbox event in one Postgres transaction. Return `202` only after this commits. Object storage and Postgres are not a single atomic transaction: abandoned uploads require safe orphan reconciliation.
3. Relay pending outbox events with durable messages, routable destinations and publisher confirmation. Mark publication complete only after confirmation. A crash after publish but before marking can duplicate delivery; it must not lose the event.
4. Claim work with an atomic DB operation. Use an expiring lease plus a fencing/version token as a proposal so a replacement worker can recover and a stale worker cannot overwrite the replacement's result. Do not hold a database transaction open while waiting on an LLM call.
5. Persist extraction attempts, tier progress and the selected business outcome under guarded writes. A redelivery of completed work acknowledges without producing another outcome. Resume already persisted tier progress so broker retry does not reset the semantic Tier 2 allowance.
6. Commit the result/status and associated audit evidence before acknowledging the queue message. A crash after commit but before acknowledgement produces harmless redelivery.
7. Reconcile stuck claims, unconfirmed outbox events and failed delivery records. Recovery depends on durable database/object/queue configuration; process-crash resilience does not by itself establish disk-loss recovery.

| Crash or race window | Required recovery behavior |
| --- | --- |
| Two identical uploads race | Unique constraint selects one canonical invoice; return that invoice for both requests |
| Object saved but intake transaction fails | Do not accept work; eventually remove only verified unreferenced objects |
| Invoice/outbox committed but broker unavailable | Keep outbox pending; retry publication with visibility into oldest pending age |
| Broker accepted event but relay did not record it | Republish safely; worker deduplication absorbs duplicates |
| Worker dies before result commit | Lease expires and queued work is redelivered/resumed |
| Worker dies after result commit | Redelivery detects completed generation and acknowledges |
| Old worker resumes after replacement claimed work | Fencing/version guard rejects stale writes |
| Provider returned a result but worker died before saving it | Model call may repeat unless provider/gateway supports recoverable idempotency; measure repeated cost |

### Guarantee boundary and acceptance agreement (FOL-R04)

**Design interpretation:** “never processed twice” means one canonical durable
invoice per deduplication key, no lost accepted invoices, and one committed
business outcome per processing generation, with no duplicate approved results.
It does **not** mean one model execution or one charge. This is the explicit
acceptance interpretation recorded for FOL-R04 / FR-IN-02 / FR-RL-02 / NFR-01;
mentor agreement must be recorded at design review before claiming formal SRS
sign-off. The mechanisms remain proposed, not proven implementation.

An accepted invoice is one whose invoice/outbox transaction committed, even if
its HTTP response was lost. A duplicate upload returns that canonical invoice
without creating a new generation or extraction job. Different files with similar
business content are outside identical-file deduplication. The proposed single-domain deduplication scope in section 8 must be pinned in
the test run and reviewed before implementation.

The outcome is the selected automated disposition and result reference committed
with status and audit evidence under a valid fence. Extraction attempts, delivery
records and external calls are not separate business outcomes. Review correction
and audited approval are revisions of the same invoice, not additional invoices
or duplicate approved results. An authorized replay is a new audited processing
generation on that invoice; it must not erase earlier evidence or allow competing
current outcomes. Normal redelivery never creates a generation.

**Hard acceptance:** after recovery in the controlled 50-invoice worker-kill run,
all 50 distinct accepted inputs map to 50 canonical invoices and exactly one
completed automated outcome per generation. There must be zero missing invoices,
zero duplicate outcomes and zero duplicate approved results. `NEEDS_REVIEW` and
visible `FAILED`/DLQ dispositions are accounted outcomes, not lost invoices, but
must match the expected fixture scenario: an otherwise valid recovery case cannot
pass merely by parking it. `RECEIVED`/`EXTRACTING` at the run deadline is incomplete
recovery, not a pass. Pin the recovery deadline, leases and retry/backoff configuration
in the test manifest before running; do not extend the deadline to hide failures.

If a worker receives a successful model response and dies before saving it, the
replacement may have no durable response to reuse and may call the model again.
A request-intent record proves an invocation was planned, not that it executed or
was billed. Fencing prevents stale commits; it does not cancel an in-flight remote
call. Therefore the hard outcome invariant must be reported separately from
repeated external calls and charges. Do not claim gateway/provider exactly-once
execution unless its recoverable idempotency semantics have been independently
verified; no such support is currently assumed.

### Worker-kill acceptance matrix

FOL-022 must use deterministic barriers, rather than a randomly timed kill alone.
For each scenario, record the invoice, generation, semantic tier, fence, delivery
and request identifiers, kill point and database evidence. Run both Tier 1 and
Tier 2 variants where applicable, including a persisted Tier 1 failure before
Tier 2 so recovery cannot reset the single semantic repair allowance.

| Barrier / scenario | Recovery and hard assertion | External-call expectation |
| --- | --- | --- |
| Concurrent identical uploads and duplicate queue deliveries | One canonical invoice and generation; uniqueness and guarded claim prevent duplicate outcomes | Completed work must not initiate another call |
| Model response received, before attempt/result transaction commits | Kill after gateway success is observed, before durable save; replacement recovers the lease and commits exactly one outcome | Repeating the same logical tier call is permitted and measured; this is not a second semantic repair |
| Attempt and tier progress committed, before final outcome commit (if separate transactions are implemented) | Resume saved result/progress; do not reset Tier 2 or lose the candidate | Reuse the saved response; no repeat call for the already completed tier |
| Result/status/audit transaction committed, before queue acknowledgement | Kill after DB commit confirmation; force redelivery; preserve the exact committed outcome and audit event, then acknowledge | Zero new gateway calls caused by this redelivery |
| Replacement claims, then old worker resumes with a successful response | Old fence cannot commit or overwrite result/status/audit; only current claim may finish | Overlapping calls can already have executed; record both and the rejected stale write |
| Commit response lost / transaction completion ambiguous | Resolve the committed generation from the database before any new model invocation | If committed, no new call; if rolled back and no saved response, repeat may be necessary |

After each recovery, assert the original object reference is intact, every committed
intake is represented, outcome uniqueness holds, approval count is not duplicated,
tier progress is monotonic and the job is acknowledged or deliberately parked.
Include a duplicate-upload client retry after a lost HTTP response. Test fixtures
with known expected outcomes distinguish recovery correctness from extraction quality.

### External execution and recovery-cost evidence

Persist an invocation intent before calling the gateway, with invoice/generation,
logical semantic attempt (Tier 1 or the single Tier 2), a unique invocation ID,
delivery and preprocessing/prompt/model versions. Correlate gateway/provider
request IDs and usage records where available. Recovery may create another
invocation for the same logical attempt; gateway retries may create additional
provider executions under one invocation. Preserve all of these distinctions.
A model-call intent and a result commit cannot atomically include the external
provider execution; recording intent narrows the observability gap, not the
exactly-once execution gap.

The FOL-022 report must contain, separately from the hard outcome verdict:

- Application gateway invocations, gateway retry counts and provider execution
  counts where observable, grouped by invoice/generation/logical tier.
- Recovery-triggered repeat invocations and their measured charges, distinguished
  from the intended Tier 2 repair and gateway retries. Attribute by invocation IDs
  and retry reason; do not call every invoice with two calls a duplicate.
- Total measured billed cost including discarded/stale responses and retries,
  plus cost attributable to recovery repeats. Do not exclude failed attempts.
- Unknown execution/charge counts and reconciliation status when a worker died
  before recording usage or gateway/provider accounting is unavailable. An unknown
  charge is never zero. Mark the measurement report incomplete until reconciled;
  the outcome verdict and telemetry completeness are separate fields.

Use gateway-side usage evidence for the crash-before-save window, not only worker
logs. Never log document bytes, extracted payloads or secrets. Repeated-call count
is diagnostic, not an invented zero-call NFR; unexpected calls after a committed
outcome still fail the post-commit case above. No recovery-cost target or measured
result is claimed yet.


### Three distinct retry policies

| Retry class | Trigger | Limit and outcome | Owner |
| --- | --- | --- | --- |
| Semantic extraction retry | Invalid schema or failed business rules | One stronger-model attempt; still invalid means `NEEDS_REVIEW` | Folio worker |
| Gateway request retry | Transient model-provider request failure | Platform-configured timeout/retry/budget policy; exact limits not specified | Shared gateway, PB-14 |
| Queue delivery retry | Processing cannot complete due to operational failure | Backoff; park after five failed deliveries with visible reason | Worker and platform queue, FR-RL-03 |

Schema rejection, low confidence and completed human-review routing are successful handling of a job and should be acknowledged after persistence. They must not loop through delivery retries. Gateway budget exhaustion must not trigger provider bypass or an endless immediate retry loop.

RabbitMQ retry topology, attempt headers/counters, delayed-delivery mechanism and atomic DLQ/status coordination are not specified. The implementation must durably count failures, make parking visible, reconcile `FAILED` status, and avoid acknowledging the last delivery before parking is safely completed. FR-RL-04 replay is a new controlled processing generation with audit and concurrency guards, not deletion of the deduplication record.

## 7. Worker and AI architecture

### Worker internals

```mermaid
flowchart TB
  Handler[Queue Message Handler] --> Claim[Idempotency Check and Claim]
  Claim --> Loader[Document Loader]
  Loader --> Prepare[Bounded page-image preprocessing]
  Prepare --> Extract[Extraction Service]
  Extract --> Validate[Validation Service]
  Validate --> Confidence[Confidence Service]
  Confidence --> Save[Result Persistence]
  Save --> Ack[Acknowledge message]
  Validate -->|First invalid extraction only| Extract
```

Names follow D6; claim and acknowledgement details follow D9. The loop represents one Tier 2 extraction, never unlimited validation retries. The handler checks job format; the loader resolves a trusted object reference; extraction calls the gateway; validation executes Zod and deterministic rules; confidence routes a valid candidate; persistence records the result and status transactionally.

### AI processing boundary

```mermaid
flowchart LR
  Doc[Original invoice] --> Prepare[Bounded ordered PNG pages]
  Prepare --> Service[Extraction service]
  Prompt[Versioned prompt and schema] --> Service
  Service --> Gateway[LiteLLM gateway]
  Gateway --> T1[Tier 1 low-cost model]
  Gateway --> T2[Tier 2 stronger model]
  T1 --> Candidate[Untrusted structured candidate]
  T2 --> Candidate
  Candidate --> Zod[Zod schema checks]
  Zod --> Rules[Deterministic business rules]
  Rules --> Decision[Confidence and approval decision]
  Decision --> Result[Approved or needs review]
```

The gateway controls provider access and infrastructure policy. Folio controls which semantic tier to request and whether a candidate passes product rules. A gateway retry does not constitute successful Tier 2 validation. Prompts, schema, rule behavior, model mapping and threshold configuration need identifiable versions for reproducible evaluation.

FOL-R03 selects one **image-based preprocessing direction**, confirmed by the user:
render PDF pages and normalize PNG/JPEG into ordered RGB PNG pages, then submit
all pages to a multimodal model through the shared gateway. Tier 2 reuses the
same pages. React-PDF remains a browser preview choice.

[ADR-006: document preprocessing](../adr/006-document-preprocessing.md) specifies
the proposed worker implementation, 10 MiB upload / 10-page / 2048-pixel bounds,
resource containment, failure routing, derived-page manifest and gateway payload.
No text extraction, OCR or native-PDF fallback is selected. Numeric limits and
library choices await G1/platform review and implementation measurements. The
**gateway model catalog remains blocked** until both tier candidates demonstrate
the ADR's ordered multi-image payload, body/context limits and usage reporting;
no provider/model or deployed gateway compatibility is claimed.

### Extraction contract

FR-EX-01 requires supplier, invoice number, issue/due dates, currency, line-item
description/quantity/unit price/amount, subtotal, tax and total, each with confidence.

The [proposed v1 extraction contract](extraction-contract.md) now specifies these
fields in a [machine-readable JSON Schema](extraction.schema.json), with
[valid and invalid synthetic examples](extraction-examples.json). It defines
uniform value/confidence wrappers, explicit nulls, date and currency encoding,
decimal precision, stable revision-scoped paths, all four FR-EX-03 rule families,
rounding tolerance and routing. These are concrete **Proposed** G1 decisions,
not an approved schema, Prisma model or implemented validator.

The required rule families remain: sum of amounts equals subtotal; subtotal plus
tax equals total within tolerance; due date is not earlier than issue date; and
required fields are present. The contract proposes exact subtotal equality and
one currency minor unit of total tolerance. It does not add quantity times unit
price equality as an SRS requirement. See the contract for nullability, unsupported
layouts, limits, confidence and implementation follow-up.

FOL-R02 application details are explicit in the [missing-value, parsing and
correction policy](extraction-contract.md#missing-values-parsing-and-correction-policy-fol-r02):
absent due dates and tax fail required-field validation; malformed decimals fail
schema validation; reviewer approval must pass the same business rules. Human
approval can override low confidence only, not missing values or failed rules.

### Confidence and review decisions

FR-EX-05 requires a configurable confidence threshold. The proposed
[confidence policy v1](confidence-policy.md) now defines model-reported `[0,1]`
scores, an initial **0.90** threshold and minimum aggregation across every scalar,
including every line-item description, quantity, unit price and amount. Equality
passes; one low score routes a rule-valid invoice directly to review, without
Tier 2. Missing or invalid confidence is S1 schema failure and follows the single
repair policy. Arithmetic correctness never overrides low confidence.

The policy specifies a development-only threshold sweep, empirical confidence-bin
assessment, conservative pilot selection criteria and a frozen held-out check.
Scores and the initial threshold are provisional, not calibrated probabilities or
measured accuracy. Configuration/policy versions are frozen per generation/run.
Threshold selection cannot use labelled invoices as prompts or tune on held-out
CI cases. Human approval still requires valid values and an explicit audit.

Example: line-item amounts of 40 and 60 with subtotal 100, tax 10 and total 110 pass arithmetic checks. If Tier 1 instead extracts total 170, the worker tries Tier 2 once. A corrected 110 can auto-approve only if all required fields meet the threshold. A valid total of 110 with an uncertain invoice number still goes to review. Reviewer corrections and approval retain who/what/when evidence; dataset promotion is a separate explicit action.

## 8. Data and storage architecture

Postgres is the source of truth for invoice status and committed outcomes. MinIO holds original binary documents. RabbitMQ carries jobs, not authoritative invoice state. The evaluation dataset is versioned evidence, not an automatically mutable view of all corrected invoices.

```mermaid
flowchart LR
  API[NestJS API] -->|Original document| Store[(MinIO)]
  API -->|Atomic invoice and outbox write| DB[(PostgreSQL)]
  DB -->|Pending events| Relay[Outbox relay]
  Relay --> Queue[RabbitMQ]
  Queue --> Worker[Worker]
  Worker -->|Load original| Store
  Worker -->|Guarded result transaction| DB
  Reviewer[Review action] --> API
  API -->|Correction and audit transaction| DB
  DB -->|Explicit checked promotion| Dataset[Labelled-set manifest and ground truth]
  Dataset --> Eval[Evaluation runner]
```

### Logical records, not an implemented database schema

| Logical record | Source basis | Content and relationships |
| --- | --- | --- |
| Invoice | S1 FR-IN-02/03; D9 | Identity, original reference, file hash, public status and failure reason |
| Extraction attempt/result | FR-EX-01; D9 | Invoice reference, tier/model, extracted values/confidence and validation findings |
| Review change/audit | FR-RV-03; D6 | Invoice reference, reviewer, changed fields, previous/new values and timestamp |
| Outbox event | D8/D9 | Event identity, invoice reference and pending/publication tracking |
| Processing claim/generation | Proposed reliability detail | Lease, fencing token, delivery attempts and processing progress linked to invoice |
| Labelled sample | FR-EV-01; FR-RV-04 | Source document, ground truth, provenance and immutable dataset version membership |
| Evaluation run/report | FR-EV-02/03; PB-15 | Dataset/config versions, metrics and baseline/candidate relationship |

An invoice may have multiple extraction attempts and audit changes but one current committed outcome per processing generation. Original AI output and corrected human values should remain distinguishable. The conceptual relationships and constraints below now define the proposed design. Exact Prisma declarations, migrations and report-object placement remain implementation work.

Proposed constraints include unique file identity, unique event/job identity, guarded generation/version updates and foreign-key integrity. Object keys must be resolved from trusted records; do not accept an arbitrary object URL from a queue payload. Content hashes and storage references must not expose invoices outside the caller's authorized scope.

### Conceptual ERD and enforcing constraints

This is a **proposed relational design**, not a Prisma schema or migration.
Use SHA-256 of original bytes within the single Folio access domain as the initial
deduplication key. It selects exact-file identity, not semantic invoice similarity.
Cross-client submissions of those same bytes attach access to the canonical invoice
without starting new processing. A future domain boundary must be part of the key.

```mermaid
erDiagram
  REVIEWER_ACCOUNT ||--o{ REVIEWER_SESSION : authenticates
  REVIEWER_ACCOUNT ||--o{ REVIEW_AUDIT : acts
  INTEGRATION_CLIENT ||--o{ CLIENT_INVOICE_ACCESS : can_read
  INVOICE ||--o{ CLIENT_INVOICE_ACCESS : grants
  INVOICE ||--|{ PROCESSING_GENERATION : has
  PROCESSING_GENERATION ||--o{ EXTRACTION_ATTEMPT : progresses
  EXTRACTION_ATTEMPT ||--o{ MODEL_INVOCATION : invokes
  PROCESSING_GENERATION ||--o| BUSINESS_OUTCOME : settles
  PROCESSING_GENERATION ||--|{ OUTBOX_EVENT : publishes
  PROCESSING_GENERATION ||--o{ DELIVERY_RECORD : tracks
  INVOICE ||--o{ RESULT_REVISION : retains
  EXTRACTION_ATTEMPT |o--o| RESULT_REVISION : produces
  RESULT_REVISION ||--o{ REVIEW_AUDIT : records
  RESULT_REVISION |o--o{ LABELLED_SAMPLE : promotes
  DATASET_VERSION ||--o{ DATASET_MEMBER : contains
  LABELLED_SAMPLE ||--o{ DATASET_MEMBER : belongs
  DATASET_VERSION ||--o{ EVAL_RUN : scores
  EVAL_RUN ||--o{ EVAL_ITEM : reports
  DATASET_MEMBER ||--o{ EVAL_ITEM : evaluated_as
```

Claims are fields on the unique processing-generation row, not unconstrained
parallel rows. Outcome and invoice pointers reference result revisions belonging
to that same invoice/generation; a failure may have no extracted revision. Initial
synthetic/public labelled samples need no runtime invoice or review revision.
Dataset membership refers to an immutable sample/label revision, not live edits.

| Record | Required database constraints / transaction guards |
| --- | --- |
| Invoice | PK `id`; UNIQUE `(access_domain, original_sha256)` with non-null original object reference; status CHECK for five public states; current generation/revision references must belong to this invoice |
| Client invoice access | PK/UNIQUE `(client_id, invoice_id)`; FKs to both; create link only after authenticated upload of identical bytes or an explicit authorized grant, never by arbitrary requested ID |
| Processing generation | PK `(invoice_id, generation)`; FK invoice; positive generation; one active generation per invoice via partial unique index; monotonic fence, lease owner/expiry, failed-delivery count and durable tier progress; guarded compare-and-swap claim/update |
| Extraction attempt | UNIQUE `(invoice_id, generation, tier)` with tier CHECK in `{1,2}`; FK generation; logical attempt state/result selected by current fence; Tier 2 authorized only by persisted Tier 1 schema/business failure |
| Model invocation | PK invocation ID; FK logical attempt; many invocations may exist for recovery/gateway requests; request/usage IDs and unknown-cost state retained; no uniqueness promise over external execution |
| Business outcome | PK/FK `(invoice_id, generation)` ensures at most one automated disposition; optional selected revision with composite same-generation FK; commit guarded by current unexpired fence, with status and evidence in one transaction |
| Result revision | UNIQUE `(invoice_id, revision)`; FK invoice/generation; immutable payload plus policy versions/source; optional source attempt with UNIQUE FK for the selected persisted attempt result; human revisions retain parent and original AI evidence |
| Review audit | FK reviewer account and same-invoice result revision; unique approval event for approved revision; immutable action/change set/server timestamp; expected-current-revision update prevents two concurrent approvals; approval/revision/audit atomic |
| Review request deduplication | UNIQUE `(reviewer_id, invoice_id, action, idempotency_key)` plus payload digest and durable response reference; retries cannot create another approved revision; changed payload conflicts |
| Outbox event | PK immutable event ID; FK generation; UNIQUE `(invoice_id, generation, event_kind, dispatch_sequence)`; initial dispatch sequence zero committed with intake; later retry/parking obligations have distinct sequences; mark published only after broker confirm |
| Delivery record | PK logical delivery ID; FK generation and source event; count a failed delivery once using a guarded transition; redelivery alone is not an additional failure; persist retry/parking outbox obligation with failure state |
| Reviewer account/session | Unique normalized login; non-null password hash; session digest UNIQUE, FK stable account; revoke/expiry checks; no cascading account deletion through audit history |
| Labelled sample | PK immutable sample revision; document hash, provenance, label hash, group ID; UNIQUE promoted source revision when present prevents duplicate one-action promotion; checked new labels create a new revision |
| Dataset version/member | PK immutable version; UNIQUE `(version_id, sample_id)` and `(version_id, document_hash)`; split CHECK `development`/`held_out`; freeze transaction verifies one split per template/group and exactly 20 held-out cases; no mutation after freeze |
| Evaluation run/item | PK run ID; FK dataset version; optional baseline-run FK; UNIQUE `(run_id, sample_id)` and composite FK to that run's dataset membership; immutable config/commit/scorer IDs; retries cannot overwrite a completed report |

Foreign keys and uniqueness enforce identity and referential integrity. Transition
rules, split-group validation, current-pointer updates and fence/lease predicates
need transactional code (and triggers where necessary), not an assertion that
Prisma types enforce them. Failed/invalid candidate responses remain attempt
evidence even when no schema-valid result revision exists. Partial unique indexes
and compound foreign keys must be explicit migration checks if ORM declarations
cannot express them. Runtime roles cannot UPDATE/DELETE immutable audit/results;
privileged maintenance is separate, and retention must preserve referenced evidence.

For intake, create invoice, initial generation and initial outbox event atomically;
on hash conflict return/link the existing invoice. For outcome commit, require the
current fence and no existing outcome; a losing/stale write commits nothing. Human
review appends a revision and audit then changes the invoice's current pointer;
it does not create a second automated outcome. Planned indexes include
`(status, review_pending_since, id)`, unpublished outbox time and expired lease
time. FOL-009/011/018/022 must prove these with migrations, concurrent transactions
and both sides of the result-commit crash boundary.

### Intended monorepo structure

```text
folio/
  apps/
    web/                  React + Vite frontend
    api/                  NestJS REST API
    worker/               Invoice processing workers
    eval/                 TypeScript evaluation runner
  packages/
    contracts/            Shared types and boundary contracts
    schemas/              Zod extraction schemas
    validation/           Deterministic business rules
    ai/                   Gateway client and versioned prompts
    database/             Prisma schema, migrations and database access
  deployment/
    helm/                 Folio configuration using shared library chart
  datasets/
    generated/            Generated invoices and known ground truth
    public/               Public samples and checked labels
  docs/
    architecture/         This consolidated document
    adr/                  Future approved decision records
```

D4 establishes the main layout; detailed package contents above clarify intent. These directories are planned, not existing application code. Outbox relay placement, workspace/package manager and build orchestration are not specified. Browser code may import browser-safe contracts/schema code, but must not bundle the Prisma client, storage credentials or gateway secrets.

## 9. Sequence diagrams

### Upload and normal processing

```mermaid
sequenceDiagram
  actor User
  participant UI as React UI
  participant API as NestJS API
  participant S3 as MinIO
  participant DB as PostgreSQL
  participant Relay as Outbox relay
  participant MQ as RabbitMQ
  participant W as Worker
  participant G as LiteLLM gateway
  User->>UI: Upload invoice
  UI->>API: POST /invoices
  API->>DB: Look up content hash
  alt Existing identical file
    DB-->>API: Existing invoice
    API-->>UI: Existing ID and current status
  else New file
    API->>S3: Store original document
    S3-->>API: Durable object reference
    API->>DB: Transaction: invoice and outbox event
    DB-->>API: Commit successful
    API-->>UI: 202 Accepted, invoice ID, RECEIVED
    Relay->>DB: Claim pending outbox event
    Relay->>MQ: Publish persistent job
    MQ-->>Relay: Publisher confirmation
    Relay->>DB: Mark event published
    MQ->>W: Deliver job
    W->>DB: Claim generation and check idempotency
    W->>S3: Retrieve original
    W->>G: Tier 1 extraction request
    G-->>W: Candidate and usage metadata
    W->>W: Validate schema, rules and confidence
    W->>DB: Commit result and APPROVED
    W->>MQ: Acknowledge after commit
    UI->>API: Poll status
    API->>DB: Read latest invoice
    DB-->>API: APPROVED and result
    API-->>UI: Status and result
  end
```

This is D9's happy path with publication confirmation made explicit. The initial hash lookup is an optimization; database uniqueness still resolves concurrent uploads. Model latency is outside the HTTP intake transaction.

### Stronger-model retry and human review

```mermaid
sequenceDiagram
  participant W as Worker
  participant G as LiteLLM gateway
  participant DB as PostgreSQL
  participant MQ as RabbitMQ
  actor R as Reviewer
  participant UI as Review UI
  participant API as NestJS API
  participant DS as Labelled dataset
  W->>G: Tier 1 extraction
  G-->>W: Candidate
  W->>W: Validate schema and business rules
  alt Tier 1 validation fails
    W->>DB: Record unsuccessful Tier 1 attempt
    W->>G: One Tier 2 extraction
    G-->>W: Revised candidate
    W->>W: Validate again
  end
  alt Final candidate valid and confidence acceptable
    W->>DB: Commit APPROVED and attempt history
  else Still invalid or confidence too low
    W->>DB: Commit NEEDS_REVIEW and field reasons
  end
  W->>MQ: Acknowledge after outcome commit
  opt Invoice needs review
    R->>UI: Open oldest invoice needing review
    UI->>API: Read document, fields and reasons
    API-->>UI: Review data and document access
    R->>UI: Correct fields and approve
    UI->>API: Submit corrected revision
    API->>API: Validate correction
    API->>DB: Guarded transaction: correction, audit, APPROVED
    DB-->>API: Commit successful
    API-->>UI: Approved revision
    R->>UI: Add corrected invoice to labelled set
    UI->>API: Request dataset promotion
    API->>DS: Record checked sample and new manifest version
  end
```

Low confidence alone does not cause Tier 2 escalation. The promotion storage protocol is not specified; the diagram expresses a required user capability rather than a finalized distributed transaction. Proposed concurrent-review behavior is to reject a stale revision and ask the reviewer to reload instead of overwriting another correction.

## 10. Evaluation and CI quality gate

The evaluation runner is a standalone TypeScript entry point reusing the worker's extraction, schema, validation and routing policy. Its command name is not specified. It must consume the proposed shared `eval-result/v1` contract from [Platform consumer contracts](https://github.com/Triad-Weave/Platform/blob/main/docs/contracts.md#6-telemetry-alerts-and-evaluation), with compatibility confirmed through PLT-03/16 fixtures. This is an inspected design contract, not a live ingestion service or a Folio-owned alternate format.

### Dataset and comparison method

FR-EV-01 requires at least 60 invoices, at least 40 generated with known ground truth, with the remainder public samples labelled by hand. Only generated/public sample data is allowed. A minimum-sized example is 40 generated plus 20 public invoices. Preserve layout variety, source provenance, exact original bytes, label versions and split membership.

None of the labelled invoices may be used as prompt examples. Proposed enforcement: keep prompt examples in a separate manifest, compare document hashes against all labelled manifests in CI, review near-duplicate/template leakage, and keep ground truth inaccessible to the extraction prompt builder. Golden answers are scoring inputs only. Correction promotion creates a new dataset version; it does not mutate the pinned comparison set mid-run.

### Evaluation before tuning and staged CI delivery

**Required sequencing principle:** evaluations exist before tuning (S2 assessment
rubric). Start FOL-019 dataset work in G1/early G2, not after extraction/routing
has been tuned. The first extraction skeleton can be written against synthetic
contract fixtures without all 60 labels. Capability smoke tests establish whether
a gateway model accepts the payload; they are not accuracy-driven model selection.

Before any prompt optimization, accuracy-based model selection or threshold
calibration, freeze a versioned development/held-out manifest with 20 identified,
checked held-out invoices and a scored development subset. Record hashes, labels,
provenance, template/group membership and scorer version. Exclude related template
variants across splits. Labelled cases are never few-shot prompt examples, even
when in development. Restrict tuning to development results and commit a baseline
before changing AI behavior; no candidate-specific tuning on held-out errors.
Complete the >=60 total / >=40 generated corpus by G3 without changing frozen
held-out membership. Dataset additions and corrections create explicit versions.

| Checkpoint | Planned evidence | Dependency / scope distinction |
| --- | --- | --- |
| G1 / early G2 | FOL-019A manifest/split preparation; freeze held-out 20 and scored development subset before tuning | No requirement to finish all 60 labels before skeleton coding |
| G2 | FOL-020A minimal scorer and FOL-024A real CI main/candidate smoke on four frozen development cases | Prove trusted runner connectivity, CI-only gateway key/allowance, quota, comparable config, usage and report upload; not the mandatory 20-case gate |
| Around G3 | FOL-019B complete corpus; FOL-020B full tier-aware evaluator; FOL-024B required 20-invoice gate | Earlier planning target, not an SRS claim that G3 requires a completed gate |
| G4 | FOL-024C demonstrate a real blocked regression PR and retained report | Demonstration/evidence, not first discovery of CI connectivity or accounting |

Lettered slices are milestones of existing tickets, not extra product issues.
PLT-06 owns the secure reusable CI hook, PLT-12/13 gateway routing/budgets, and
PLT-03/16 shared report contract/history. See the [verified Platform dependency
register](../tickets/tickets.md#7-authoritative-platform-dependencies). No secrets
on untrusted pull-request runners: only a reviewed immutable candidate SHA can
enter the privileged evaluation path; do not execute arbitrary PR scripts with
CI gateway credentials or use `pull_request_target` to run unchecked candidate code.
Missing baseline/usage, exhausted budget or an incomplete comparison blocks the
gate with an explicit reason; it is not a quality pass. A smoke failure is an
integration blocker to resolve in G2, never a reason to bypass the full gate.

The SRS asks for a comparison method but does not prescribe it. Proposed rules to finalize before tuning:

- Dates: compare normalized calendar dates, not locale-dependent strings.
- Money and quantities: parse to exact decimal values, use a documented tolerance where justified; `1,200.50` and `1200.5` can match after correct parsing.
- Supplier names: normalize whitespace/case; legal-suffix equivalence such as `Ltd.` and `Limited` requires an explicit reviewed rule, not unconstrained fuzzy matching.
- Invoice numbers: preserve meaningful characters and leading zeros; do not apply supplier-name normalization indiscriminately.
- Line items: document alignment/order policy and treatment of missing/extra items. Missing required fields count as errors; never remove failed invoices from denominators.

### Metrics

| Metric | Required reporting | Proposed exact definition to freeze |
| --- | --- | --- |
| Field accuracy | FR-EV-02, per tier | Correct expected field instances divided by all expected field instances, with explicit extra-field penalties |
| Every-field-correct share | FR-EV-02, per tier | Invoices with all required fields/items correct divided by all evaluated invoices |
| Straight-through rate | FR-EV-02 | Auto-approved invoices divided by all evaluated invoices; report correctness of these approvals separately |
| Cost per invoice | FR-EV-02, per tier | All incurred model-call cost, including escalation/retries, divided by input invoices for the end-to-end result |
| Time per invoice | FR-EV-02, per tier | Document model-call duration separately from upload-to-approved-or-flagged latency |

Do not compare a Tier 2 score measured only on difficult escalated cases with Tier 1 measured on every invoice without disclosing cohort differences. Report both routing outcomes and comparable per-tier experiments, with the measurement scope and sample count attached.

### Gate rules and workflow

```mermaid
flowchart TB
  PR[Pull request] --> Change{Prompt, schema or model configuration changed?}
  Change -->|Yes| Set[Pinned 20-invoice subset]
  Main[Main-branch configuration] --> Runner[TypeScript evaluation runner]
  Candidate[Candidate configuration] --> Runner
  Set --> Runner
  Runner --> Gateway[Shared LLM gateway]
  Gateway --> Score[Ground-truth comparison and usage accounting]
  Score --> Report[PB-15 evaluation result]
  Report --> Dashboard[Shared eval history dashboard]
  Report --> Gate{Accuracy and cost regression checks}
  Gate -->|Fail or incomplete run| Block[Block merge]
  Gate -->|Pass| Eligible[Eligible to merge after other checks]
  Change -->|No| Standard[Shared CI checks still apply]
  Eligible --> Build[Build and publish SHA-tagged images]
  Standard --> Build
  Build --> Config[Update deployment configuration in Git]
  Config --> Argo[Argo CD reconciliation]
```

Required by FR-EV-03: evaluate a 20-invoice subset for changes to prompts, schema or model configuration, against main. Fail when field accuracy drops **more than 2 percentage points**, or cost per invoice rises **more than 20%**. Exactly 2 points or exactly 20% is not a failure under the stated wording.

```text
accuracy_failure = candidate_accuracy_pct < main_accuracy_pct - 2
cost_failure     = candidate_cost > main_cost * 1.20
gate_failure     = accuracy_failure OR cost_failure
```

| Boundary example | Main | Candidate | Threshold result |
| --- | --- | --- | --- |
| Accuracy | 96% | 94% | Pass this threshold (exactly 2 percentage points) |
| Accuracy | 96% | 93.9% | Fail |
| Mean cost | USD 0.010 | USD 0.012 | Pass this threshold (exactly 20%) |
| Mean cost | USD 0.010 | USD 0.0121 | Fail |

These are arithmetic examples, not measured runs. Evaluate unrounded metrics;
rounding in display cannot change a verdict. Overall pass requires both checks
and a complete comparable run. Proposed zero-cost handling: baseline and candidate
both zero pass cost; baseline zero with positive candidate cost fails; missing
or unknown cost blocks comparison rather than acting as zero.

Proposed robustness rules: fail an incomplete run rather than presenting missing measurements as a pass; handle zero baseline cost explicitly; compare the same dataset version and scoring rules; record baseline/candidate commit, prompt/schema/model identifiers and all actual spend. Schema changes need an explicit field-mapping policy so denominator changes do not manufacture an accuracy improvement. Main results may be reused only when their configuration, dataset and scorer are comparable.

The CI run target is at most 10 minutes and USD 0.50 (NFR-06). Track total spend for the entire gate, including both configurations when both are run; a 20-invoice comparison is not necessarily only 20 model calls. Use the separate CI allowance required by S1, within the platform budget policy. Validation/routing/scorer changes should also trigger regression evaluation as a proposed extension beyond FR-EV-03's minimum paths.

FR-EV-04's PR summary is Should. The architecture specifies that capability but this documentation task does not post comments. A passing eval gate alone does not authorize merge/deployment; reviews and all shared CI checks still apply.

## 11. Infrastructure, delivery and observability

### Local deployment boundary

```mermaid
flowchart TB
  Repo[GitHub source repository] --> CI[Shared GitHub Actions workflow]
  CI --> Registry[Container registry with commit SHA tags]
  CI --> Git[Git deployment configuration]
  Git --> Argo[Argo CD]
  subgraph Cluster[Local Kubernetes cluster]
    subgraph App[Folio workloads]
      Web[Web container]
      API[API container]
      Worker[Worker replicas]
      Relay[Outbox relay workload]
    end
    subgraph Shared[Shared platform services]
      DB[(Postgres with pgvector available)]
      MQ[RabbitMQ and DLQ]
      S3[(MinIO)]
      LLM[LiteLLM]
      KEDA[KEDA]
      OTel[OpenTelemetry pipeline]
      Dash[Prometheus and Grafana dashboards]
    end
    OTel --> Dash
    MQ -.->|Backlog| KEDA
    KEDA -.->|Scale| Worker
    API -.-> OTel
    Worker -.-> OTel
    Relay -.-> OTel
  end
  Registry -->|Image pulls| App
  Argo -.->|Reconcile desired state| Cluster
  App --> DB
  App --> MQ
  App --> S3
  Worker --> LLM
  LLM --> Provider[External model providers]
```

Sources: S2 PB-01 through PB-17; D8. Evaluation runs in CI or as a local command; it does not need to be a continuously running production service. Relay packaging is open: a dedicated workload is shown to expose the role, not to assert a fifth app already exists.

Docker/container packaging, Kubernetes and Helm fit the supplied design. Every service must use the shared Helm library chart for health checks, resource limits, labels and metrics scraping (PB-04). Folio deployment configuration must consume the platform chart, not fork it. Local cluster distribution, ingress, registry, persistent-volume class and secret-management tool are not specified.

### Platform obligations

| Baseline | Folio/platform contract |
| --- | --- |
| PB-01, Must | One-command local cluster/platform create and remove; command names not supplied |
| PB-02, Must; PB-03, Should | Platform plus Folio fits 16 GB RAM; all three products together fit 16 GB if time permits |
| PB-04, Must | Shared Helm library for every service; health, resources, labels, scraping |
| PB-05, Must | Reusable lint/test/scan/build CI with SHA-tagged images; project adoption about 20 lines |
| PB-06/07, Must | GitOps reconciliation, one-action previous-version rollback and tool-queryable deploy history |
| PB-08, Must | No plaintext secrets in Git; provider key only inside gateway |
| PB-09/10, Must | Standard telemetry/dashboard conventions and project-labelled alert routing |
| PB-11, Should | Distributed tracing across services |
| PB-12/13, Must | Shared Postgres with pgvector, project database, S3 storage, queue/DLQ and backlog autoscaling |
| PB-14, Must | Gateway-only model access, per-project key/daily budget, allow-list, timeouts/retries, token/cost/latency reporting |
| PB-15, Must | Shared eval format and cross-project evaluation-history dashboard |
| PB-16, Should | Golden-path onboarding under 30 minutes |
| PB-17, Could | Managed-cloud Kubernetes deployment through infrastructure as code |

Replica limits and concurrency must respect the laptop and gateway budget. KEDA cannot solve exhausted model budget, provider throttling or database saturation. Persistent storage, readiness behavior, shutdown/acknowledgement handling and bounded prefetch must be settled during implementation. Proposed rollout policy uses backward-compatible schema/message changes; reverting an image does not automatically reverse database migrations.

### Observability

PB-09 requires request rate, errors, latency, CPU and memory, JSON logs with request IDs, and OpenTelemetry integration. PB-11 makes cross-service distributed tracing Should, so tracing must not be mistaken for a separately mandated Must beyond the telemetry baseline.

Propagate a correlation identifier from upload to outbox, queue job, worker attempt and gateway request. Proposed product metrics include queue depth/age, oldest pending outbox event, retry counts by class, expired claims, DLQ depth, review age, per-tier token/cost/latency, straight-through rate and validation failure counts. Keep invoice IDs in logs/traces rather than unbounded metric labels.

Standard service dashboards and the PB-15 evaluation dashboard serve different purposes. Prometheus/Grafana labels in D8 do not establish a log or trace backend. Project alert webhook implementation, alert thresholds and exact dashboard schemas are not specified. Logs should retain identifiers/reasons without dumping document bytes, secret keys or full extracted payloads.

### Security and scope

Only generated/public English sample invoices are in scope. Real company/personal invoices, handwriting, non-English processing and accounting integrations are explicitly excluded (S1 pp. 2, 7). This is an extraction system, not an autonomous payment or accounting agent.

Local reviewer accounts, server-derived actors, sessions, integration-key scopes and authorized document access are specified in section 5. Retention/deletion, at-rest encryption and backup/recovery objectives still need design decisions. Keep bounded uploads, service-scoped credentials and no arbitrary document-provided instructions or URLs influencing tool access. Invoice text is data supplied to a fixed extraction prompt.

## 12. Requirement traceability and acceptance

### Functional requirements

| Requirement | Priority | Architecture location / acceptance evidence |
| --- | --- | --- |
| FR-IN-01 | Must | UI/API intake accepts PDF, PNG, JPEG; demonstrate all formats |
| FR-IN-02 | Must | Content deduplication and unique constraint; simultaneous duplicate submissions produce one invoice/job outcome |
| FR-IN-03 | Must | Five public states with visible failure reason; verify API and UI |
| FR-EX-01 | Must | Full field contract including every field's confidence; schema fixtures |
| FR-EX-02 | Must | Malformed output is recorded as failed attempt, never worker crash |
| FR-EX-03 | Must | Four deterministic rule families; arithmetic, date and missing-field cases |
| FR-EX-04 | Must | One stronger-model retry, then review; verify bounded tier progression |
| FR-EX-05 | Must | Configurable confidence threshold; valid low-confidence invoice routes to review |
| FR-EX-06 | Should | Tier mapping in configuration; model change without application-code edit |
| FR-RL-01 | Must | Shared queue and KEDA backlog scaling demonstrated |
| FR-RL-02 | Must | Worker-kill test proves no lost invoices or duplicate committed outcomes |
| FR-RL-03 | Must | Backoff and five-failure parking; DLQ dashboard and failure reason |
| FR-RL-04 | Should | Audited replay from UI without competing generations |
| FR-RV-01 | Must | Oldest-first database-backed review worklist |
| FR-RV-02 | Must | Side-by-side document/fields and specific flag reasons |
| FR-RV-03 | Must | Correct/approve transaction with actor, change and timestamp |
| FR-RV-04 | Must | One-action promotion of corrected invoice to versioned labelled set |
| FR-RV-05 | Should | Approved results exported as CSV or JSON |
| FR-EV-01 | Must | Dataset inventory proves at least 60 samples, at least 40 generated; no prompt overlap |
| FR-EV-02 | Must | One command produces all metrics per tier in PB-15 format |
| FR-EV-03 | Must | Required 20-invoice gate blocks a real degrading prompt PR |
| FR-EV-04 | Should | Concise PR result summary |

### Quality targets

| ID | Target | Measurement |
| --- | --- | --- |
| NFR-01 | Zero duplicates or losses | Kill workers during a 50-invoice run; reconcile every input hash to one durable outcome |
| NFR-02 | Field accuracy at least 95%, baseline | Labelled-set evaluation with frozen scorer |
| NFR-03 | Straight-through at least 70%, baseline | End-to-end routing across the same dataset |
| NFR-04 | Average LLM cost at most USD 0.02/invoice, baseline | Include all invoked tiers and charged retries |
| NFR-05 | Median upload-to-approved-or-flagged at most 30 seconds | Include intake, queue wait and automated processing; exclude human turnaround |
| NFR-06 | CI gate at most 10 minutes and USD 0.50 | Complete run wall time and all gateway spend |

Only targets explicitly marked baseline in S1 are subject to Day 15 confirmation. No-loss/no-duplicate behavior is hard, not a tunable accuracy tradeoff. The demo's “most within a minute” story does not replace the median 30-second NFR.

### Delivery gates and missing evidence

- **G1, Day 5:** component and normal/retry sequence diagrams, state model, reliability reasoning, schema/rules, confidence approach, DLQ handling, review wireframes and at least four ADRs with rejected alternatives, risks and estimates.
- **G2, Day 10:** GitOps-deployed upload-to-queued-to-extracted-to-stored skeleton with visible status. Additional planning checkpoint: frozen split before tuning and real four-case development CI comparison.
- **G3, Day 15:** full labelled-set run, first shared dashboard results and usable review screen. Additional planning target: complete the real 20-case gate around G3; this advances integration without redefining the SRS gate.
- **G4, Day 20:** batch run, Tier 2 recovery, human correction, worker-kill recovery and a real failed prompt PR gate. Commit latest evaluation report, measured before/after improvement, README, ADRs, AI-assisted-development log and a 3-5-minute demo video.

This document supplies architecture diagrams and proposed decision material. It does not establish that any gate passed. A proposed extraction JSON Schema, rule catalogue and synthetic fixtures are available above; approval and runtime implementation remain pending. Proposed [review queue and invoice-review wireframes](review-wireframes.md) are now available; human design review remains pending. Human acceptance of the inline decision records and ADR-006, executable application tests, measured resource use and actual eval reports remain pending. Standalone files are not required for the five inline records.

## 13. Proposed decision records, risks and open work

ADR-01–05 below have a summary table and expanded inline decision records. [ADR-006](../adr/006-document-preprocessing.md) is a standalone record: its image-based direction is user-selected, while detailed limits and integration choices remain proposed. Effort estimates are provisional Folio implementation hours assuming the shared services already work; they exclude platform setup and the rest of the product.

| Draft decision | Chosen proposal and reason | Rejected alternative | Risk / estimated effort |
| --- | --- | --- | --- |
| ADR-01: reliable intake | Transactional outbox plus idempotent consumer closes DB-to-broker loss window | Direct publish after insert, which can lose a committed invoice's job | Relay/reconciliation complexity; 4-6 h |
| ADR-02: processing guarantee | DB uniqueness, lease/fencing and guarded outcome commits tolerate redelivery | Rely on broker delivery alone for exactly-once behavior | Stale-claim and external-call ambiguity; 6-8 h |
| ADR-03: frontend | React/Vite follows D2/D4/D8 and the basic interactive review workflow | Next.js from D3, whose server rendering is not required by the SRS | Framework choice not formally approved; 2-3 h scaffold |
| ADR-04: validation policy | Shared Zod schemas and deterministic rules; one Tier 2 retry on invalid extraction | Trust model confidence alone or retry indefinitely | Decimal/date policy and malformed outputs; 4-5 h |
| ADR-05: evaluation gate | Pinned labelled subset and comparable main/candidate results | Ad hoc examples or changing dataset during comparison | Sampling noise, model variability and budget; 4-6 h |

### Decision records and disposition

The five records below expand the summary table in place; no extra ADR files are
required to make them reviewable. All remain **Proposed**, without invented
reviewer/mentor acceptance. ADR-006 separately records the user's selected image
direction. Estimates are work-package planning inputs, not additional hours to
add to the complete allocation below.

- **ADR-01 — Reliable intake.** Context: DB and broker cannot commit atomically.
  Decision: store original, then invoice/generation/outbox in one DB transaction;
  relay with publisher confirms and reconcile abandoned objects. Reject direct
  publish after insert because a crash can strand an accepted invoice. Consequence:
  duplicate publication is expected and requires idempotent consumption. Owner:
  Folio; evidence FOL-009/010/011 intake/crash tests. Risk: cleanup must never remove
  referenced originals. Implementation is included in persistence and queue budgets.
- **ADR-02 — Durable outcome boundary.** Context: queue delivery and external calls
  can repeat. Decision: unique outcomes, durable tier progress, expiring claims and
  fencing; persist before ack. Reject broker-only exactly-once claims. Consequence:
  extra model charges can occur and require separate accounting. Owner: Folio with
  queue lead; evidence FOL-022 pre/post-commit barriers. Mentor boundary sign-off is
  pending; this record does not prove the NFR. Work falls in queue and recovery tests.
- **ADR-03 — Frontend.** Context: supplied diagrams conflict on Next.js versus Vite.
  Decision: React/Vite with TypeScript, TanStack Query and original/field review
  panes. Reject Next.js for the initial scope because no server-rendering requirement
  justifies that extra boundary. Consequence: API owns authenticated data access;
  browser carries no service credentials. Owner: Folio; evidence FOL-008/013/017.
  Risk: PDF preview and responsive editing need representative document checks.
- **ADR-04 — Validation and confidence.** Context: plausible model output can be
  structurally or arithmetically wrong. Decision: shared runtime schema and exact
  decimal/date rules, one semantic repair, then review; valid low-confidence output
  skips repair. Reject trusting self-reported confidence or unlimited retry.
  Consequence: conservative missing-value/currency policies increase review load;
  exact policies and provisional threshold are versioned in linked contracts.
  Owner: Folio; evidence FOL-004/015/016 and development calibration; implementation
  is included in extraction and reviewer work, not a second standalone budget.
- **ADR-05 — Evaluation gate.** Context: tuning without a frozen baseline risks
  leakage and incomparable improvements. Decision: freeze held-out data before
  tuning, introduce real CI smoke in G2, aim for the 20-case gate around G3, preserve
  >2-point/>20% boundaries and immutable comparable configurations. Reject ad hoc
  samples or changing the baseline per candidate. Consequence: early dataset and
  trusted-runner effort; incomplete usage/results block comparison. Owner: Folio
  with PLT-06/13/16 owners; evidence FOL-019/020/024 and G4 blocked-PR demonstration.

The local reviewer-account proposal in section 5 and relational constraints in
section 8 are additional explicit design decisions reviewed with these records.
No shared authentication service, Python stack switch or platform implementation
inside Folio is introduced.

### Complete 80-hour allocation

This is a **capacity-constrained proposal**, not measured work or proof that scope
will fit. It supersedes adding up the old isolated ticket estimates. Treat the 32
product tickets as traceability/checklists, executed in the following work packages;
do not pay separate setup overhead for every ticket. Estimates include relevant
tests/docs/integration; Should items have no reserved Must capacity.

| Product work package | Tickets / scope | Hours |
| --- | --- | ---: |
| Design, contracts, ADRs and review corrections | FOL-001–007; G1 preparation and review incorporation | 6 |
| Workspace and deployment foundation | FOL-008/014; scaffolding and thin shared-CI/Helm adoption | 3 |
| Persistence and intake | FOL-009/010; schema constraints, uploads and concurrent deduplication | 4 |
| Durable queue and retry handling | FOL-011/023; claims, outbox, ack, retry and DLQ | 4 |
| Image preprocessing and extraction policy | FOL-012/015/016; bounded render, gateway, rules and confidence | 6 |
| Upload/status UI | FOL-013; minimum usable flow | 3 |
| Local authentication, review and audit | FOL-008/009 auth slice, FOL-017/018; local accounts, correction, promotion | 5 |
| Labelled corpus and split integrity | FOL-019; early freeze, generation, public labels and leakage checks | 6 |
| Evaluator and CI comparison | FOL-020/021/024; G2 smoke, G3 full gate and baseline | 6 |
| Product telemetry and resource checks | FOL-025; consume shared dashboards/budget signals | 2 |
| Recovery, regression and measured improvement | FOL-022/026/028; 50-invoice barriers, regression and comparison | 5 |
| Handoff and final demonstration | FOL-027 and FOL-024C; README, video, blocked-PR evidence, review fixes | 3 |
| Contingency | Integration failures/rework; allocated by observed risk | 3 |
| **Product total** | **Must delivery including contingency** | **56** |

| Shared-platform contribution by Folio owner | Hours |
| --- | ---: |
| PLT-02 delivery design/review | 8 |
| PLT-04 cluster lifecycle, secrets/isolation | 3 |
| PLT-05 shared Helm library | 3 |
| PLT-06 reusable CI and secure eval hook | 3 |
| PLT-07 GitOps and scoped rollback/history | 5 |
| PLT-17 Folio owner's share of integrated verification | 2 |
| **Platform total** | **24** |

These match the existing assigned Platform issue estimates inspected on 8 December
2026 (PLT-17 is six team-hours, two per member). Do not charge Folio all of another
owner's service/observability implementation. Consumer integration stays in the
56-hour product allocation. See the [live dependency register](../tickets/tickets.md#7-authoritative-platform-dependencies).

| Week / checkpoint | Product hours | Platform hours | Focus |
| --- | ---: | ---: | --- |
| Week 1 / G1 | 10 | 10 | Design, accounts/data constraints, dataset preparation; PLT-02 and PLT-04 slice |
| Week 2 / G2 | 10 | 10 | Deployed skeleton, frozen split before tuning, scorer/CI smoke; delivery library and integration |
| Week 3 / G3 | 18 | 2 | Full corpus, review, confidence assessment and 20-case gate; CI/GitOps completion |
| Week 4 / G4 | 18 | 2 | Recovery, measured improvement, blocked PR, documentation/demo; integrated platform evidence |
| **Total** | **56** | **24** | **80 hours** |

Risk: ADR-006 alone estimated 6–10 hours plus measurement, while the combined
extraction package above has only six. The package is a target ceiling, not a
revised claim that all work needs six hours. Auth/review and manual labelling are
also tight. Track actuals against this allocation daily and escalate a forecast
overrun at the G1/G2 checkpoints: consume contingency explicitly, simplify UI and
batch ticket slices, defer FOL-029–032 and optional Platform work first, then agree
an honest schedule/capacity revision if Must work still does not fit. Never remove
required validation, labels, security, crash tests or gate evidence to make totals
look feasible. Time spent in meetings/review must be charged to these packages;
the plan does not assume unrecorded extra hours.

### Decisions to settle before implementation

| Priority | Open decision | Suggested decision owner |
| --- | --- | --- |
| Blocking | Confirm React/Vite and named shared-platform tools | Folio owner and platform leads |
| G1 review | Approve the proposed [extraction contract](extraction-contract.md): required/null fields, currency coverage, money tolerance and date normalization | Folio owner with mentor |
| Blocking | Verify both gateway tier models against [ADR-006](../adr/006-document-preprocessing.md); review proposed limits and measure preprocessing quality/resources before finalizing catalog | Folio owner and gateway lead |
| G1 review / before G3 measurement | Review [confidence policy v1](confidence-policy.md): initial 0.90 threshold, all-field minimum and calibration plan; execute calibration later | Folio owner with mentor |
| Blocking | Queue durability/retry topology, five-failure counter, lease/fencing and DLQ reconciliation | Folio owner and shared-services lead |
| G1 review / before G2 | Review and implement section 5 local accounts, scoped integration keys and audit/concurrency controls | Folio owner |
| Before tuning / early G2 | Freeze scorer/matching rules and 20-invoice held-out manifest; validate Folio fixtures against PLT-03/16 shared format | Folio owner and observability lead |
| Before G2 | Relay packaging, database migrations, bucket layout and orphan cleanup | Folio owner |
| Before G2 | Cluster/ingress, persistent storage, secrets integration and rollback contract | Cluster-and-delivery lead |
| G2 smoke / G3 full gate | Confirm CI allowance and trusted execution with PLT-06/13; validate baseline/schema comparison and zero-cost handling | Folio owner and gateway lead |
| Before G4 | 16 GB resource measurements, bounded worker scaling and crash-test evidence | Folio owner and platform leads |

S2 suggests the Folio owner for cluster/delivery, Sentinel owner for observability and Lumen owner for shared services. Current Platform issue assignments were checked on 8 December 2026; the capacity table uses the Folio owner's assigned PLT work and shared PLT-17 contribution, without treating open issues as completed. Folio PRs are reviewed by the Sentinel owner, with the documented review ring and one-working-day turnaround. The project definition of done includes review, core-logic tests, updated documentation/ADRs and GitOps deployment.

The first implementation milestone should demonstrate one real sample travelling through durable intake, outbox, queue, gateway extraction and committed status. Establish evaluation baselines before any tuning, in parallel with the skeleton; add fault-injection evidence before claiming the reliability guarantee.

### Documentation validation

Checked source coverage, all 22 functional requirement IDs, all 17 platform baseline IDs, internal navigation targets, balanced code fences and whitespace. The existing flow diagrams and added conceptual ERD were checked against the written design. Automated diagram rendering could not be completed in this environment because browser module loading/local network access was blocked; visual rendering in the target Markdown viewer remains unverified. No application tests were run because this checkout contains no application implementation. The 8 December review corrections additionally checked the original SRS/platform PDFs, live PLT-01–21 acceptance criteria, requirement counts, effort sums, local links and obsolete dependency references; none is evidence of deployed behavior.
