# Proposed extraction contract v1

Status: **Proposed for G1 review**, 8 December 2026. Addresses FOL-R01, FOL-R02, FOL-R05 and
FOL-004 (FR-EX-01–03); confidence routing supports FR-EX-04–05. This is a design
artifact, not an implemented worker, Zod package, Prisma model or approved policy.
The SRS requirements are recorded in the [architecture](README.md#extraction-contract);
representation, limits and tolerances below are proposed decisions.

## Artifacts and validation boundary

- [JSON Schema](extraction.schema.json): Draft 2020-12, version `folio-extraction-v1`.
- [Examples](extraction-examples.json): synthetic full candidates with expected
  structural, business-rule and routing outcomes; not labelled evaluation data
  and not prompt examples.

Parse one JSON object without coercion, defaults, stripping unknown properties or
silently repairing values. Validate the schema first, then all applicable business
rules, then confidence. Reject unknown keys at every object level. Enable `date`
format assertion in the schema validator; rule D1 independently checks actual
calendar validity because some validators treat formats as annotations.

## Field representation

Every extracted scalar is exactly `{ "value": ..., "confidence": ... }`.
Both keys are mandatory. Confidence is a JSON number in inclusive `[0, 1]`;
it is never a percent, string or null. A null value must have confidence `0`.
Missing wrappers/keys or missing confidence are schema failures. An explicit
null value preserves a missing observation but fails required-field rule R1.
No empty string, `"N/A"`, invented date, inferred tax zero or guessed currency
may substitute for an absent observation.

All fields listed below, including due date and every item scalar, are required
for automatic approval. Nullability describes the candidate envelope, not optional
business data. A genuinely absent due date therefore needs review after the single
repair opportunity; this conservative choice needs G1 approval.

| Field | Non-null value and proposed bounds |
| --- | --- |
| `supplier` | Supplier name string, 1–500 characters, no surrounding whitespace; no identity/address object |
| `invoiceNumber` | String, 1–200 characters, no surrounding whitespace; preserve leading zeros, case and punctuation |
| `issueDate`, `dueDate` | Gregorian `YYYY-MM-DD`, years 0001–9999; no timestamp or locale-dependent string |
| `currency` | One of `USD`, `EUR`, `GBP`, `LKR`, `JPY`, `KWD`; explicit initial supported code set, not all ISO currencies |
| `lineItems` | Array of at least one item, in document reading order; empty or unreadable list is `[]` and fails schema |
| `lineItems[i].description` | String, 1–2000 characters, no surrounding whitespace |
| `lineItems[i].quantity` | Nonnegative decimal string, at most 12 integer and 6 fractional digits; zero is allowed |
| `lineItems[i].unitPrice` | Same decimal representation and precision as quantity |
| `lineItems[i].amount`, `subtotal`, `tax`, `total` | Nonnegative decimal strings, at most 12 integer and 3 fractional digits; currency scale rule M1 also applies |

Decimal syntax has no sign, exponent, grouping separator, whitespace or leading
zeros except the integer `0`. Examples: `"0"`, `"12.50"`, `"0.125"`.
JSON numbers are forbidden for these values. Trailing fractional zeros are allowed
within scale; consumers preserve the original string and compare exact values.
Each item is an object containing only description, quantity, unitPrice and amount
wrappers. Containers and the schema version are metadata, not extracted scalars,
so they have no confidence. There is no aggregate confidence to override a field.

Use JSON Pointer paths, e.g. `/lineItems/0/amount/value` and
`/lineItems/0/amount/confidence`, for issues, UI and evaluation. Indexes are stable
within an immutable extraction revision, not identities across retries or edits.
Persist the revision alongside paths; a new attempt or reordered list creates a
new revision. Never use description text as an item identifier.

## Complete v1 rule catalogue

The schema plus this catalogue defines v1 acceptance. Collect every applicable
issue as `{ code, path, message }`, with a safe reason and no full payload. Skip
dependent calculations when an operand is null or invalid; retain the original
schema/required-field issue instead of throwing or treating missing values as zero.
If S1 fails, return structural issues and do not run business rules or confidence.
Otherwise run R1 and D1, then D2 only with two valid dates. Run M1 on each
non-null monetary value. Run A1 only when subtotal and every item amount are
non-null and pass M1; run A2 only when subtotal, tax and total meet those conditions.
An invalid total does not suppress an independently applicable A1 check. Run C1
only when no structural or business issue remains.

| Code | Deterministic check | Issue path |
| --- | --- | --- |
| S1 | Schema types, version, keys, bounds, decimal syntax, supported currency and per-field confidence must pass | Offending JSON Pointer |
| R1 | Every scalar value is non-null, including every item field and both dates | Missing field's `/value` |
| D1 | Both non-null dates are actual Gregorian calendar dates (including leap-year rules) | Date's `/value` |
| D2 | Due date is on or after issue date; equality passes | `/dueDate/value` |
| M1 | Item amounts and subtotal/tax/total have no more than currency scale fractional digits: JPY=0, KWD=3, USD/EUR/GBP/LKR=2 | Offending money field's `/value` |
| A1 | Exact sum of item amounts equals subtotal; tolerance zero | `/subtotal/value` |
| A2 | Absolute difference between subtotal + tax and total is at most one currency minor unit, inclusive | `/total/value` |
| C1 | After S1/R1/D1/D2/M1/A1/A2 pass, every scalar confidence is at least configured threshold T | Each below-threshold `/confidence` |

R1, A1, A2 and D2 instantiate the four SRS rule families. Other limits, the
currency set, D1/M1 and the precise tolerance are proposed contract details.
For A1/A2, parse strings into arbitrary-precision integers at the currency scale
by padding fractional digits; never use binary floating-point arithmetic. Do not
round extracted amounts into compliance. A2 allows a difference of 1 for JPY,
0.01 for USD/EUR/GBP/LKR, and 0.001 for KWD. Equality at the tolerance passes.
Quantity and unitPrice retain up to six places independent of currency scale.
No `quantity * unitPrice = amount` rule is introduced: source discounts and
rounding can make that equality invalid. Displayed line amounts are authoritative
inputs to A1, not recomputed products.

### Missing values, parsing and correction policy (FOL-R02)

| Situation | Required v1 outcome |
| --- | --- |
| Due date absent from document | Emit `{ "value": null, "confidence": 0 }`; R1 at `/dueDate/value`; skip D2. Never copy issue date or infer payment terms. One Tier 2 attempt, then review if unresolved. |
| Tax absent from document | Emit the same null wrapper; R1 at `/tax/value`; skip A2, but run A1 if its operands are usable. Never infer zero from silence or compute tax as total minus subtotal. |
| Explicit zero tax | Emit `"0"` (or a currency-scale-compatible zero string) with field confidence; R1 passes and A2 runs normally. |
| Missing wrapper or `value` key | S1, rather than synthesizing a null or default. |
| Unparseable or noncanonical number | S1 at that field's `/value`. Examples: `"12x"`, `"1,000.00"`, `"1e2"`, `"NaN"`, `"Infinity"`, empty strings and JSON numbers. Do not use prefix parsing, locale guessing, trimming or coercion to accept them. |
| Malformed JSON, including bare NaN/Infinity | S1 at the document root (empty JSON Pointer); record a safe parse reason and follow semantic repair/review routing, never throw an unhandled worker exception. |
| Structurally valid decimal cannot be converted by the implementation | Treat as an operational validator defect, not a new invoice rule or a reason to substitute zero. The specified bounded strings must be exactly representable with arbitrary-precision integers. |
| Reviewer edits any value | Revalidate the entire corrected revision, including dependent totals and dates, using the same schema and business policy version as that revision. Record the version with the audit event. |
| Reviewer submits an invalid correction for approval | Return structured issues and keep `NEEDS_REVIEW`; do not commit an approved revision, trigger another model repair or enqueue a delivery retry. Invalid drafts may be retained separately but are never approved results. |
| Reviewer approves valid values with low model confidence | Allow the explicit audited human decision; C1 gates automatic approval only. Preserve original model confidence and who/what/when evidence. |

A truly absent required due date or tax cannot be manually waived under v1.
The reviewer must supply document-supported data or leave the invoice in review;
never fabricate values merely to clear R1. Allowing absent dates/tax would require
an explicit versioned policy change, not a hidden reviewer override. This is a
conservative proposed product decision, not wording mandated by the SRS.

For nonnegative extracted values, differences may still be positive or negative:
A2 uses absolute difference in either direction. For USD subtotal `100.00` and
tax `10.00`, totals `109.99` and `110.01` pass; `109.98` and `110.02` fail.
Equivalent boundaries are ±1 JPY and ±0.001 KWD. A1 has no rounding allowance
for any currency. Even trailing zero digits beyond a currency's scale fail M1
(e.g. USD `"110.000"`); validation never silently rounds or rewrites them.

`quantity * unitPrice = amount` is **not enabled in v1**, including as an approval
blocker. Adding it later, even as a warning, requires a separately documented
product decision covering discounts, rounding, severity and routing; it must not
be labelled a mandatory FR-EX-03 rule.

Tax is one aggregate amount, including explicitly stated zero tax. v1 has no
tax breakdown, separate discounts, charges, credit-note signs or mixed currencies.
Do not drop or fold such data to make equations pass. Negative numbers and
unsupported codes fail S1; layouts that cannot be faithfully represented need
review, with an `UNSUPPORTED_LAYOUT` reason recorded outside the extraction
payload. This reason blocks automatic approval even if a lossy candidate would
otherwise pass; attempt the normal single Tier 2 repair before routing to review.

## Confidence, routing and review

The [confidence policy v1](confidence-policy.md) specifies an initial provisional
configured threshold **T = 0.90**, finite scores in `[0,1]`, minimum aggregation
over every scalar (including all four fields on every line item), and a concrete
development/held-out calibration plan. Compare `confidence >= T` without rounding.
The initial configuration explicitly supplies 0.90; absent/invalid configuration
is an operational error, never a silent approval default. Model-reported scores
remain uncalibrated until measured. Missing confidence fails S1 rather than being
imputed. Examples use the initial 0.90 setting.

- Schema or business failure at Tier 1: exactly one Tier 2 attempt.
- Schema or business failure after Tier 2: `NEEDS_REVIEW` with issues.
- Valid candidate with any confidence below T: `NEEDS_REVIEW` directly, no repair.
- Valid candidate with all confidences at least T: eligible for `APPROVED` after
  durable persistence and the architecture's claim/concurrency checks.

These are semantic outcomes, not queue delivery failures. Human correction uses
the same value/structural/business rules. Reviewer identity and changes belong in
the audit record; never overwrite model confidence with a fabricated `1` to enable
human approval. An explicit audited human decision can approve a low-confidence
but otherwise valid corrected revision. Original attempts remain immutable.

## Review decisions and implementation follow-up

G1 must review the conservative required due date, bounded strings/decimals,
initial six-currency set, exact subtotal and one-minor-unit total tolerance, and
unsupported layout policy. These choices make the proposal concrete; they are
not claims of mentor approval. Decimal strings avoid JavaScript number loss at
the cost of explicit parsing. Uniform wrappers avoid divergent parallel confidence
maps at the cost of larger payloads. A broad three-letter currency regex was
rejected because it admits codes for which v1 has no rounding policy.

FOL-012/015/016 should implement the same contract in shared Zod/rule code and
run these fixtures for worker, review and eval; any change must version the
schema/rule policy and use the required 20-invoice comparison once the evaluation
runner exists. This design check does not replace that future gate. No package
manager or Prisma migration is selected here.
