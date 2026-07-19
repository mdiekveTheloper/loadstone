# M03 — Rules registry + backtest gate

**Objective:** the governed store of atomic operating facts (brief component #7) with the full lifecycle — propose → backtest → activate → supersede/retire — and the retrieval API agents call at runtime. This is the safety layer Aljex's API doesn't provide; nothing in it may be bypassable.

**Depends on:** M00 (M02's proposed_rules.json is an input format, not a build dependency — fixtures ship here). **Human prerequisites:** none for build.

## Deliverables

`packages/registry`:

- **Store** (drizzle/sqlite): rules table mirroring `rule.schema.json` + append-only `rule_events` audit log (created/backtested/activated/rejected/superseded/retired, actor, ts).
- **Lifecycle API:**
  - `propose(input)` — from a correction (cx_), tagged step (ws_), mined source, or manual; auto-classifies taxonomy via deterministic keyword map first, optional LLM assist (fixture mode: golden) — proposed status always.
  - `backtest(rule_id, evalSetTag)` — replays the regression split with the candidate rule injected into retrieval; produces `{cases_run, pass_rate, regressions, report_ref}`; report lists every changed outcome case-by-case.
  - `activate(rule_id, approver)` — allowed ONLY when latest backtest exists, `regressions === 0`, and approver provided; writes backtest block + audit event atomically.
  - `supersede(new_rule_id, old_rule_id)` — atomic: new active, old retired, both audit-logged; no window where both are active (transaction test).
  - `retire(rule_id, reason)`.
- **Retrieval API (runtime-facing):** `getRules(ctx: {workflow, customer?, facility?, carrier?, lane?, equipment?}) → Rule[]` — active rules only; entity-filtered (exact match on populated taxonomy fields + topic-level general rules); deterministic ordering (specificity desc, then created_at asc); ≤10ms on 5,000 rules (bench test).
- **Immutability:** active rules are never mutated — any edit path routes through supersede. Enforced at the store layer, not convention.
- **CLI:** `pnpm rules propose|backtest|activate|list --filters...`

## Acceptance tests

1. **Filtered retrieval:** seed 14 fixture rules (mixed customers/facilities/topics incl. 2 general) → `getRules({workflow:"load_build", customer:"ACME"})` returns exactly the expected 5 in specificity order (golden).
2. **Promotion from correction:** fixture correction (`reason_code: missing_rule`, enrichment populated) → `propose` creates a rule whose statement derives from enrichment (NOT from document_ground_truth — ADR-0012 assertion), provenance ref = cx_ id.
3. **Backtest gate blocks regressions:** fixture eval set of 12 cases + candidate rule crafted to flip one expected output → `backtest` reports `regressions: 1`; `activate` throws; audit shows the attempt.
4. **Clean activation:** second candidate (no flips) → backtests clean → activates; `getRules` now includes it; audit chain complete (proposed→backtested→activated events).
5. **Supersede atomicity:** concurrent `getRules` during supersede (simulated interleave) never observes both versions active; post-state: v2 active, v1 retired with `supersedes` back-link.
6. **No mutation:** direct update attempt on an active rule's statement throws at store layer.
7. **Bench:** 5,000 synthetic rules seeded → retrieval p95 <10ms (vitest bench, generous CI margin ×3).

## Out of scope

The corrections REVIEW UI (M06), email/TMS mining producers (M08 feeds this), embedding/semantic retrieval (keyword+entity filtering is sufficient at RDS rule volume — revisit at >10k rules with an ADR).

## Pitfalls

- Backtest requires the M04 eval harness to exist for real replays; in THIS milestone, backtest runs against a pluggable `Evaluator` interface with a fixture evaluator. M04 plugs the real one in — the gate logic and its tests do not change.
- Taxonomy autoclassification must never silently invent a customer/facility value not present in the source — unknown entities stay null and the rule lands as general with a `needs_scoping` meta flag.
