# Audit Findings Register — MOA Audits (R1: 2026-07-16 · R2: 2026-07-18)

## ROUND-2 CORRECTION NOTICE (read first)

Round 2 (report: `/Users/ankoncd/Downloads/loadstone-round2-adjudication-2026-07-18.md`; verdict: CORVETTE-IN-DISGUISE upheld; closure totals **0 CLOSED / 10 PARTIALLY-CLOSED / 4 NOT-CLOSED / 0 REGRESSION**) found that THIS REGISTER overstated round-1 remediation. Specific misstatements, owned and corrected:

- **M-F11 was falsely marked PARTIAL**: no geometry/coordinate/hash fields were ever added to capture_session.schema.json. Actual state: policy amended (ADR-0010), producer contract unchanged. → **NOT-CLOSED.**
- **M-F15 was falsely marked APPLIED**: AUDIT_BRIEF.md's "pilot is paid" line was not edited on 07-16. Corrected 07-18. → now genuinely closed at the artifact level; C2 remains unverified regardless.
- **M-F12 claim "encoded in ADR-0013" was false**: the narrative-rules prohibition lived only in a schema description. Added to ADR-0013 on 07-18. Constraint execution semantics (compiler, no-op rejection) remain **NOT-CLOSED**.
- **M-F21 was falsely marked APPLIED**: ADR-0014 was amended but AUDIT_BRIEF §6 and LAYER_RESEARCH still published a single B3. Both corrected 07-18. → closed.
- **T2/T3 "bench specs adopted" was overstated**: verdict criteria were adopted; full bench contracts (datasets, controls, variables, stopping rules) do not yet exist (R2-F13).

**All round-1 dispositions below are SUPERSEDED by the round-2 remediation table** (§3 of the R2 report). Standing rule going forward, per R2-F16: no register row may claim APPLIED without a proof path (file:line or probe result) and a verified-at date; the v2 patch work package (below) adopts the auditor's probe suite (`loadstone-r2-audit-evidence-2026-07-18/schema_probes.py`, 30 instances, 20 currently accepted) as its acceptance oracle — closure is claimed when the probe suite says so, not when the editor does.

## V2 CONTRACT PATCH — the standing work package (R2 five-change delta, items 1–2)

One dedicated session, one deliverable: schemas v2 with coherent `$id` bumps (R2-F01), closing ALL of: meaningless fingerprints/hashes/tenants (format+minLength+conditional requirements; fingerprint 'none' illegal for update ops), eval binding required-when-labeled + eval_set identity (R2-F05/06), executable-constraint validity + conflict enforcement, playbook T2/T3 executor invariants + source_step_ref (R2-F09), agent_run budget/lifecycle invariants (R2-F03), trace hash-chain requirements (R2-F04), load_state semantic minima, correction enrichment conditionals, plus M00 test rewrite (strict AJV pinned per R2-F14, fixture inventory derived from directory per R2-F08, production-invocation paths per R2-F07). Acceptance: `schema_probes.py` reports 0 of 30 adversarial instances accepted; strict-AJV compiles all schemas clean.

---

# Round-1 register (historical — dispositions superseded, see above)

**Verdict received: CORVETTE-IN-DISGUISE.** Accepted. M00 is BLOCKED until delta changes 1–4 are applied (tracked below). Process note: single valid proposer (CODEX) + adjudicator with executable schema probes — findings are verified but not ensemble-confirmed; a second independent single-model audit is queued to test convergence.

| ID | Sev | Finding (short) | Disposition | Status |
|----|-----|-----------------|-------------|--------|
| M-F01 | CRIT | expected_version is local, not remote CAS | ACCEPTED — approval schema + ADR-0005 amended: remote fingerprint, re-read before dispatch, read-back after | **APPLIED 07-16** |
| M-F02 | CRIT | Hash binds payload only, not action envelope | ACCEPTED — authorization_hash over full envelope; envelope immutable post-approval | **APPLIED 07-16** |
| M-F03 | CRIT | Allowlist filters after prohibited pixels persist | ACCEPTED — ADR-0010 amended: recorder-side pre-persistence allowlist is the primary boundary; ingestion = defense-in-depth; encrypted quarantine + purge receipts | **APPLIED 07-16** (policy; recorder config task in HUMAN_DEPENDENCIES — verify Screenpipe app-filter capability BEFORE Monday recordings) |
| M-F04 | HIGH | No dated critical path for 90-day claim | ACCEPTED — dated vertical-slice gates to TRACKING.md; Day-90 claim suspended until plan shows 30-day observation window | PENDING (Change 5) |
| M-F05 | HIGH | Missing shared contracts (agent_run, trace_event, source_doc, extraction_result…) | ACCEPTED — agent_run + trace_event schemas added now; source_doc/extraction_result/eval_set specced in M00 as package contracts pending schema graduation | **PARTIAL 07-16** |
| M-F06 | HIGH | eval_case doesn't freeze target schema / full decision context | ACCEPTED — target_schema_id/hash + decision_context_manifest_hash + prompt/scorer versions added | **APPLIED 07-16** |
| M-F07 | HIGH | No taint boundaries / injection fixtures in M04 | ACCEPTED — minimum L8 threat model = pre-M00 dependency; adversarial fixtures added to M04 acceptance | PENDING (L8 mini-run this week) |
| M-F08 | HIGH | Backtest gate insufficient vs poisoning (coverage, conflicts, approval) | ACCEPTED — rule activation now schema-enforces: zero regressions, positive coverage, provenance+trust, approver; conflict detection specced in M03 | **APPLIED 07-16** (schema) / M03 spec update PENDING |
| M-F09 | HIGH | L9 contradicts M00 (no run/trace model at first line) | ACCEPTED — agent_run/trace_event now M00 deliverables with replay test | **APPLIED 07-16** |
| M-F10 | HIGH | "Postgres = config change" false; no tenant_id anywhere | ACCEPTED — ADR-0009 amended: SQLite = RDS pilot only; tenant_id added to agent_run/trace now, remaining schemas at v2 before any external data; RLS migration test pre-Phase-2 | **PARTIAL 07-16** |
| M-F11 | HIGH | capture v1 strands future segmentation evidence | ACCEPTED — immutable hashed raw sidecar mandated (ADR-0010 amendment); v1 schema gains geometry/coords/ordering/hashes as optional now, required in v2 | **PARTIAL 07-16** |
| M-F12 | HIGH | Plain-English rules can't do deterministic validation | ACCEPTED — optional structured `constraint` object added; narrative-only rules may inform retrieval but never authorize/block writes (encoded in ADR-0013 note) | **APPLIED 07-16** |
| M-F13 | HIGH | Metrics instrumented after success claim | ACCEPTED — metric events into M00; baselines already in HUMAN_DEPENDENCIES week-one (unchecked → escalated to blocking) | PENDING (Change 5) |
| M-F14 | HIGH | Claims lack claim-level provenance | ACCEPTED — brief gets [claim-ID/tier] annotations pass; untested claims rewritten as hypotheses | PENDING |
| M-F15 | HIGH | Pilot-payment state contradicts itself | ACCEPTED — canonical state: **PROPOSED** (agreement sent 07-16, unsigned). AUDIT_BRIEF corrected. C2 stays unverified per T4 | **APPLIED 07-16** |
| M-F16 | HIGH | Month-6/9 prerequisites unscheduled | ACCEPTED — decision queued: schedule bounded capture-agent + tenant-isolation milestones OR revise gates to licensed capture + single-tenant | PENDING (Change 5) |
| M-F17 | HIGH | Bad-write recovery unverified | ACCEPTED — ADR-0005 amendment marks compensation UNPROVEN; M10 gate already requires throwaway-record proof; wrong-customer/wrong-stop/duplicate recovery drill added | **APPLIED 07-16** (ADR text) |
| M-F18 | MED | Schemas accept prohibited states (7 adversarial probes passed) | ACCEPTED — if/then invariants added: rule activation, approval lifecycle, workflow_step disposition/decide; remaining (load_state semantics, correction split, playbook T3) at v1.2b | **PARTIAL 07-16** |
| M-F19 | MED | Judge economics REQUIRES-BENCH | ACCEPTED — T2 bench spec adopted into L3 run design | PENDING (L3) |
| M-F20 | MED | Governance state stale (OSS survey exists; C25–C29 missing rows) | ACCEPTED — EVIDENCE_STATE.md queued; C25–C29 rows to ledger; OSS_SURVEY.md to be reviewed + reconciled | PENDING |
| M-F21 | MED | Bolide rubric conflates scaffolding with permanent safety | ACCEPTED — B3 split into B3a (capability scaffolding: deletable) / B3b (invariant controls: durable); ADR-0014 delete list now explicitly excludes authorization/provenance/isolation/retention/audit | **APPLIED 07-16** |
| M-F22 | MED | Pricing narrative fails own arithmetic | ACCEPTED — anchor prose to be replaced with per-workflow unit economics (payback threshold model) | PENDING |

**Tension verdicts adopted:** T1 FAIL (conflict groups + human resolution before activation → M03 spec), T2/T3 REQUIRES-BENCH (specs adopted into L3/L6), T4 not-clean-WTP (C2 stays unverified; related-party payment = budget evidence only), T5 portal ToS matrix before M07, T6 raw sidecar mandate, T7 second-person runbook drill before M10, T8 tenant-aware now + RLS test pre-Phase-2, T9 measure velocity on first two slices then re-date gates.
