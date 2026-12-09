# Proposed confidence policy v1

Status: **Proposed for G1**, 8 December 2026. FOL-R05 / FOL-005; FR-EX-01,
FR-EX-05 and SRS §6. This specifies a design, not calibrated probabilities or
measured accuracy. Read with the [extraction contract](extraction-contract.md).

## Initial policy

Policy ID: `folio-confidence-v1`. Initial configured threshold: **T = 0.90**,
provisional until development evaluation. Use the same threshold for both tiers
and all field types. Configuration must explicitly supply T, a finite number in
inclusive `[0,1]`; the initial configuration should contain `0.90`. A missing or
invalid setting is an operational configuration error, not a silent fallback to
zero. Pin the policy and threshold to a processing generation and evaluation run.

The model supplies a numeric score in `[0,1]` for every extracted scalar in the
existing `{ value, confidence }` wrapper. Prompt meaning: estimate certainty that
this field faithfully represents the document; `0` means no confidence and `1`
means highest confidence. Scores are self-reports, not verified probabilities.
Do not derive confidence from arithmetic agreement or substitute a gateway score.
An unknown value is null with confidence zero and fails required-value rules.

For a schema- and rule-valid candidate with N line items, include all **8 + 4N**
scalar scores: supplier, invoice number, issue date, due date, currency, subtotal,
tax, total, and every description, quantity, unitPrice and amount on every item.
Compute the diagnostic minimum `c_min = min(all scalar scores)`. Automatic
approval requires `c_min >= T`. This is equivalent to checking every field; the
minimum is not a probability that the whole invoice is correct. Do not average,
weight by money, ignore descriptions, round scores or mask one weak item with many
strong ones. Do not add this derived minimum to the model extraction schema.

Report **all** below-threshold JSON Pointer paths with code C1, observed confidence
and configured threshold, e.g. `/lineItems/1/description/confidence`. Store policy
version and decision with the attempt. A larger item count can increase review
frequency under this conservative policy; measure this instead of relaxing it
implicitly for long invoices.

## Validation precedence and routing

| Candidate condition | Tier 1 | After Tier 2 |
| --- | --- | --- |
| Missing confidence, null/string/out-of-range score or malformed wrapper | S1; one Tier 2 repair | `NEEDS_REVIEW`; no further repair |
| Null value or failed structural/business rule, regardless of scores | One Tier 2 repair | `NEEDS_REVIEW` |
| All rules pass, any score below T | `NEEDS_REVIEW` directly; no Tier 2 | `NEEDS_REVIEW` |
| All rules pass, every score at least T | Eligible for `APPROVED` | Eligible for `APPROVED` |

Only evaluate C1 after structural/business validation passes. Missing confidence
is malformed extraction, not an ordinary low numeric confidence; never invent a
score to make it pass. A valid score of zero on a non-null value is structurally
valid but low confidence at the initial threshold. A missing configuration is a
separate operational problem. Persistence/fencing still gates outcome commit.

At T=0.90, a score of exactly 0.90 passes and 0.8999 fails. Arithmetic-valid totals
cannot override an uncertain invoice number or line-item description. Human
approval may override C1 only through an explicit audited decision on otherwise
valid values, as described in the extraction contract. Preserve model scores.

## Reproducible threshold calibration plan

This is threshold selection and a diagnostic calibration assessment; v1 does not
fit a probability-transform model or claim that 0.90 means 90% observed accuracy.

1. Start split preparation in G1/early G2 (FOL-019A). Before any prompt/model/
   threshold tuning, freeze the 20 checked held-out invoices and score a separate
   development subset; all 60 labels need not precede skeleton coding. Version
   the labelled manifest, matching/normalization rules and
   split membership. For the minimum 60-invoice corpus, reserve 20 for the frozen
   CI/held-out assessment and use the remaining 40 for development. Group copies
   and near-duplicate template variants to avoid crossing splits. Preserve the
   overall requirement of at least 40 generated invoices. No labelled invoice is
   a prompt example. Expand the corpus if a grouped split lacks representative
   formats, line counts or layouts.
2. Run the pinned pipeline, prompts, schema, models and deterministic rules on
   development documents. Cache both attempts where semantic repair is needed;
   never invoke Tier 2 merely because a trial threshold would route to review.
   Define the final candidate as valid Tier 1, otherwise the single Tier 2 result.
   Missing/failed/invalid results remain in invoice-level denominators.
3. Compare each extracted value with checked ground truth using the frozen
   evaluator, including missing/extra/misaligned items. For each tier and field
   group, report count, mean score and observed field accuracy in ten bins:
   `[0,0.1)`, ..., `[0.9,1]`. Empty bins are unmeasured, never 100% accurate. Report
   malformed/missing scores separately. This reveals overconfidence without
   pretending sparse bins prove calibration.
4. Sweep T over `0.00, 0.01, ..., 1.00` against cached final candidates. At each T,
   apply the exact all-field rule. Report auto-approved invoice count, all-fields-
   correct auto-approved count, incorrect auto-approved count, field accuracy
   among auto-approved fields, review count, and total input count. Auto-approval
   precision is correct auto-approved invoices divided by auto-approved invoices;
   coverage is auto-approved invoices divided by **all** development invoices.
   Precision with zero approvals is undefined, not 100%.
5. Proposed pilot selection rule: among thresholds with **zero observed incorrect
   auto-approved invoices and at least 10 auto-approved development invoices**,
   choose the greatest coverage; break equal-coverage ties with the highest T.
   These are provisional selection criteria, not extra SRS accuracy requirements
   or proof of a zero-error population. If none qualify, record insufficient
   evidence and keep 0.90 as an unvalidated pilot setting; do not claim calibrated
   automatic approval or silently lower the bar. Resolve with more development
   data or an explicit reviewed policy revision.
6. Freeze the selected T and all configuration, then assess on the held-out 20
   without retuning. Publish counts and per-tier/format/line-count breakdowns,
   field accuracy, all-fields-correct rate, straight-through rate, cost and latency.
   Keep failed invoices in overall metrics. Report small sample limitations and
   observed errors; G1 does not require any measured results.

The 20-invoice CI subset becomes repeated regression evidence once used routinely;
it must not become threshold-tuning data. If its errors drive a policy redesign,
use fresh held-out data for the next unbiased assessment. Threshold/model/prompt/
schema/preprocessing changes require a versioned comparison; apply the existing
20-invoice quality gate once tooling exists, retaining its >2 percentage-point
accuracy / >20% cost failure boundaries. No new performance claim is made here.

## Implementation and design checks

Use the same policy in worker and evaluation. Persist the threshold used so later
configuration changes cannot reinterpret an in-flight attempt. FOL-016 must test
all-field and nested-item minimums, equality, just-below-threshold scores, missing
and invalid confidence, high confidence with bad arithmetic, and low confidence
after Tier 2. The [synthetic fixtures](extraction-examples.json) supply design
examples, not model accuracy evidence or a replacement for future runtime tests.

G1 review should confirm the provisional 0.90 setting, minimum aggregation, split
plan and pilot selection criteria. Actual calibration and measured acceptance
belong to FOL-020/021; their absence does not leave the initial routing undefined.
