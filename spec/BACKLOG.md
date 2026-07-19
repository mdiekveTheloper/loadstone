# M05–M12 — Outlines (spec fully before building; graduate each to its own spec file)

**M05 — Aljex client (read-only first).** Adapter over Aljex Live API (per-tenant base, GLN session tokens) + the existing RDS data-lake feed. Read models → `load_state` sync with version increments. ALL Aljex knowledge isolated here. Recorded-HTTP cassettes for tests; no mutation endpoints even imported until M10. Key unknowns to resolve in spec: tenant credential lead time, objects exposed on RDS tenant, void/delete availability (compensating actions), response-schema variance. *Gate: HUMAN_DEPENDENCIES Aljex credentials.*

**M05.5 — Email mining seeder.** Graph API (read-only) over historical RDS threads → proposed rules (customer defaults, contacts, quirks) into M03 with `source: email_mining`. Batch, offline, human-reviewed activation as always. (Pallet/Forge pattern: Everest's 20k memories from inbox.)

**M06 — Approval queue + review UI.** `approval` lifecycle service + the operator surface (approve/correct/reject with mandatory reason on correct/reject → writes `correction` rows). Teams-webhook notification v1; localhost web UI. Tests: nothing executes unapproved/expired/hash-mismatched/version-mismatched (ADR-0005); correction rows always capture ground-truth-vs-enrichment split.

**M07 — Spot-quote cockpit (attended, read-only).** Jeremy's surface: portal frames from HIS browser session (attended capture per ADR-0002) parsed → load candidates matched to last-5 comparable Aljex executions (M05 read models) + rate snapshot → one keyboard-first page; he submits in the portal himself. Measures: time-per-quote before/after (Screenpipe baseline), quotes/day capacity. No writes anywhere. **Spec gate: verify RDS's Greenscreens/DAT/Truckstop license terms permit programmatic display in an internal tool before building the rate integration (rate vendors litigate programmatic access; licensed-seat internal use is likely fine — confirm, don't assume).**

**M08 — Corrections flywheel end-to-end.** Corrections (M06) → few-shot retrieval store per workflow → recurring-pattern detection → auto-`propose` to M03 → backtest → human activation. Weekly accuracy report per workflow from the eval harness. Test: a seeded correction measurably lifts eval accuracy on its sibling cases without regressing others (the whole thesis in one test).

**M09 — Shadow mode.** Run load_build extraction+staging against live inbound flow with execution disabled: agent output diffed against what operators actually entered in Aljex (via M05 sync). Shadow accuracy report = the go/no-go evidence for M10. Zero writes; zero operator-visible changes.

**M10 — First approved write.** Enable T2 execution for load_build create-only (no updates), single customer scope, every write human-approved, compensating action tested in advance on a throwaway record (needs M05 void/delete answer). Definition of first production value.

**M11 — Metrics + reporting.** Time-on-task deltas vs. recorded baselines, touches/load, no-touch % with explicit tiered denominators (Chain-style disclosure), correction rate trend, cost/load, maintenance hours (manually logged). One markdown report per month, auto-drafted for leadership in Greg's IT-spend÷GP framing.

**M12 — Hardening + handoff.** Retention enforcement job (capture purge at `retention_expires_at`), backup/restore drill, secrets rotation doc, runbook per service, bus-factor doc (a competent engineer can operate the system from docs alone — the ADR-0008 reviewer model executes the runbook as the test).

**Deliberately unscheduled** (need evidence before spec): native capture agent (replaces Screenpipe — Phase 2 per brief), auto-segmentation of recordings (M02 model-assist graduates when proposals hit >90% boundary acceptance), portal write automation, voice anything, multi-tenant.
