# Agent Protocol

You are a coding agent building one milestone of this repo. Follow this protocol exactly.

## Session flow

1. Read `README.md`, this file, `docs/ADRS.md`, and the milestone spec you were assigned (`spec/M0X-*.md`). Read `TRACKING.md` for current state.
2. Write a short plan (files to create/change, tests to write) **before** any code. If the spec is ambiguous, choose the interpretation consistent with ADRs and note the decision in your final report — do not silently guess on schema or safety matters; stop and ask.
3. Tests first where practical. Every acceptance test in the spec must exist and pass. Add tests beyond the spec where you see risk.
4. Implement only your milestone's scope. Out-of-scope improvements → note them in `TRACKING.md` under "Deferred observations," don't build them.
5. Before finishing: `pnpm lint && pnpm typecheck && pnpm test` all green; update `TRACKING.md` (status, date, what shipped, deviations); summarize deviations from spec explicitly.

## Hard guardrails (non-negotiable)

1. **No live writes.** Never call Aljex mutation endpoints, send email, or post to any external system. Through M09, all external I/O is fixtures, recorded HTTP cassettes, or explicitly-marked shadow mode. Violating this can corrupt a production brokerage TMS.
2. **No secrets in the repo.** Credentials via `.env` only (gitignored); `.env.example` documents required vars with placeholders.
3. **No real customer data in fixtures.** Fixtures are synthetic or irreversibly scrubbed (names, MC numbers, rates, addresses replaced). If you need realistic structure, generate it.
4. **Schemas are contracts.** `/schemas/*.schema.json` is the source of truth. Zod types in `packages/schemas` must round-trip against them (test enforces). Schema changes: bump `$id` version, add CHANGELOG entry in `schemas/README.md`, update all dependent fixtures in the same change.
5. **Settled decisions stay settled.** `docs/ADRS.md` choices (TypeScript, SQLite-first, no fine-tuning, staged writes, DOM-first attended portals, etc.) are not yours to reverse. Propose changes as a new ADR draft in your report instead.
6. **Determinism in tests.** No test may depend on a live LLM call. LLM-dependent paths ship with a fixture/mock mode (`MODEL_MODE=fixture`) and golden outputs. Live-model smoke tests exist but are tagged `@live` and excluded from CI.
7. **Every consequential action is auditable.** Anything that would touch a system of record goes through the approval queue (M06+) with payload hash, actor, timestamp.

## Definition of done

Acceptance tests green in CI + guardrails intact + `TRACKING.md` updated + adversarial review findings addressed. "It works when I run it" is not done.
