# ADR-006 — One bounded image pipeline for invoice extraction

Date: 8 December 2026. Addresses FOL-R03; informs FOL-010/012/016 and PLT-12/13.
Status: **Image-based direction selected by the user**. Numeric limits, libraries
and gateway contract below are the concrete initial proposal for G1/platform
review. No implementation, benchmark, mentor approval or gateway acceptance is
claimed. The gateway model catalog must not be finalized before compatibility
checks below pass.

## Context and decision

PDF, PNG and JPEG are required inputs. A text-only PDF path cannot handle scanned
PDFs or image uploads uniformly. React-PDF remains a browser preview choice.

Use one worker pipeline: render every PDF page to an image; decode each PNG/JPEG
as one page; normalize both into bounded RGB PNG pages; send all pages in order
in one multimodal extraction request through the shared gateway. Reuse the same
normalized pages for Tier 2. No text-layer extraction, OCR engine, native PDF
submission, page selection, tiling, deskewing or enhancement fallback in v1.
Visual reading is the selected model's responsibility. One document represents
one invoice; do not split batches into independently approved page invoices.

The proposed implementation is a worker-owned isolated Node child process using
`pdfjs-dist` with a compatible Node canvas adapter for PDF rendering, and `sharp`
for PNG/JPEG decoding and normalization. It is not a new platform service.
Pin compatible runtime, renderer, canvas, codec and font asset versions when
FOL-008/012 introduce tooling; record them in the preprocessing version. PDF.js
documents page viewports, rotation and Node examples; Sharp documents decode
pixel limits and bounded resizing. These capabilities still need integration
testing in the worker image. [PDF.js examples](https://mozilla.github.io/pdf.js/examples/),
[Sharp constructor](https://sharp.pixelplumbing.com/api-constructor/),
[Sharp resizing](https://sharp.pixelplumbing.com/api-resize/).

## Initial resource contract: `folio-pages-v1`

All limits are inclusive. MiB means 1,048,576 bytes. These are product limits,
not claims about model limits or measured throughput.

| Resource | Limit and behavior |
| --- | --- |
| Original upload | 10 MiB per document; stream-count at intake, verify detected PDF/PNG/JPEG content, not just extension or supplied MIME |
| PDF pages | 1–10; inspect count before rendering; include every page, including blank pages; never truncate |
| PNG/JPEG frames | Exactly one; reject animated/multiframe input rather than silently selecting the first frame |
| Source raster dimensions | At most 40,000,000 pixels and 20,000 pixels on either edge; inspect headers before decode and enforce decoder pixel limit |
| Output per page | Longest edge at most 2,048 pixels, at most 4,194,304 pixels; preserve aspect ratio, no crop or upscaling of raster uploads |
| PDF render scale | Target 144 DPI but reduce scale to fit the output bound before allocating the canvas |
| Encoded page | Lossless RGB PNG, at most 16 MiB; reject if exceeded, no adaptive quality/resolution retry |
| Total encoded pages | At most 32 MiB per document before base64 |
| Serialized gateway body | At most 45 MiB, including base64, prompts, schema and JSON framing; check actual byte size before sending |
| Preprocessing concurrency | One active document and one decoded/rendered page at a time per worker |
| Preprocessing execution | 30 seconds wall time per document; 512 MiB child-process RSS hard limit; kill and clean up on limit |
| Worker envelope | Initial 1 GiB memory limit including child, request serialization and worker; 128 MiB temporary workspace quota per active document |

The TypeScript heap flag alone does not constrain native decoder/canvas memory.
FOL-012 must implement an OS-enforced process memory limit within the worker's
deployment allocation (or an equivalent bounded execution mechanism), not merely
assume that pixel limits bound all PDF parser allocations. Confirm the envelope
against the shared laptop resource budget before deployment. Do not increase
worker concurrency independently of memory and gateway budget measurements.

## Ordered preprocessing steps

1. Read the original by trusted object reference. Keep the original unchanged;
   deduplication remains based on original bytes. Recheck type and size in worker.
2. Inspect document metadata in the bounded process. Reject encrypted/password
   protected PDFs, empty/invalid page counts, malformed files, unsupported frames
   and nonfinite/zero page dimensions. Do not execute document scripts, resolve
   document-supplied URLs or fetch external resources. Bundle renderer fonts/assets.
3. For PDF, obtain each page's rotation-aware viewport at scale 1. Set scale to
   `min(2, 2048 / max(width, height))`; floor final dimensions, minimum one pixel,
   and verify the pixel bound before allocation. Render the full visible page
   including ordinary printed annotations; ignore interactive actions. Validate
   font, transparency and annotation appearance in the integration corpus.
4. For PNG/JPEG, apply EXIF orientation, convert to sRGB, flatten alpha onto white,
   then resize inside 2048 × 2048 with no enlargement or cropping. For PDF output,
   apply the same sRGB/white-background normalization. Remove metadata from derived
   PNGs. Release each bitmap/decoder before processing the next page.
5. Write pages to the quota-limited temporary workspace. Check encoded page,
   document and final request byte limits. Complete **all** pages before making a
   model request; no partial-document extraction on a failed page.
6. Persist a complete private derived-page manifest only after all pages succeed.
   Include original reference, preprocessing version, ordered page references,
   one-based page number, dimensions, MIME, byte lengths and SHA-256 per page.
   Keep the manifest outside the extracted invoice schema. Guard manifest commits
   with the architecture's claim/generation checks; partial artifacts are not usable.
7. Construct the gateway request from this manifest. Tier 2 and delivery recovery
   reuse the same complete versioned pages. Regeneration is allowed only with the
   identical pinned preprocessing version; never silently change preprocessing
   mid-attempt. Clean temporary files on success/failure and reclaim abandoned
   partial artifacts using the storage orphan policy to be implemented.

## Gateway input contract and model-catalog dependency

Proposed shared-gateway interface: OpenAI-compatible chat completions with a fixed
system instruction and user content comprising a task instruction, then alternating
`text` page markers (`Page 1 of N`, etc.) and `image_url` entries whose URL is
`data:image/png;base64,...`. Send all N images in one request, with `detail: high`.
Do not send source PDFs, extracted text layers, public object URLs or provider
credentials. User image bytes are data, never tool instructions. This syntax is
documented by [LiteLLM's vision interface](https://docs.litellm.ai/docs/completion/vision);
that documentation does not establish compatibility for our gateway deployment.

The model returns one invoice candidate conforming to the
[extraction contract](../architecture/extraction-contract.md). Provider-native
schema enforcement is optional; the shared runtime schema and business validator
remain mandatory. Incomplete/truncated output is an invalid attempt, not a
partially accepted invoice. No page-by-page LLM merging is introduced.

Before finalizing either tier's catalog entry, record and verify:

| Required catalog evidence | Acceptance condition |
| --- | --- |
| Gateway deployment and alias | Both tier aliases are allow-listed and reachable with the Folio project key; no provider bypass |
| Vision payload | PNG base64 data URLs, high detail, ordered multiple images and at least 10 images/request work through the actual gateway adapter |
| Transport limits | Gateway, ingress and provider accept the full Folio body envelope, including a 45 MiB request; no silent page dropping or parameter stripping |
| Context and output limits | Worst-case 10-page image token accounting plus pinned prompt/schema and configured output allowance fit the model context; record actual output-token limit |
| Structured extraction | Digital PDF, scanned PDF, PNG, JPEG and a 10-page cross-page invoice produce a single parseable candidate with confidence on every field |
| Usage and cost | Record image/text input accounting, output tokens, measured cost, retries and latency; missing usage is explicit, not a fabricated zero |
| Repair compatibility | Tier 2 accepts exactly the same page payload plus bounded repair issues; it does not require a different resolution or native PDF input |
| Failure behavior | Unsupported payload/configuration is visible; timeouts, budget rejection and transient errors follow shared gateway/queue policy |

The catalog must record model/version, gateway/adapter version, context and output
limits, image count/body limits, detail mode, current pricing source/date and
measured evidence. If either model cannot meet this contract, change the candidate
model or explicitly version/review the Folio limits before catalog approval.
Do not silently downsample, omit pages or add OCR to accommodate a model.
This is a Folio requirement for the platform discussion, not authorization to
change shared services or contact collaborators.

## Failure classification

- Intake detects oversized or unsupported content before invoice/outbox commit:
  reject the request with a specific reason; no processing job. Other intake
  durability and orphan cleanup rules still apply.
- Worker detects a deterministic content/limit problem (encrypted/corrupt PDF,
  too many pages, source/output size limits, or preprocessing timeout/RSS cap):
  commit `NEEDS_REVIEW` with `PREPROCESSING_*` reason and no candidate, then ack.
  Do not spend Tier 1/Tier 2 calls on bytes that could not be prepared. Reviewer
  sees the original and explanation; do not invent an extracted result.
- A transient object-store error or unexpected worker crash is operational:
  preserve delivery retry/backoff and five-failure parking. A reproducible
  document limit is not a repeated queue failure. Distinguish enforced child
  limits from an unexplained worker/container crash.
- Prepared but visually unreadable pages still use normal extraction validation,
  confidence and the single semantic repair policy. No separate OCR fallback.
- No preprocessing error allows automatic approval. Reviewer corrections still
  require a complete valid revision and audit under the extraction contract.

## Consequences, alternatives and verification

Rasterization preserves layout across all three formats and makes the two tiers'
inputs comparable. It sacrifices selectable PDF text and can lose tiny print at
2048 pixels. Lossless PNG avoids another lossy compression step but increases
transport size. Ten pages at the maximum RGBA canvas size would require 160 MiB
of pixel buffers alone; sequential rendering retains only one such canvas (16 MiB),
although parser/decoder/native allocations and request copies need the larger
process/worker envelopes. Base64 expands bytes by roughly one third: 32 MiB of
pages needs approximately 42.67 MiB before JSON/prompt overhead.

Image token counts are model-dependent; pixel limits are not a token or cost
guarantee. All-page requests may increase latency and cost, including the full
second call on repair. Measure preprocessing time separately from gateway time,
peak RSS, original/page/request bytes, page count and end-to-end cost. Recheck the
existing 30-second median and USD 0.02 average targets; the 30-second preprocessing
cap is a maximum safety bound, not a claim that the latency target is met.

Rejected alternatives: PDF text plus OCR creates multiple extraction paths and
layout reconciliation; provider-native PDFs tie the input contract to a narrower
model/gateway feature set; advanced OCR/tiling adds tuning and calls before a
baseline exists. Revisit only with measured failures and a versioned decision.

FOL-012 acceptance coverage must include digital/scanned/mixed multipage PDFs,
PNG alpha, JPEG EXIF rotation, blank pages, small type and cross-page totals;
boundary and over-limit size/page/pixel cases; encrypted/corrupt PDFs; decode
bombs; time/RSS termination; no partial model call; ordered manifest reuse after
worker kill; and both real gateway tier aliases. Use generated/public samples
only. These are required future checks, not completed tests.

Initial implementation estimate: 6–10 hours plus gateway compatibility and quality
measurement; replaces the previous assumption that extraction integration alone
would take about two hours. No packages or services are installed by this ADR.
