# Milestone Tracking

Update this file at the end of every build/review session. Newest entries on top within each milestone.

**AUDIT GATE — ROUND 2 (2026-07-18): verdict CORVETTE-IN-DISGUISE UPHELD. "May M00 start?" = NO.** Round-1 remediation closure: 0 CLOSED / 10 PARTIAL / 4 NOT-CLOSED / 0 REGRESSION — the 07-16 "now applied" claim above was overstated (see correction notice in docs/AUDIT_FINDINGS.md). M00 unblocks only when ALL of: (1) v2 contract patch passes the auditor probe suite (0/30 adversarial instances accepted; strict-AJV clean) — standing work package in AUDIT_FINDINGS.md; (2) minimum L8 threat model + taint/egress/injection fixtures; (3) recorder-side allowlist verified before any RDS recording persists; (4) dated critical path with real weekly hours through/after Aug 1 cutover. Day-90 twin-playbook claim remains SUSPENDED. R2 report: /Users/ankoncd/Downloads/loadstone-round2-adjudication-2026-07-18.md · probes: loadstone-r2-audit-evidence-2026-07-18/.

| M | Status | Owner (model) | Last update | Notes |
|---|--------|---------------|-------------|-------|
| M00 | BLOCKED → READY (pending L8-min + dated plan) | — | 2026-07-16 | Spec amended post-audit: control plane, replay test, adversarial fixtures, 10 schemas |
| M01 | NOT STARTED | — | 2026-07-16 | Spec complete; blocked on nothing (fixtures are synthetic) |
| M02 | NOT STARTED | — | 2026-07-16 | Spec complete |
| M03 | NOT STARTED | — | 2026-07-16 | Spec complete |
| M04 | NOT STARTED | — | 2026-07-16 | Spec complete; live-model smoke needs API keys (HUMAN_DEPENDENCIES) |
| M05–M12 | OUTLINED | — | 2026-07-16 | See spec/BACKLOG.md; spec each before building |

## Statuses

NOT STARTED → IN PROGRESS → BUILT (tests green) → REVIEWED (adversarial pass done) → DONE

## Deferred observations

*(Agents: park out-of-scope ideas here instead of building them.)*

## Review findings

*(Reviewer model: file findings here per milestone; builder resolves and marks.)*
