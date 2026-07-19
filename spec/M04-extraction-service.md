# M04 — Extraction service + eval harness

**Objective:** the model-powered core: unstructured input (email / PDF / spreadsheet) → schema-valid structured output with per-field confidence, rule-aware validation, and routing (auto / review / escalate) — measured by an eval harness that becomes the accuracy instrument for every later milestone (and the real Evaluator behind M03's backtest gate).

**Depends on:** M00, M03 (retrieval API). **Human prerequisites:** model API keys for `@live` smoke tests (CI runs fixture mode); Vooma contract-scope check before pointing this at order workflows RDS already licenses (HUMAN_DEPENDENCIES).

## Deliverables

`packages/extraction`:

- **Parser layer (deterministic first):** `.eml`/RFC822 (headers, body, attachments), PDF text layer (pdf.js class lib; no OCR in v1 — scanned PDFs route to review), XLSX (SheetJS). Output: normalized `SourceDoc {kind, text_blocks[], tables[], attachments[]}`.
- **Model client (`packages/modelclient`):** one interface, two providers (env-selected), `MODEL_MODE=fixture|live`; fixture mode replays committed request→response cassettes keyed by input hash; records cost + latency + model id per call into a `model_calls` table.
- **Extractor:** `extract(sourceDoc, targetSchema, ctx)`:
  1. render prompt from template + few-shot examples selected by workflow (committed under `prompts/`, versioned);
  2. call model, parse to Zod `targetSchema` — invalid → one repair retry → still invalid = hard `review` routing, never a crash, never a silent partial;
  3. per-field confidence: model self-report + heuristics (source-span found? field format valid?); optional second-provider cross-check on fields below threshold (config `crosscheck: true`) per ADR-0006;
  4. **rules validation:** `getRules(ctx)` → deterministic checks against extracted fields (e.g., customer default equipment, facility hours vs. windows); each violation → `flags[]` with rule_id;
  5. routing: all critical fields ≥ threshold & no critical flags → `auto`; else `review`; parser-level failure or unknown doc type → `escalate`.
- **Target schemas v1:** `order_intake` (customer, ref, stops w/ windows, equipment, mode, commodity, weight, sell rate if stated) and `carrier_invoice` (carrier, pro, amounts, accessorials) — as Zod schemas in `packages/schemas` + JSON Schema files added under `/schemas` (follow conventions; changelog entry).
- **Eval harness (`packages/evals`):** `runEvalSet(tag, pipelineConfig) → Report` — loads eval_cases, executes pipeline in fixture mode, scores: field-level accuracy (weighted by criticality), strict doc-level (all criticals correct), routing accuracy vs `expected_routing`, cost/doc, latency/doc; emits JSON + markdown report per run into `.reports/` (gitignored) with per-field diffs; implements M03's `Evaluator` interface.

## Acceptance tests

1. **Fixture accuracy gates:** committed set of ≥25 synthetic order-intake cases (mixed email/PDF/XLSX, incl. 3 adversarial: conflicting dates in body vs attachment, missing consignee, ambiguous equipment) → field accuracy ≥95% on critical fields, ≥90% overall, strict doc-level ≥80% — thresholds live in `eval.config.json`, failing = failing CI. *(These are fixture-set floors proving harness+prompt mechanics — real-workflow thresholds get set from RDS data later; do not conflate.)*
2. **Never-crash invariant:** malformed model output cassette → repair retry → `review` routing; property test: any cassette mutation still yields schema-valid pipeline result with routing ∈ {auto, review, escalate}.
3. **Routing correctness:** the 3 adversarial cases route `review`/`escalate` per their `expected_routing`; zero low-confidence silent `auto` (assertion: no auto result contains a sub-threshold critical field).
4. **Rules hook:** fixture rule "ACME always ships reefer" + intake doc omitting equipment → flag raised w/ rule_id and routing `review`; with rule absent → no flag (proves the check reads the registry, not the prompt).
5. **Provider swap:** same fixture subset passes with `PROVIDER=a` and `PROVIDER=b` cassettes; diff report between providers generated (drift visibility).
6. **Cost/latency ledger:** every extraction writes a model_calls row; eval report sums match row totals.
7. **Backtest integration:** M03 `backtest()` wired to the real Evaluator reproduces M03's fixture-evaluator verdicts on the same seed data (gate logic unchanged).
8. **`@live` smoke (excluded from CI):** 3 cases against each live provider; asserts schema-validity and cost logging only — never accuracy (non-deterministic).

## Out of scope

Writes of any kind, portal/browser input, OCR for scanned docs (route to review), the review UI itself (M06), auto-promotion of corrections (M08).

## Pitfalls

- Few-shot examples come from eval-case *training* siblings, never from regression/holdout splits (leakage test: assert no case_id overlap).
- Prompts are versioned artifacts: `prompts/<workflow>/vN.md` — a prompt change without a version bump fails a lint test; eval reports record prompt version (accuracy history stays interpretable).
- Fixture cassettes make CI deterministic — but cassette-reality drift is real: `@live` smoke weekly by hand until M09 shadow mode replaces it with production shadows.
