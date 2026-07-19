# FULL-PROJECT AUDIT BRIEF — Loadstone / ZDIT Workflow-Automation Venture

**Version:** 1.0 · 2026-07-16 · Author: Michael Charles (ZDIT) with planning AI
**You, the reader, are an external auditor AI.** Your mandate: adversarially audit this entire project — strategy, architecture, every layer, every artifact — for cohesion and for "Bolide-ness" (defined in §6). You are NOT a cheerleader. A finding-free audit is a failed audit. Everything you need is in this document plus the attached files (§9).

---

## 1. The End Goal (audit everything against this)

**Near-term (90 days):** prove a capture→playbook→agent pipeline in production at RDS Capacity Solutions (~$68M gross-billings freight brokerage, Descartes Aljex TMS): ≥2 "proven playbooks" (≥ threshold accuracy on frozen eval sets for 30 consecutive days, maintenance <5 hrs/wk, ≥30% measured time reduction vs. recorded baselines).

**12-month:** ZDIT (Michael's company — NOT RDS) productizes the platform for mid-market brokerages ($20M–$150M gross billings): Month 6 = in-house capture agent + RDS case study with P&L numbers; Month 9 = 1–2 paying design partners; Month 12 = 3+ external customers, $10–25K MRR, 8-workflow playbook library, customer-N deployment ≤50% of RDS timeline. IP split is contractual: ZDIT owns platform; RDS owns its data/rules content + perpetual license.

**Architectural philosophy ("Bolide"):** build the system with the fewest load-bearing assumptions — one that improves automatically as AI models improve. Bet on data + evals + stable contracts; treat all scaffolding that compensates for current model weakness as scheduled-for-deletion (ADR-0014). The founder is solo, AI-leveraged, ~15–30 hrs/wk, with two other jobs. Every complexity choice must survive that constraint.

## 2. Business Context (compressed; full detail in attached brief)

- **Market:** enterprise vendors (Pallet: $70K minimum/workflow quoted to RDS directly; Augment: never replied to RDS — too small for their ICP) vs. $1K/mo single-workflow comm agents (Mentium's written proposal to RDS: POD agent, 15K emails + 1K call-min/mo, 30-day free trial, ROI guarantee) vs. BPO seats ($924–1,764/mo, RDS pays ~$1,500/PH seat). The middle — custom multi-system workflow agents at $1.5–4K/mo — is empty. Capture→agent tooling is commoditizing horizontally (Sola, Autotab, Power Automate); window ≈ 12 months.
- **Verification state:** Thesis Ledger Run 1 complete — C1 (≥1,500-firm ICP) REFUTED (segment is hundreds, not thousands); C2 (willingness-to-pay) unproven, price band is test-only; C3 revised. 21 claims + C25–C29 (inherited assumptions: broker persistence, product-vs-service, $70K anchor realness, automate-vs-eliminate, RDS generalizability) remain untested.
- **RDS ground truth:** Vooma already covers voice + track/trace/POD (small weekly volume slice); order intake, load build, quoting, invoice audit are open lanes. Pilot workflows: (1) spot-quote cockpit — operator quotes 500–600/day from customer portals; read-only. (2) Load build/posting — multi-system (Aljex+Greenscreens+BlueYonder+SAP) spreadsheet flow; staged writes. (3) Finance follow-up drafts. (4) Carrier rate-sheet→Aljex bridge. Consent for screen-only recording: secured. Pilot payment state: **PROPOSED** ($1,500/mo, 90 days, non-refundable — agreement sent 2026-07-16, unsigned; and per T4, related-party payment is budget evidence, never market willingness-to-pay).
- **Aljex API reality (drives safety architecture):** Live API is per-tenant REST; enforces minimal validation; NO record locking; per-customer response schemas; no sandbox. Hence: rules registry replicates UI-level validation; all writes read-verify-write with version checks + idempotency + payload-hash-validated expiring approvals.

## 3. Complete System Inventory (audit target)

**A. Eight architecture components:** 1 Ingestion (email/Graph, Aljex feed→data lake, portals-attended, files) · 2 Extraction (frontier models + few-shot; two providers; fixture-mode determinism) · 3 Playbooks (versioned structured SOPs from tagged captures) · 4 Memory (corrections log = canonical event substrate; rules = derived views) · 5 Execution + guardrails (risk tiers T0–T3; staged writes) · 6 Human loop + audit (approval queue; mandatory correction reasoning) · 7 Customer rules registry (atomic plain-English facts; taxonomy; backtest-gated lifecycle; bi-temporal + provenance fields) · 8 Load-state spine (canonical shipment entity, optimistic concurrency).

**B. Nine research layers (spec/LAYER_RESEARCH.md):** L1 memory substrate (COMPLETE — two independent fan-outs converged; ADR-0013/0014) · L2 retrieval · L3 reasoning/verification (Judge economics) · L4 write-safety · L5 capture→segmentation · L6 eval/backtest · L7 learning loop · L8 security/identity (cross-cutting) · L9 observability/ops (cross-cutting). L2–L9 not yet run.

**C. Eight data contracts (schemas/, JSON Schema 2020-12, Zod round-trip enforced):** capture_session, workflow_step (incl. disposition: automate/simplify/eliminate/keep-human), playbook, rule v1.1 (temporal validity, trust-tier provenance, ACE-style counters), correction (ground-truth vs enrichment split), eval_case (frozen context snapshots), load_state (versioned), approval (payload-hash, expiry, idempotency, compensating-action ref).

**D. Thirteen milestones (spec/):** M00 scaffold+CI+schema round-trip · M01 capture ingestion (allowlist, redaction, session split) · M02 tagging→playbook+eval export (deletion-review gate, kill list) · M03 rules registry + backtest gate · M04 extraction + eval harness (also M03's evaluator) — fully specced with executable acceptance tests. M05–M12 outlined: Aljex client read-only, email mining, approval queue+review UI, attended quote cockpit, corrections flywheel e2e, shadow mode, first approved write, metrics, hardening/handoff.

**E. Governance:** 14 ADRs (each with rationale; 0014 = the delete list with capability triggers) · Thesis Ledger (falsifiable claims, evidence tiers A–E, disconfirmation quotas) · Agent build protocol (one model builds a milestone end-to-end, second model reviews adversarially; 7 hard guardrails incl. no-live-writes-through-M09, no real data in fixtures) · Bolide test (§6) · HUMAN_DEPENDENCIES (consent, credentials, calendar) · deep-research verification program (10 runs + Run 11 assumptions audit).

## 4. Settled Decisions You Must Challenge Only With Evidence

ADR-0001 loop-not-platform (fabric extracted from working agents at M08+, never designed first) · 0002 portals attended + DOM-first (no unattended long-horizon computer use; OSWorld-2 long-horizon ≈20%) · 0003 no fine-tuning (context/playbook write-path; ACE +10.6% evidence) · 0004 backtest-before-commit for rules (zero regressions to activate) · 0005 risk-tiered staged writes (T2+ requires unexpired payload-hash-validated approval) · 0006 model-agnostic, 2 providers, multi-model only for low-confidence cross-check · 0007 JSON Schema = contract source of truth · 0008 builder/reviewer model separation · 0009 TypeScript monorepo, SQLite-first (Postgres = config change), no agent frameworks · 0010 capture = screen+input events, mic off (CIPA posture), allowlist at ingestion · 0011 eval set = the spec; frozen context; field-criticality weights · 0012 corrections separate ground-truth from enrichment; mandatory reason · 0013 atomic facts + SQLite, no memory engine, no LLM in write path; FTS5-before-embeddings gate · 0014 the delete list (4 registered deletions with triggers, reviewed each model generation).

**Disagreement protocol:** to challenge an ADR you must supply (a) evidence at tier A–C (regulator/filing > independent reporting > vendor disclosure; forums/anecdote = D; inference = E), (b) the specific condition under which the ADR fails, and (c) a concrete replacement. "I'd have chosen differently" is not a finding.

## 5. Current Evidence State

Done: 85-page market landscape absorbed; 3 competitor teardowns + full Pallet architecture reconstruction from public sources (their memory/reasoning/Forge/Continuous-Intelligence posts; CMS leak incl. unpublished SMB case studies and Memory-Bench: their memory layer lifts first-try accuracy 22%→62% across seven models); Ledger Run 1; L1 layer research (two-fan-out convergence); OSS survey prompt prepared (not yet run); firsthand vendor dataset (Pallet quote, Mentium proposal, Vooma contract scope, Augment silence). Pending: Ledger Runs 2–11; L2–L9; OSS survey; M00 start; recordings begin Monday; Pallet engineering call Thursday (intel: rule-conflict handling, judge economics, backtest mechanics, Aljex integration mode, failure taxonomy, FDE day-by-day, fine-tuning honesty).

## 6. The Bolide Test (scoring rubric — apply to every layer and the whole)

Score each 0–5: **B1 Free-rider** (improves automatically with better models — bets on data/evals/general methods, not handcrafted compensation) · **B2 Data survival** (all data remains usable if every engine is swapped) · **B3a Deletable capability scaffolding** (workarounds for current model weakness removable without migration; named triggers) · **B3b Invariant controls** (authorization, audit, isolation, retention, provenance, remote verification — durable by design; penalize their ABSENCE, never their permanence; per amended ADR-0014) · **B4 Stable interfaces** (contracts hold while implementations churn). Corvette tells: logic living in prompts instead of data; complexity added before its gate fires; compensations for weaknesses one model generation from extinction; components whose removal requires data migration; frameworks that own the control loop.

## 7. Audit Mandate — Ten Dimensions

1. **End-to-end cohesion:** trace the full data path (recording → session → tagged steps → playbook + eval cases → registry rules → extraction → validation → staged write → approval → correction → promoted rule → backtest → better extraction). Find every seam where two schemas/specs disagree, every field consumed but never produced (or vice versa), every implicit dependency not in a spec.
2. **Bolide scoring:** score all 8 components + 9 layers on B1–B4 with justification; identify the 3 least-Bolide elements and propose fixes.
3. **Schema cross-consistency:** field-level audit of all 8 contracts (IDs, enums, references, temporal fields); does approval.expected_version actually suffice for Aljex's no-locking problem? Does eval_case context freezing cover everything accuracy depends on?
4. **Sequencing & critical path:** is M00→M12 ordered for evidence-per-hour under a solo ~15–30 hr/wk constraint? What should be parallel, deferred, deleted? Where does the calendar (Aug 1 cutover, Monday recordings, 12-month window) collide with the plan?
5. **Security threat model:** attack the design — prompt injection via inbound email/portal content; memory poisoning despite the backtest gate (adversarial corrections below regression-visibility); approval-UI fatigue; credential blast radius; recordings store; egress. Map to OWASP LLM Top-10 + Agentic (ASI) categories. Verdict on L8's plan.
6. **Robustness/failure modes:** for each of the 8 components: what happens when it's wrong, slow, down, or lying? Verify every automated path has a manual fallback; find silent-failure paths; check compensating-action coverage (Aljex void/delete availability is UNKNOWN — flag downstream effects).
7. **Elasticity & unit economics:** token/cost model at 600 quote-preps/day + 100 load-builds/day; SQLite→Postgres and single-node→queue transitions; cost-elasticity via model routing; where does $500/mo/workflow API budget break?
8. **Business↔architecture alignment:** does the build actually serve the 12-month product goal (multi-tenant seams, capture-kit packaging, deployment-speed KPI ≤2 weeks, playbook library reuse)? Does anything serve only RDS in a way that traps the product? Conversely — does product ambition anywhere compromise the RDS pilot?
9. **Evidence integrity:** claims stated as fact anywhere in the artifacts that lack tier A–C support; vendor-reported numbers absorbed uncritically; places where the project's own anti-confirmation rules were violated.
10. **The contradiction hunt:** artifacts were written across many sessions. Find direct contradictions between brief ↔ ADRs ↔ specs ↔ schemas ↔ ledger (numbers, thresholds, sequencing, scope).

## 8. Known Tensions (we suspect these — adjudicate them; finding real answers here is high-value)

T1 Rules registry has **no conflict-resolution logic** (L1 flagged: what happens when two active rules contradict at retrieval time? trust-tier precedence is only a partial answer). T2 **Judge economics unresearched** (L3): verify-everything may be unaffordable at 600 actions/day; risk-tiered verification depth is asserted, not designed. T3 **Eval contamination**: are market-rate snapshots sufficient to freeze quoting context, or does correctness also depend on unfreezable state (carrier availability, fuel)? T4 **$1,500/mo pilot price** vs Mentium's $1,000 full-agent offer — is the willingness-to-pay evidence actually clean? T5 **Attended cockpit** still renders portal data in a non-portal UI — residual ToS exposure? T6 **Capture format vs auto-tagging future**: is capture_session v1 rich enough for L5's model-assisted segmentation, or will it need breaking changes (violating B3)? T7 **Solo bus factor** vs M12 handoff promise — is documentation-as-mitigation credible before revenue funds a second engineer? T8 **SQLite as event-substrate** under multi-tenant Phase 2–3 — where exactly is the migration cliff? T9 **12-month window** (capture commoditization + Pallet down-market machinery) vs. the 13-milestone ladder at solo velocity — does the math close?

## 9. Attached File Manifest (read in this order)

1. This brief. 2. `docs/PRODUCT_BRIEF.md` (strategy + market + full competitive appendix). 3. `docs/ADRS.md`. 4. `README.md` + `AGENTS.md` + `TRACKING.md`. 5. All of `schemas/` (+ README changelog). 6. `spec/M00`–`M04`, `spec/BACKLOG.md`, `spec/LAYER_RESEARCH.md`. 7. `docs/HUMAN_DEPENDENCIES.md`, `docs/GLOSSARY.md`. 8. `Thesis_Ledger.md` (Downloads). 9. `Deep_Research_Prompt_Thesis_Verification.md` (Downloads). If any file is missing from your context, list it as a gap — do not infer its contents.

## 10. Required Output Format

**(a) Verdict line:** BOLIDE / BOLIDE-WITH-FINDINGS / CORVETTE-IN-DISGUISE, one sentence of justification.
**(b) Bolide scorecard:** table — element × B1–B4 × justification (all 17 elements from §7.2).
**(c) Findings register:** minimum **15 findings**, of which ≥3 must be severity-CRITICAL (would cause production incident, legal exposure, or wasted-month rework) and ≥3 must challenge something this project treats as settled. Format per finding: `ID | Severity (CRITICAL/HIGH/MED/LOW) | Dimension (§7) | Artifact+location | Finding | Evidence/reasoning | Concrete patch (spec/schema/ADR edit text)`.
**(d) Tension adjudications:** T1–T9 each with a verdict and recommended action.
**(e) The one-page delta:** if you could change only five things before M00 starts Monday, what are they, in order, and why.

**Anti-sycophancy contract:** you are being evaluated on the durability of your findings, not their politeness. Praise is permitted only in the verdict line. If you cannot find 15 real findings, state which sections you could not falsify and why — do not pad with trivia. If you disagree with this brief's own framing (including the Bolide test itself), that is a finding; file it.
