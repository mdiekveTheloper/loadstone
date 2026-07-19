# Layer Research Program — Prove Each Layer, Build the Bolide

**Purpose:** granular research per architectural layer, so every load-bearing choice in the production build is (a) evidence-backed against what exists, and (b) positioned to improve automatically as models improve. Output of each run = an ADR patch proposal (confirm, amend, or replace) + a bench spec (falsifiable experiment on RDS-shaped fixtures). One run per session; results update ADRS.md, never bypass it.

## The Bolide Test (decision criteria for every layer)

A design is Bolide-class when:
1. **Free-rider:** it gets better automatically when models improve (bet on data + general methods, not handcrafted compensations for current model weaknesses).
2. **Data survival:** its data remains fully usable if every component around it is swapped (schemas outlive engines).
3a. **Deletable capability scaffolding:** workarounds for today's model limitations can be removed without migration when capability arrives (triggers named).
3b. **Invariant controls (amended per ADR-0014 / audit M-F21):** authorization, audit chains, isolation, retention, provenance, and remote verification are durable by design — a layer is penalized for LACKING them, never for keeping them.
4. **Stable interface, churning implementation:** the contract other layers depend on does not change when the internals do.

Corvette tells: logic encoded in prompts instead of data; embeddings/complexity added before entity filtering fails; multi-step compensations for reasoning gaps a model generation will erase; any component whose removal requires a data migration.

## Runs

**L1 — Memory/rules substrate** (COMPLETE 2026-07-16 — two fan-outs converged; results in ADR-0013/0014; rule.schema v1.1 patched with temporal/provenance/performance fields. Headline: no engine beats atomic facts + SQLite at our scale; corrections log = canonical event substrate; FTS5-before-embeddings gate; delete list registered.) Atomic-facts registry (current design) vs. temporal knowledge graphs (Zep/Graphiti-class) vs. tiered agent memory (Letta/MemGPT-class) vs. extraction pipelines (Mem0/LangMem-class) vs. context-engineering write-paths (ACE-class). Key questions: conflict resolution and precedence; bi-temporal validity (when true vs. when learned); decay/staleness; episodic vs. semantic split; append-only event log as substrate with derived views. Deliver: schema patch proposal for rule.schema + memory event model; embeddings go/no-go gate.

**L2 — Retrieval & context assembly.** Entity-filtered exact retrieval (current) vs. semantic vs. hybrid; when embeddings earn their complexity (trigger metric, not fashion); reranking; context budgets per action; retrieval evals. Deliver: retrieval interface contract + the "embeddings gate" (measurable failure of entity filtering required before adoption).

**L3 — Reasoning & verification.** Judge patterns (rule-application checking vs. output fluency), risk-tiered verification depth, cross-model consensus economics, confidence estimation that actually calibrates. Deliver: verification policy per risk tier with cost/latency budgets.

**L4 — Execution & write-safety.** Approval-queue patterns, idempotency, compensating actions, durable execution (when Temporal-class earns admission), shadow-mode design. Deliver: confirmation or amendment of ADR-0005 with production evidence.

**L5 — Capture → segmentation.** Instrumented capture formats, GUI-understanding SOTA and trajectory, auto-tagging graduation criteria (when model proposals hit >90% boundary acceptance), capture-format design for future auto-segmentation. Deliver: capture format v2 spec aimed at the auto-tagging future.

**L6 — Eval & backtest.** Frozen-context eval design (market-rate snapshots), replay harnesses, drift detection, regression-set economics (how many cases per workflow before diminishing returns), LLM-judge calibration against human corrections. Deliver: eval harness spec upgrade for M04.

**L7 — Learning loop.** Correction→rule promotion mechanics, poisoning guards, cross-workflow generalization, and the fine-tuning re-entry condition (what evidence would ever justify reversing ADR-0003). Deliver: flywheel policy doc.

**L8 — Security & identity (cross-cutting).** Threat-model the whole pipeline against OWASP LLM Top-10 + OWASP Agentic Security (ASI) categories: prompt-injection defense-in-depth (untrusted content zones — inbound email/portal text is never concatenated with instructions; spotlighting/delimiting patterns), per-agent least-privilege credentials and tool allowlists, egress control (agents reach only allowlisted endpoints), secrets isolation, memory-poisoning gates (ADR-0013), audit completeness, and the RDS-specific surfaces: Aljex write credentials, Graph API scopes, recordings store. Deliver: threat model doc + security checklist per milestone + pen-test plan for M09.

**L9 — Observability & operations (cross-cutting).** OpenTelemetry-style tracing for every agent run (trace replay as debugging primitive — Pallet does this), structured replayable run logs, SLOs per workflow (accuracy, latency, cost/action), drift detection (input distribution + model behavior), token/cost budgets with alerts, canary evals on every model upgrade, incident→eval-case pipeline (every production failure becomes a regression test). Deliver: observability spec for M00 (instrumentation from the first line of code, not retrofitted) + ops runbook skeleton.

## Rules of engagement

- Each run: survey what exists (OSS, papers, production systems) → score against the Bolide test → propose bench experiment with RDS-shaped fixtures → draft ADR patch. Evidence tiers per the thesis-ledger convention.
- Anti-scope-creep: research informs the *shape* of layers already in the milestone ladder; it does not add new milestones. M00–M04 do not block on any run except where a run's ADR patch is accepted before that milestone starts.
- Benchmark skepticism: memory-system benchmarks (LoCoMo-class) are heavily gamed; weight production post-mortems and our own bench specs over leaderboard numbers.
