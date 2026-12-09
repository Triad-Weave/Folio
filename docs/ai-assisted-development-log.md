# AI-Assisted Development Log

## Week 1 design-phase record — evidence recorded 8 December 2026

This groups the actual design work in this chat by the project's Week 1/G1 phase.
It does not assert that calendar Week 1 started on a particular date, that earlier
weeks were logged, or that a peer/mentor approved the proposal. The dated entries
below retain the work history; no model evaluation, runtime test or deployment is
represented as completed.

### Work delegated to AI tools

- Read the repository architecture/tickets and supplied review findings; draft
  extraction schema/rules and synthetic examples, confidence policy, preprocessing
  decision, exactly-once acceptance boundary and review wireframes.
- Expand reviewer authentication, audit trust boundaries and conceptual data
  relationships/constraints inside the consolidated architecture.
- Re-read the original SRS pages 4–8 and shared-platform ways-of-working/rubric
  pages 5–6; visually inspect SRS requirement tables. Read the live Platform
  PLT-01–21 issue acceptance criteria and consumer contract, then replace the
  duplicate local Platform backlog with links and a scope-checked migration map.
- Move split preparation before tuning, real CI smoke to G2 and full gate planning
  to around G3; allocate 56 product plus 24 platform hours and expand ADR decisions.

### Suggestions rejected and why

- Client-supplied reviewer IDs or a shared anonymous reviewer: neither establishes
  attributable FR-RV-03 audit history. Proposed local named accounts stay in API.
- A shared identity microservice or switching Folio to Python: no requirement or
  integration benefit justifies either change for this scope.
- Mechanical PLAT-to-PLT replacement: it would hide optional three-product capacity,
  tracing and onboarding, and miss contract dependencies. Used actual issue ACs.
- Delaying the dataset and CI route until after tuning/final week: risks leakage
  and late gateway/credential/quota failures. Kept skeleton coding independent
  from completing all 60 labels, but made evaluated development data precede tuning.
- Summing old ticket/ADR estimates as if they fit 80 hours: used shared work-package
  capacity and explicitly recorded preprocessing/auth/label-effort pressure.

### Mistakes caught and corrected

- The prior AI-authored architecture/agent guide incorrectly counted 17 Must and
  five Should and blamed the SRS. Recounted all 22 rows against original PDF:
  **18 Must and four Should**. Corrected the documents without changing priorities
  or requesting unnecessary mentor clarification.
- PowerShell JSON Schema validation did not assert calendar formats; the earlier
  date fixture needed a separate calendar check. This limitation remains documented.
- This pass found a startup summary still placing evaluation after the first
  deployed slice; updated it to match the early dataset/CI milestones.

### Evidence, status and remaining work

- Evidence: linked architecture sections/contracts/wireframes, Platform register
  with issue URLs and inspection date, and the dated entries below. No collaborator
  was contacted, no Platform issue mutated and no review/approval was fabricated.
- Document checks cover counts, 56/24 and weekly sums, links/anchors, issue scope,
  staging dependencies, schema fixtures and whitespace. Application tests and
  50-invoice crash/evaluation runs remain unavailable because code/tooling is absent.
- Human G1 review, gateway model acceptance, implementation and measured capacity/
  accuracy/cost remain pending. These records do not close tickets by themselves.


## 2026-12-08 — FOL-R01 / FOL-004 extraction design

- AI assistance: drafted a proposed Draft 2020-12 JSON Schema, full rule catalogue
  and 16 synthetic candidates covering structural errors, missing observations,
  date ordering/calendar validity, arithmetic/tolerance and confidence boundaries.
  Updated architecture, ticket evidence and agent guidance without adding runtime tooling.
- Decisions proposed for G1: uniform value/confidence wrappers, decimal strings,
  required but nullable candidate fields, bounded currency set and precision,
  exact subtotal and one-minor-unit total tolerance. Approval remains pending.
- Rejected: floating-point money, separate confidence maps, unrestricted currency
  codes without scale policy, and adding quantity-times-price as an SRS rule.
- Mistake caught: the initial verification assumed PowerShell Test-Json would
  assert date formats. It accepts an impossible calendar date as an annotation;
  verified that case separately with Python calendar parsing and documented the
  requirement for format assertion plus deterministic date validation.
- Verification: PowerShell Test-Json matched 15 structural fixture outcomes;
  Python checked the invalid calendar date and independently checked applicable
  decimal rules and routing expectations. Relative Markdown file links resolve.
  Git whitespace check passed after removing trailing spaces in the ticket update.
- Limitations: these are local design-artifact checks, not implemented application
  tests or measured extraction quality. The 20-invoice evaluation cannot run until
  application/evaluation tooling and labelled data exist. No Prisma migration,
  gateway call, platform change or package-manager decision was made.

## 2026-12-08 — FOL-R02 deterministic validation precision

- Clarified rule ordering and per-rule dependencies, absent due date/tax handling,
  strict numeric parsing, operational conversion defects, currency tolerance in
  both directions, and full-revision revalidation of reviewer corrections.
- Invalid corrections cannot be approved or trigger new model retries. Explicit
  human approval overrides confidence only; absent required fields cannot be waived.
  Quantity-times-price remains disabled, with any future rule a product decision.
- Expanded synthetic examples from 16 to 26 with absent/zero tax, malformed and
  exponent numbers, lower tolerance boundaries, JPY/KWD boundaries and explicit
  reviewer approval expectations. Updated architecture and FOL-004 evidence.
- Verification: 25 structural outcomes matched PowerShell Test-Json; Python
  separately rejected the impossible date and checked applicable decimal business
  rules, routing and reviewer expectations. Local file links and git diff --check
  passed. These are design checks, not production validator or evaluation tests.
- AI-generated mistake caught: a documentation update used the host text encoding;
  the read failed before modifying that document. Re-ran with explicit UTF-8.
- Proposed policy still needs G1 review; no runtime tooling or migration added.

## 2026-12-08 — FOL-R03 document preprocessing

- User selected one image-based pipeline: render PDFs and normalize PNG/JPEG,
  with identical ordered page images reused for both gateway model tiers.
- Added ADR-006 with proposed file/page/resolution and process/transport bounds,
  Node renderer/codec approach, private versioned manifests, failure routing,
  alternatives and required model-catalog compatibility evidence. Updated worker
  diagrams, architecture decisions, FOL-012 scope/estimate and agent guidance.
- Consulted official PDF.js, Sharp and LiteLLM documentation (linked in ADR).
  No deployed gateway compatibility, pricing or model suitability was inferred.
- Rejected text-plus-OCR, native-PDF submission and advanced image fallback paths
  for the initial baseline. No platform service or catalog was changed.
- Design pitfall caught: compressed upload/pixel limits alone do not bound native
  PDF parser memory. Added isolated execution limits and distinguished controlled
  document-limit failures from unexpected operational crashes.
- Verification: local Markdown file links, render dimension bound spot checks,
  canvas/base64 arithmetic and git diff --check passed. No runtime rendering,
  gateway integration, latency/cost or evaluation tests exist or were claimed.
- Remaining: G1/platform review of detailed limits, pinning renderer dependencies,
  implementation and both-tier compatibility/quality/resource measurements before
  finalizing the gateway catalog. User selection does not imply mentor approval.

## 2026-12-08 — FOL-R04 durable outcomes versus external execution

- Made the acceptance interpretation explicit: canonical invoices, one committed
  automated outcome per generation, no lost accepted work or duplicate approved
  results; external execution/charging is a separate measurement boundary.
- Defined acceptance, duplicate upload/review/replay distinctions and deterministic
  crash barriers on both sides of the result commit, including successful model
  response before save, commit before ack, persisted tier progress, stale fences
  and ambiguous commit recovery. Updated FOL-022 acceptance and reporting.
- Specified invocation correlation and gateway-side usage reconciliation; intended
  semantic repair, recovery repeats and gateway retries remain distinct. Unknown
  charges cannot be reported as zero. Mentor SRS sign-off remains unclaimed.
- Design weakness caught: the earlier FOL-022 wording allowed a merely recoverable
  state to pass. It now requires expected completed dispositions by a predeclared
  deadline; lingering active work or unexpected parking fails the recovery case.
- Verification: local Markdown file links, new matrix anchor, required boundary
  statements and git diff --check passed. No worker-kill run or model-charge
  measurement was performed; application and fault-injection tooling do not exist.

## 2026-12-08 — FOL-R05 concrete confidence policy

- Added proposed folio-confidence-v1: initial configured threshold 0.90, inclusive
  [0,1] per-field scores and minimum across all 8 + 4N scalars. A rule-valid low
  score routes directly to review; missing/invalid confidence remains S1.
- Specified grouped development/held-out separation, empirical score bins,
  reproducible threshold sweep and explicit provisional selection/fallback rules.
  No measured accuracy or calibrated-probability claim is made for G1.
- Updated architecture, extraction contract and FOL-005 references. Added six
  nested-confidence fixtures (32 total), including equality, just below, zero,
  null and string confidence. Retained all prior fixtures.
- Consistency issue caught: the previous contract said there was no initial
  threshold and 0.90 was illustrative only. Replaced this with an explicit
  provisional configuration value while keeping absent configuration an error.
- Verification: 31 non-calendar structural cases matched Test-Json; all rule-valid
  fixtures matched minimum aggregation and both-tier routing in a local check.
  Calendar validation was checked separately in FOL-R01/R02. Local links and
  git diff --check passed. No runtime tests, model evaluation or calibration run.

## 2026-12-08 — FOL-R06 review wireframes

- Added low-fidelity Markdown wireframes for the oldest-pending review queue and
  side-by-side original/field editor, using synthetic values and all contract fields.
  Specified proposed review-episode ordering, field reasons/scores, corrections,
  validation, approval/audit, separate dataset promotion and failure states.
- Updated architecture missing-deliverable wording and FOL-006/017 references.
  Marked artifacts ready for human review; did not claim reviewed approval or
  complete the still-open API/identity parts of FOL-006.
- Design ambiguity resolved: oldest-first now identifies the proposed review-entry
  timestamp and stable ID tie-breaker; draft edits do not move waiting invoices.
  Preserved low-confidence human override without making model scores editable.
- Verification: both wireframe sections, FR-RV-01–04 traceability, fenced layouts,
  local file links and git diff --check passed. Manually checked sample totals
  (40 + 60 = 100; 100 + 10 = 110) and consistency with validation/confidence rules.
  No UI implementation, usability session or application tests were performed.

## 2026-12-08 — Attached architecture/backlog corrections

- Read the supplied findings and traced affected architecture, tickets, agent guide
  and previous FOL-R01–R06 artifacts. Added local reviewer authentication and
  server-derived audit actor rules, an in-place conceptual ERD and enforcing
  uniqueness/FK/transaction constraints, and staged dataset/evaluator/CI milestones.
- Verified all 21 Platform issues through read-only GitHub access on this date.
  Replaced eight proposed platform tickets with links and scope-specific mapping;
  optional PLT-18/19/20/21 are not mandatory dependency substitutes. Read the
  Platform consumer contract at file SHA e33cc6915a115ee7c6c1f16b8e3cdc891a797ce6.
- Corrected the 18 Must / 4 Should count against extracted and rendered original
  SRS tables. Expanded five inline ADRs and the full 56 product / 24 platform
  allocation, retaining explicit overrun risks instead of fabricated estimates.
- Preserved prior work and local IDE metadata. No installs, service changes,
  GitHub writes, approvals, commits or deployment performed.
- Checks: 62 local links/anchors, balanced code fences, both 22-row requirement
  tables (18/4), product/platform/weekly hour sums, six exact gate boundary cases,
  32 product ticket headings, and PLT-01–21 URL coverage passed. Scope mapping was
  reviewed against actual acceptance criteria. Git whitespace check passed.
- Limitations: Mermaid ERD is text-reviewed, not rendered; application/runtime,
  gateway, security and model-evaluation tests are still future work. No approvals
  or measured acceptance claims were added. Week 1 summary above records actual
  design assistance, rejected alternatives and the requirement-count mistake.

## 2026-12-09 — Final review-correction verification

- Resumed the interrupted handoff and preserved the existing staged files.
- Corrected FOL-028's stale traceability-section pointer from §7 to §8.
- Rechecked 62 local links/anchors, balanced fences, 18 Must / 4 Should in both
  requirement tables, 56+24 hour totals, 32 product ticket headings and PLT issue
  coverage. Working-tree and staged whitespace checks passed.
- No application tests or new approval evidence claimed; implementation and human
  design review remain pending.
