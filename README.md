# Loadstone — Build Spec Repo

*(Working name — change freely; nothing depends on it.)*

**What this is:** the executable specification for building a capture-to-agent pipeline: screen recordings of real brokerage back-office work → tagged workflows → playbooks + rules + eval sets → extraction and execution agents with human-approved writes into Aljex. Strategy lives in `docs/PRODUCT_BRIEF.md`; verification state lives in the Thesis Ledger (see brief header). **This repo is for building.**

**Who builds here:** frontier-model coding agents (Claude, GPT-class) supervised by Michael. Agents: read `AGENTS.md` (or `CLAUDE.md`) before doing anything.

## Repo map

```
loadstone/
├── README.md              ← you are here
├── CLAUDE.md              ← agent protocol + hard guardrails (Claude)
├── AGENTS.md              ← same protocol (GPT-class agents)
├── TRACKING.md            ← milestone status board (update on every session)
├── docs/
│   ├── PRODUCT_BRIEF.md   ← strategy source of truth (copied from Downloads)
│   ├── ADRS.md            ← settled architecture decisions — do not relitigate
│   ├── HUMAN_DEPENDENCIES.md ← per-milestone tasks only Michael can do
│   └── GLOSSARY.md        ← freight + system terms
├── schemas/               ← frozen data contracts (JSON Schema 2020-12)
│   └── *.schema.json      ← capture_session, workflow_step, playbook, rule,
│                            correction, eval_case, load_state, approval
├── spec/
│   ├── M00–M04            ← fully specified milestones (build these in order)
│   └── BACKLOG.md         ← M05–M12 outlines (spec before building)
├── fixtures/              ← created in M00; golden test data lives here
└── packages/              ← created in M00; all code lives here
```

## Milestone ladder

| M | Name | Status | Spec |
|---|------|--------|------|
| M00 | Repo scaffold + CI + schema round-trip | SPECCED | `spec/M00-repo-scaffold.md` |
| M01 | Capture ingestion (Screenpipe → sessions) | SPECCED | `spec/M01-capture-ingestion.md` |
| M02 | Tagging → playbook + eval cases | SPECCED | `spec/M02-tagging-playbook.md` |
| M03 | Rules registry + backtest gate | SPECCED | `spec/M03-rules-registry.md` |
| M04 | Extraction service + eval harness | SPECCED | `spec/M04-extraction-service.md` |
| M05–M12 | Aljex client → hardening | OUTLINED | `spec/BACKLOG.md` |

## How to run a build session

1. Human picks the milestone (in order; check `TRACKING.md` and `docs/HUMAN_DEPENDENCIES.md` for blockers).
2. Prompt the builder model: *"Read AGENTS.md, then spec/M0X. Plan, then implement M0X to acceptance. Do not touch other milestones' scope."*
3. One model owns the milestone end-to-end. The **other** model reviews adversarially afterward: *"Read spec/M0X and the diff. Find spec violations, untested paths, and schema drift. Do not rewrite — report."*
4. Milestone is DONE only when: all acceptance tests pass in CI, `TRACKING.md` updated, review findings resolved or logged.

## Ground rules (duplicated in AGENTS.md because they matter)

- **Never** execute writes against live Aljex or send external communications. Everything through M09 runs on fixtures, recorded HTTP, or shadow mode.
- Schemas in `/schemas` are contracts. Changing one requires a version bump, a migration note, and updating every dependent fixture in the same PR.
- Secrets only via `.env` (gitignored). Real RDS data never committed — fixtures are synthetic or scrubbed.
