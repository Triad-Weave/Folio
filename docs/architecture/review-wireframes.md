# Proposed review wireframes

FOL-R06 / FOL-006 · G1 design deliverable · 8 December 2026.
Status: **Proposed, ready for human design review**, not an implemented UI or a
claim of mentor sign-off. All names, identifiers and values below are synthetic.
These low-fidelity layouts specify information and interactions, not visual styling.

## 1. Review queue

```text
+----------------------------------------------------------------------------------+
| Folio / Review queue                                   Signed in: Demo Reviewer    |
|                                                                                  |
| Invoices needing review (3)                                  [Refresh]            |
| Oldest pending first · Times shown in Asia/Colombo                                 |
|                                                                                  |
| Invoice / supplier       Needs attention             Pending since       Action   |
| -------------------------------------------------------------------------------- |
| INV-0012                 Total mismatch              08 Dec 2026 09:15   [Review]  |
| Sample Supplies          Needs review                                            |
|                                                                                  |
| INV-0013                 Low field confidence       08 Dec 2026 09:21   [Review]  |
| Example Stationery       Needs review · 2 fields                                  |
|                                                                                  |
| INV-0014                 Due date before issue date 08 Dec 2026 09:24   [Review]  |
| Sample Services          Needs review                                            |
| -------------------------------------------------------------------------------- |
| [Review oldest: INV-0012]                                     [Load more]          |
+----------------------------------------------------------------------------------+
```

Only `NEEDS_REVIEW` invoices appear here. **Proposed ordering:** ascending time
the current unresolved review episode began (`reviewPendingSince`), then immutable
invoice ID ascending for ties. This is not upload time or last-edit time. Refresh,
draft edits and another worker inspecting the invoice do not reset its position.
An authorized later generation entering review starts a new episode. The API
must apply the same total ordering across pages; timestamp storage is UTC and
display uses an explicitly labelled user timezone. The sample timezone is
illustrative, not a deployment-wide setting.

Rows show the display invoice number (fallback: stable Folio ID when absent),
supplier (or “Not extracted”), pending time and a plain-language issue summary.
Several issues show a count; opening the invoice reveals **all** reasons. The
row action has an accessible label such as “Review INV-0012”. Loading more
preserves the oldest-first order; no alternative default sort is introduced.

Queue states:

| State | What the reviewer sees / can do |
| --- | --- |
| Loading | “Loading invoices needing review…”; no misleading empty count |
| Empty | “No invoices need review.” and Refresh |
| Fetch error | “Could not load the review queue.” and Retry; retain any previously loaded rows labelled stale |
| Item already approved elsewhere | “This invoice is no longer awaiting review.”; refresh queue and offer the next pending item |
| Operational failure | `FAILED`/DLQ work is not mixed into this business review queue |

## 2. Invoice review: original beside editable extraction

```text
+----------------------------------------------------------------------------------+
| [Back to queue]  INV-0012 · Needs review                Demo Reviewer              |
| Pending since 08 Dec 2026 09:15 · Original: synthetic-invoice-0012.pdf              |
|                                                                                  |
| Needs attention: Total mismatch [Go to total]                                     |
| USD 100.00 subtotal + USD 10.00 tax = USD 110.00; extracted total is USD 170.00.     |
|                                                                                  |
| ORIGINAL INVOICE                      | EXTRACTED FIELDS                         |
| [Previous] Page 1 of 1 [Next]          | Field             Editable value  Score  |
| [Zoom -]  [Fit width]  [Zoom +]        | ---------------------------------------  |
|                                       | Supplier          [Sample Supplies] .95  |
| +-----------------------------------+ | Invoice number    [INV-0012        ] .95  |
| | Sample Supplies                   | | Issue date        [2026-12-01      ] .95  |
| | Invoice INV-0012                   | | Due date          [2026-12-31      ] .95  |
| | Issued 2026-12-01                  | | Currency          [USD             ] .95  |
| | Due    2026-12-31                  | |                                          |
| |                                   | | LINE ITEMS (editable; horizontal scroll)  |
| | Paper      2 x 20.00       40.00   | | Description | Qty | Unit price | Amount  |
| | Folders    3 x 20.00       60.00   | | [Paper]     | [2] | [20.00]    | [40.00] |
| |                                   | | [.95]       | .95 | .95       | .95     |
| | Subtotal                 100.00   | | [Folders]   | [3] | [20.00]    | [60.00] |
| | Tax                       10.00   | | [.95]       | .95 | .95       | .95     |
| | TOTAL USD                110.00   | | [Add item]      [Remove selected item]   |
| +-----------------------------------+ |                                          |
|                                       | Subtotal USD      [100.00]          .95  |
|                                       | Tax USD           [ 10.00]          .95  |
|                                       | ! Total USD       [170.00]          .95  |
|                                       |   Must match subtotal + tax within 0.01. |
|                                       |   Extracted: 170.00 · Correct to: 110.00 |
| ------------------------------------- | ---------------------------------------  |
| Source scores are model estimates.     | [Check corrections]                     |
| [View change history]                 | [Correct and approve] (blocked: 1 issue) |
+----------------------------------------------------------------------------------+
```

The original pane is the actual stored PDF/image, not a newly generated rendering
of extracted fields. PDF has page navigation and zoom; PNG/JPEG has zoom and
orientation-aware display. File access goes through the authorized application
boundary; no public object-storage URL or direct storage credential is exposed.
React-PDF is a preview choice only and does not define worker preprocessing.

All contract fields are editable, including all four scalars on every line item.
Add/remove controls support missed or spurious items; any edit revalidates the
whole revision. Keep rows in document order. Never recompute or silently replace
the extracted amount or total. Each scalar has its own **read-only** model score;
the bracketed scores under descriptions above are display chips, not inputs.
Currency is explicit; a bare `$` cannot disambiguate it. Empty/missing values
show “Not extracted” with a required-field reason, never a fabricated zero.

Every field issue appears next to the field and in a linked summary at the top.
Text and an icon carry the meaning without relying on color. Examples:

| Reason | Inline presentation |
| --- | --- |
| Total mismatch | “Subtotal 100.00 + tax 10.00 = 110.00; total 170.00 differs by 60.00. Allowed difference: 0.01 USD.” |
| Low confidence | “Model confidence 0.72 is below 0.90. Verify this value against the original.” |
| Reversed dates | “Due date 2026-11-30 is before issue date 2026-12-01.” |
| Missing due date/tax | “Not extracted. Required for approval; verify against the original.” |
| Missing confidence | “Model confidence was not returned.” Structural failure; do not insert a score to pass validation. |
| No candidate / preprocessing issue | Original remains visible with the safe preprocessing reason; no invented field values. Complete-result entry and any applicable structural constraints must follow the review contract before approval. |

Issues map internally to revision-scoped paths such as `/total/value` or
`/lineItems/1/description/confidence`. Technical paths need not be shown in the
normal reviewer flow. Selection scrolls/focuses the corresponding input; no
automatic source bounding-box highlighting is promised because the extraction
contract does not provide coordinates.

## Correction and approval flow

1. Reviewer opens an invoice and edits values while comparing the original. Keep
   initial extracted values and model scores available alongside the changed draft.
   The illustration changes total `170.00` to document-supported `110.00`.
2. “Check corrections” validates the complete draft with the shared schema and
   business rules and refreshes issue messages. Approval also performs server-side
   validation, so a stale client check never authorizes invalid data. Business or
   structural errors block approval and leave the invoice in review. Editing a
   field does not trigger another model call.
3. Once values pass, show the before/after change summary and the approval action:

   ```text
   Corrections ready: Total USD 170.00 -> USD 110.00
   All value and business checks pass.
   Approval will record your identity, these changes and the approval time.
   [Correct and approve]
   ```

   For a rule-valid invoice requiring only confidence review, show “Values verified
   against original; no corrections” and `[Approve verified values]`. Original low
   scores remain visible; the explicit human approval is the audited override of
   C1 only. Never require a reviewer to replace a model score with `1.0`.
4. During submission disable duplicate actions and show “Saving approval…”. Send
   the displayed revision token; server checks concurrency and atomically commits
   corrected values, `APPROVED` and audit evidence (authenticated reviewer identity,
   field paths, old/new values and timestamp). Identity is not a free-text input.
5. On success show the following state and remove the invoice from the pending
   queue. Keep the original and approved values readable. Do not automatically
   navigate away or add it to the evaluation dataset.

   ```text
   INV-0012 · Approved
   Approved by Demo Reviewer · 08 Dec 2026 09:32 Asia/Colombo
   Total: USD 170.00 -> USD 110.00                       [View change history]

   Dataset: Not added
   [Add approved invoice to labelled set]   (separate, explicit action)
   [Review next oldest]  [Back to queue]
   ```

Dataset promotion is one explicit action for an eligible generated/public sample.
It uses the approved revision and records provenance/version membership; repeat
clicks must not create duplicate entries. Success shows “Added to labelled set”
and disables repeat addition. Failure shows Retry without reverting approval.
Promotion must respect frozen evaluation splits and never silently alter an
existing CI baseline. Ineligible samples show an explanation, not an enabled
action. Reviewer promotion permission and local-account provisioning follow [architecture section 5](README.md#reviewer-authentication-and-authorization--proposed-v1); full API DTOs remain implementation work.

## Error, concurrency and accessibility details

- Failed validation: preserve draft, show every issue, focus the summary and keep
  the original visible. Truly absent required fields cannot be waived under v1.
- Stale revision: “This invoice changed while you were reviewing it.” Offer reload
  and comparison with the local draft; never overwrite another reviewer's revision.
- Network failure or ambiguous save: preserve draft and say “Approval not yet
  confirmed”; reload server state before resubmitting. Do not show success or
  create a second audit approval merely because the client retries.
- Original unavailable: show a document-load error and Retry, preserve the draft
  and block approval until the reviewer can inspect it. A corrupt source cannot
  be corrected by inventing document evidence.
- Leaving with edits: offer Stay or Discard draft. Drafts are local to this view
  in v1; no autosave or exclusive review lock is promised.
- Keyboard users can reach the document controls, issue links, fields and actions.
  Associate labels/errors with inputs; announce validation/save results. On narrow
  screens stack original above fields with a jump link between them; desktop keeps
  the requested side-by-side comparison. Detailed styling is deferred.

## Traceability and review status

| Requirement | Wireframe evidence |
| --- | --- |
| FR-RV-01 | Screen 1: oldest-pending ordering, deterministic ties and review action |
| FR-RV-02 | Screen 2: original beside all fields; summary plus per-field reasons and confidence |
| FR-RV-03 | Editable revision, complete validation, explicit approval and who/what/when history |
| FR-RV-04 | Separate one-action promotion on approved result, with success/failure feedback |
| SRS §6 / G1 | Both low-fidelity screens and their interaction states are present |

Checked against the [validation contract](extraction-contract.md),
[confidence policy](confidence-policy.md) and
[architecture](README.md#4-frontend-architecture). This is a document consistency
review, not human approval, usability testing or implementation evidence.
Local reviewer identity/permissions are now proposed in architecture section 5.
FOL-006 full API DTOs and formal design review remain open; FOL-017/018 must
implement and test the interactions described here.
