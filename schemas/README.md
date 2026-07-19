# Schemas — data contracts

JSON Schema draft 2020-12. These files are the **source of truth** for every shared structure (ADR-0007). `packages/schemas` (created in M00) mirrors each as a Zod type; a round-trip test enforces parity.

## Conventions

- `$id`: `https://loadstone.local/schemas/<name>/v<major>` — bump major on any breaking change; add a line to the changelog below; update all dependent fixtures in the same change.
- IDs are prefixed ULIDs: `cs_` capture session, `ws_` workflow step, `pb_` playbook, `rl_` rule, `cx_` correction, `ec_` eval case, `ld_` load, `ap_` approval, `ar_` agent run.
- Timestamps: ISO 8601 UTC (`date-time`). Money: integer cents + `currency` (default USD). Enums are closed — extending an enum is a schema change.
- `additionalProperties: false` everywhere; forward-compat goes through explicit `meta` objects, not loose fields.
- PII/redaction: fields that may contain captured text carry `"x-redaction": "required"` — ingestion must run the redaction pass before persisting.

## Files

| Schema | Purpose | Written by | Read by |
|---|---|---|---|
| capture_session | Normalized recording (frames, input events, narration) | M01 ingester | M02 tagger |
| workflow_step | One tagged step of a session | M02 tagger | M02 playbook drafter, M05+ |
| playbook | Versioned SOP for one workflow | M02 (draft), human (edit) | agent runtime |
| rule | Atomic operating fact (registry entry) | M03 registry | agent runtime, judge |
| correction | Human override of an agent output | review UI (M06+) | M03 promotion, M08 flywheel |
| eval_case | Labeled example w/ frozen context | M02 export, M08 | eval harness (M04+) |
| load_state | Canonical load spine | M05 sync | all agents |
| approval | Staged action awaiting human decision | M06 queue | executors |

## Changelog

- 2026-07-16 v1 — initial contracts (all eight).
- 2026-07-16 v1.1 — rule: added `temporal` (bi-temporal validity), `provenance` (trust tiers + poisoning forensics), `performance` (ACE-style counters), `superseded_by`. Per L1 memory-layer research + ADR-0013. Non-breaking (all optional).
- 2026-07-16 v1.2 (audit patches, BREAKING) — approval: full-envelope `authorization_hash`, required `remote_precondition` (fingerprint + re-read), required `tenant_id`/`target_ref`, closed lifecycle if/then (M-F01/02/18). rule: `constraint` (executable form — narrative rules never authorize writes), `conflict_group` (T1), activation requires zero regressions + coverage + provenance + approver (M-F08/12/18). workflow_step: decide⇒judgment + criteria; non-automate⇒reason (M-F18). eval_case: target-schema binding + decision-context manifest hash + prompt/scorer versions (M-F06). NEW: agent_run, trace_event (M-F05/09) — schema count now 10.
