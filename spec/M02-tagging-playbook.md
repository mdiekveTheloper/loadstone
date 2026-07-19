# M02 — Tagging → playbook drafts + eval cases

**Objective:** the human-in-the-loop tagging pass that converts normalized sessions into the three artifacts everything downstream consumes: tagged `workflow_step[]`, a drafted `playbook`, and `eval_case[]` with frozen context. Model assistance is optional and must degrade to fully manual.

**Depends on:** M01. **Human prerequisites:** tagging time (2–3 hrs/wk) once real sessions exist; none for build.

## Deliverables

`packages/tagger`:

- **Timeline viewer/tagger** — local web app (plain Vite + React, no auth, localhost only): renders a session as a timeline (frames w/ thumbnails, OCR snippets, input-event ticks, narration lanes); operator drags step boundaries, fills the step form (action_type, systems, ambiguity, description, decision criteria, rule_candidates). Keyboard-first; a full session must be taggable in ≤ 1.5× its recorded duration.
- **Headless tagging path** — `applyTagScript(session, script.json)`: the same tagging operations as a JSON list, so tests (and later, models) tag without the UI.
- **Model-assist (optional, `MODEL_MODE=live`)** — `proposeSteps(session)`: LLM proposes step boundaries + labels from OCR/window/input-event structure; every proposal lands as `tagged_by: model` and must be human-confirmed (→ `model_confirmed_by_human`) before export. In `MODEL_MODE=fixture` returns committed golden proposals.
- **Playbook drafter** — `draftPlaybook(steps[], workflowKey)`: deterministic skeleton from tagged steps (ordered intents, systems, risk tiers from a static action_type→tier map, escalation_if required when ambiguity ≠ deterministic); optional LLM pass tightens wording (fixture mode: golden). Output: `status: draft`, provenance filled, semver 0.1.0.
- **Eval exporter** — `exportEvalCases(session, steps[], instances[])`: for each real workflow instance observed in the session, build an eval_case: input content_ref (scrubbed artifact into `fixtures/`), sha256 hash, `context_snapshot.frozen_at` = session time, market_rates snapshot hook (pluggable fetcher; fixture mode: static table), expected output entered by the tagger, per-field criticality.

## Acceptance tests

1. **Headless round-trip:** golden session + committed tag script → workflow_steps that validate and match golden output; every `decide` step has non-deterministic ambiguity + decision_criteria (schema + extra assertion).
2. **Coverage check:** exporter refuses to draft a playbook when tagged steps cover <90% of the session's active (non-wait) time — error names the uncovered spans.
2b. **Deletion review gate:** the tagging form requires a `disposition` per step (question-the-requirement pass BEFORE automation classification); playbook drafter EXCLUDES steps with `disposition: eliminate` and emits them into a `kill_list.json` sidecar (step, root cause, upstream fix) — the tagger cannot export a playbook while any step lacks a disposition. Test: fixture tag script with two eliminate-disposition steps (duplicate SAP re-entry; portal check obsoleted by EDI) → playbook contains neither; kill list contains both with reasons.
3. **Playbook validity:** drafted playbook validates; every step with risk_tier T2/T3 has `executor: agent_with_approval` or `human`; escalation_if present wherever source ambiguity ≠ deterministic; eval_set_ref points at exported cases.
4. **Eval immutability:** exported case's content_hash matches its content_ref; mutating the fixture file makes the verification test fail.
5. **Context freezing:** quoting-workflow eval case exports with market_rates snapshot populated from the (fixture) rates source at frozen_at — absent snapshot = export error for workflows flagged `rate_sensitive` in config.
6. **Degradation:** with `MODEL_MODE=fixture` and model-assist disabled entirely, the full manual path produces schema-valid identical-shape artifacts (golden).
7. **Rule candidates surface:** tag script containing rule_candidates strings → emitted in a `proposed_rules.json` sidecar (input to M03), each linked to its ws_ source.

## Out of scope

Rules registry persistence (M03), any agent execution, multi-user/auth, cloud hosting, auto-segmentation quality beyond "proposals a human confirms."

## Pitfalls

- The tagger UI is a tool, not a product — resist polish; keyboard speed and correctness only.
- Expected outputs entered during tagging ARE the spec (ADR-0011); the form must force per-field criticality selection, defaulting nothing.
- Scrub-on-export: any artifact copied into `fixtures/` runs the M01 redaction pass again (belt and suspenders).
