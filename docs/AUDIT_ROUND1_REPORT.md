# Round-1 Audit Report (archived verbatim) — MOA, 2026-07-16

**Verdict: CORVETTE-IN-DISGUISE** — "the data/eval thesis is Bolide-like, but the current pre-M00 design has unrebutted CRITICAL defects in write authorization, remote concurrency, and capture privacy that make the planned production path unsafe."

**Audit basis:** live working tree on master (not an immutable-commit audit); all §9 manifest artifacts present and read; pre-M00 (spec/architecture audit, not code). **Process fact: one valid proposer (CODEX); other MoA references were process advisories, not artifact audits. CONFIRMED=0, CONTESTED=0, UNIQUE=22 — every retained finding independently checked by the adjudicator against artifacts.**

**Executable schema probes (JSON Schema 2020-12) — the seven adversarial instances that the v1 schemas ACCEPTED (now committed as required invalid fixtures per M00 test #0b):**
1. Expired executed T2 approval with no approver, target, version, or execution record
2. Active rule with zero cases and 99 regressions
3. Invalid-semantic load: duplicate stop sequence and negative rate
4. Eval case with /etc/passwd as content_ref, fake hash, no context, empty criticality
5. missing_rule correction with no enrichment
6. Deterministic decide step ending before it starts
7. Active T3 playbook executed directly by an agent

## Decisive gates
1. Write-safety: **FAIL** (expected_version is local, not remote CAS; hash excludes operation/target/version/tenant/tier/expiry)
2. Capture-privacy: **FAIL** (allowlist filters after prohibited pixels persist; retention optional; enforcement deferred)
3. Contract-integrity: **FAIL** (schemas don't enforce stated safety invariants)
4. Security/observability: **FAIL** (L8/L9 are outlines; M00 lacked threat model and day-one instrumentation)
5. 90-day evidence: **REVIEW** (no dated critical path showing both workflows measurable by Day 60)

## Round-1 Bolide scorecard (B1 free-rider / B2 data survival / B3 deletable / B4 stable interface — pre-B3a/B3b split)

| ID | Element | B1 | B2 | B3 | B4 | Note |
|----|---------|----|----|----|----|------|
| B01 | Ingestion | 3 | 2 | 2 | 2 | media integrity, pre-capture filtering, segmentation context incomplete |
| B02 | Extraction | 4 | 3 | 3 | 2 | SourceDoc/result/cassette not stable shared contracts |
| B03 | Playbooks | 2 | 3 | 2 | 2 | no source-step/target-schema binding; safety rules in prose |
| B04 | Memory/corrections | 4 | 4 | 4 | 3 | strongest Bolide bet; evidence fields not conditionally required |
| B05 | Execution+guardrails | 1 | 3 | 2 | 1 | authorization/concurrency interfaces unsafe |
| B06 | Human loop+audit | 2 | 4 | 2 | 2 | RBAC, transitions, queue capacity, fatigue controls absent |
| B07 | Rules registry | 3 | 4 | 3 | 2 | executable semantics and conflict resolution missing |
| B08 | Load-state spine | 1 | 3 | 1 | 2 | local versioning ≠ remote concurrency; RDS/Aljex assumptions leak in |
| B09 | L1 memory substrate | 4 | 5 | 4 | 3 | best layer; "complete" overstated re: conflicts/poisoning |
| B10 | L2 retrieval | 3 | 4 | 3 | 2 | M03 freezes behavior before L2 defines the retrieval contract |
| B11 | L3 reasoning/verification | 3 | 3 | 2 | 1 | judge policy/calibration/latency/economics undesigned |
| B12 | L4 write safety | 1 | 3 | 2 | 1 | remote fingerprinting, compensation, read-back missing |
| B13 | L5 capture→segmentation | 4 | 2 | 2 | 1 | v1 doesn't preserve enough structured evidence for re-derivation |
| B14 | L6 eval/backtest | 4 | 4 | 3 | 2 | expected shape and decision context not fully frozen |
| B15 | L7 learning loop | 4 | 4 | 3 | 2 | zero-observed-regressions ≠ complete poisoning defense |
| B16 | L8 security/identity | 0 | 1 | 0 | 0 | outline only; no implementable contracts |
| B17 | L9 observability/ops | 1 | 2 | 1 | 0 | no global agent_run or replayable trace contract |

Least-Bolide: B16, B17, B05/B12.

## Findings register (merged, 22)

CRITICAL: M-F01 expected_version not remote CAS (patch: remote fingerprint + re-read + abort-on-mismatch + read-back) · M-F02 hash binds payload only, not action envelope (patch: full-envelope authorization_hash, immutable post-approval, closed lifecycle) · M-F03 allowlist acts after prohibited pixels persist (patch: recorder-side pre-persistence allowlist, denied-window metadata only, encrypted quarantine, mandatory retention, purge receipts).

HIGH: M-F04 no dated critical path for 90-day claim (downgraded from CRITICAL: durations not fixed; M09 shadow can precede M10) · M-F05 missing shared contracts (agent_run, eval_set, source_doc, extraction_result, staged_action, model_call, trace_event, rule_event) · M-F06 eval case doesn't freeze target schema, hashed context, prompt/scorer versions; "training siblings" unsupported by splits · M-F07 L8 not deployable; M04 puts untrusted content in model path w/o taint boundaries/egress/injection tests (LLM01/02, ASI01/02/03) · M-F08 backtest gate incomplete vs poisoning (optional provenance; no coverage/conflict/approval requirement) · M-F09 L9 contradicts M00 (no run/trace model; no causal chain) · M-F10 "Postgres=config change" false; no tenant_id anywhere; SQLite single-writer · M-F11 capture v1 strands segmentation evidence (no frame hashes, geometry, coordinates, ordering, OCR provenance; frame_ref optional) · M-F12 plain-English rules can't do deterministic validation (patch: structured constraint; narrative never authorizes writes) · M-F13 metrics instrumented after success claim (baselines unchecked; M11 too late) · M-F14 material claims lack claim-level provenance (untested claims stated as fact) · M-F15 pilot-payment state contradicts itself (PROPOSED vs paid) · M-F16 Month-6/9 prerequisites (native capture, multi-tenancy) unscheduled · M-F17 bad-write recovery unverified (void/delete unknown; ADR-0005 overstated).

MEDIUM: M-F18 schemas accept prohibited states (7 probes above) · M-F19 judge economics REQUIRES-BENCH (original math pooled per-workflow budgets — reduced from HIGH) · M-F20 governance state stale (OSS_SURVEY.md exists but brief says not run; Run 11 vs "ten runs"; C25–C29 missing ledger rows) · M-F21 Bolide rubric conflates temporary scaffolding with permanent safety (patch: B3a/B3b split; delete list must exclude authorization/provenance/isolation/retention/audit) · M-F22 pricing narrative fails own arithmetic ($18–48K/yr = 25.7–68.6% of $70K; 1.5 BPO seats support only $1,386–2,646/mo; $4K needs 2.27–4.33 seats).

## Tension adjudications
T1 FAIL (conflict groups + temporal-overlap detection + precedence + human resolution required) · T2 REQUIRES-BENCH (1,000 quote + 200 load-build frozen cases; 5 routes; accuracy/latency/cost; ≤$500/mo/workflow incl. retries) · T3 REQUIRES-BENCH (200 historical quotes: snapshot-only vs full decision-time context; pass = no critical flips, ≤1pt strict-doc loss) · T4 related-party payment ≠ market WTP (C2 stays unverified) · T5 unresolved (portal-by-portal terms matrix + permission/counsel before M07) · T6 v1 insufficient as sole durable artifact (hashed raw sidecar) · T7 documentation alone insufficient (second-person runbook drill before M10) · T8 SQLite pilot-OK, not multi-tenant (tenant identity now; Postgres/RLS test before external data) · T9 plan doesn't close on available evidence (measure velocity on first two slices, then re-date gates).

## Five-change delta (round 1)
1. Replace write-authorization transaction (envelope hash, fingerprint, read-back, closed transitions) — retires F01/F02, most of F17/F18
2. Privacy before persistence + versioned capture evidence (recorder allowlist, retention/purge, raw sidecar, geometry/ordering/provenance) — retires F03/F11
3. Minimum L8/L9 control plane into M00 (identity scopes, egress, trace lineage, budgets, incident→eval) — retires F05/F07/F09, part of F13
4. Repair eval + rule semantics before Zod mirrors (target-schema binding, context manifest, constraints, conflict sets, schema invariants) — retires F06/F08/F12/F18
5. Dated vertical evidence gates replacing horizontal roadmap — retires F04/F13–F16/F19/F20/F22

**Final gate: DO NOT START M00 against the v1 schemas. Apply changes 1–4 first; change 5 before preserving the 90-day claim.**

---
*Remediation status per finding: see AUDIT_FINDINGS.md (same date). Schema patches landed as v1.2; ADRs 0005/0009/0010/0014 amended; agent_run/trace_event added; M00 control plane + tests #0/#0b added.*
