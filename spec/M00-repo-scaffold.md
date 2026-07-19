# M00 — Repo scaffold, CI, schema round-trip

**Objective:** a bootable TypeScript monorepo where every schema has a mirrored Zod type, fixtures validate in CI, and the test/lint/typecheck loop that every later milestone depends on is proven.

**Depends on:** nothing. **Human prerequisites:** git hosting + CI runner (HUMAN_DEPENDENCIES) — CI config ships in this milestone even if the runner lands later; all tests must also pass locally.

## Deliverables

```
package.json / pnpm-workspace.yaml / tsconfig.base.json / .gitignore / .env.example
packages/
├── schemas/          # Zod mirrors of /schemas + json-schema round-trip tests + id/ulid helpers
├── core/             # shared: config loader (env), logger (pino), sqlite via drizzle, canonical-json + sha256, result types
└── testkit/          # fixture loaders, golden-file assertion helper, ulid-freezing for determinism
fixtures/
├── schemas/          # one valid + one invalid example instance per schema (16 files)
└── README.md         # fixture conventions: synthetic-only, scrubbing rules
.github/workflows/ci.yml   # pnpm i → lint → typecheck → test
```

## Contracts

- `packages/schemas` exports: a Zod schema + TS type per contract (`CaptureSession`, `WorkflowStep`, `Playbook`, `Rule`, `Correction`, `EvalCase`, `LoadState`, `Approval`), `newId(prefix)` (ULID), `canonicalize(obj)` + `hashPayload(obj)` (RFC 8785-style canonical JSON → sha256).
- `packages/core` exports: `loadConfig()` (typed env: `DB_PATH`, `MODEL_MODE=fixture|live`, provider keys optional), `db()` (drizzle/sqlite singleton), `logger`.

## Control plane (added post-audit — M-F05/M-F07/M-F09/M-F13; these are M00 deliverables, not later retrofits)

- `packages/core` additionally exports: `startRun()/endRun()` (agent_run lifecycle), `trace(kind, ref)` (append-only trace_event with per-run hash chain), `metricEvent(name, value, unitCtx)` (business metrics from day one — M11 formats reports, it does not introduce measurement), and budget guards (max calls/cost/wall-time per run — breaker trips are trace events).
- Minimum security posture in scaffold: `.env` schema separates per-system credentials (no shared god-token); a `taint` marker type distinguishes untrusted content (email/portal/doc text) from instructions at the type level — untrusted strings cannot be interpolated into prompt templates without passing through an explicit `quarantine()` boundary (compile-time enforcement via branded types).
- Schemas now number **10** (agent_run, trace_event added).

## Acceptance tests

0. **Replay test (L9 gate):** given only an approval_id or correction_id from seeded fixtures, a single query chain reconstructs the full causal run (input → rules → model call → routing → decision) from agent_run + trace_event rows alone — no application logs consulted. Broken links fail CI.
0b. **Adversarial schema fixtures:** the seven prohibited-state instances from the 2026-07-16 audit (expired-executed approval, active rule with regressions, deterministic decide, etc.) are committed as invalid fixtures and MUST fail both AJV and Zod.
1. **Round-trip parity:** for each of the 10 schemas — the valid fixture parses with Zod AND validates against the JSON Schema (ajv); the invalid fixture fails BOTH. A fixture failing one validator but not the other fails the test (drift detection).
2. **Determinism helpers:** `canonicalize` produces byte-identical output for key-order-permuted equal objects; `hashPayload` matches a committed known-answer vector.
3. **ULID prefixes:** `newId("cs")` matches `^cs_[0-9A-HJKMNP-TV-Z]{26}$`.
4. **CI green:** `pnpm lint && pnpm typecheck && pnpm test` passes from clean clone with no network access and no `.env`.
5. **Guardrail lint:** a repo test greps `packages/` for hardcoded `sk-`, `Bearer `, or `aljex.descartes.com:3001` outside `aljex-client` (M05) and fails if found.

## Out of scope

Any business logic, any LLM call, any HTTP client, Postgres, Docker.

## Pitfalls

- Do not hand-write Zod that drifts from JSON Schema — write the round-trip test FIRST, then the Zod mirrors.
- SQLite file lives at `DB_PATH` (default `.data/loadstone.db`, gitignored). Migrations via drizzle-kit, committed.
