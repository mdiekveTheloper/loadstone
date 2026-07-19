# Human Dependencies

Tasks only Michael can do. Agents: if your milestone lists an unmet dependency, stop and report — do not mock around it silently (except where the spec explicitly provides a fixture path).

## THIS WEEK (momentum items — all pre-code)
- [ ] One-page pilot authorization signed by Greg: recording scope, data handling, pilot-artifact ownership. (IP agreement proper comes before Phase 2; this covers the pilot itself.)
- [ ] Start the pilot cost ledger (every hour + dollar, day zero) — feeds shadow invoice, case study, IP negotiation.
- [ ] Pull pre-automation business baselines from Aljex/portals: quotes/day (Jeremy), touches/load, GP/load, spreadsheet cycle time (Mike). Screenpipe only captures the after.
- [ ] Operators start manual instance logs (5–10 real instances/day with outcomes) — eval ground truth before tooling exists.
- [ ] Send Pallet the counter-offer (per-shipment structure at RDS volume) — C27's cheapest test, while warm.
- [ ] Vooma contract-scope check with Rebekah (15 min) — gates M04 workflow selection.
- [ ] Align the RDS dashboard's load representation to `schemas/load_state.schema.json` — the dashboard becomes M05's read model; no parallel schemas.
- [ ] Security hygiene: private GitHub org + 2FA; keys in 1Password only; recordings on encrypted volume; manual retention purge until M01 automates it.
- [ ] Weekly one-paragraph automation note to leadership (start this Friday; standing).
- [ ] Calendar honesty: TeamLogic cutover owns Michael through Aug 1 — agents build M00–M01 (no RDS access needed) in parallel; state the real weekly build budget in TRACKING.md and stretch the ladder if it's under ~15 hrs/wk.

## Before / during M00–M02
- [ ] Purchase 2 Screenpipe seats (~$25/mo each); install on Rochelle's and Mike's machines, screen-only, mic off, app allowlist configured. (Consent: cleared by Greg/Rebekah/Mark/Ramiro; operators bought in — done 2026-07-16.)
- [ ] Export one real Screenpipe session and scrub it → becomes the first non-synthetic fixture (M01 accepts synthetic golden fixture until then).
- [ ] Record one narrated run each: Jeremy (spot-quote), Mike (daily spreadsheet), Rochelle (portal workflows).
- [ ] Confirm private git hosting (GitHub private repo) + CI runner; push this repo.
- [ ] Copy the current Product Brief into `docs/PRODUCT_BRIEF.md` and keep it synced.

## Before M03–M04
- [ ] 2–3 hrs/week tagging time (Michael initially; operators later) for M02 output.
- [ ] Model API accounts: two providers minimum, billing caps set; keys into `.env` (never committed). Live-model smoke tests are blocked until this exists.
- [ ] Check RDS's Vooma contract scope (does it include Build/order-entry?) before finalizing which order workflows M04 targets.
- [ ] Document the existing RDS data lake: where the Aljex feed lands, schema, access credentials, refresh cadence. M04's rules hooks and M05 read models consume this.

## Before M05–M07
- [ ] Request Aljex Live API tenant credentials via Descartes (API user + tenant qualifier). Unknown lead time — start early. Confirm which objects RDS's tenant exposes and whether void/delete (compensating actions) are available.
- [ ] Portal posture sign-off with Rebekah: v1 is attended-only (ADR-0002); no headless portal logins.
- [ ] Graph API app registration (email mining, M05.5/M08 seeding) with read-only mailbox scopes.

## Before M09–M10 (shadow mode / first write)
- [ ] Written go/no-go with RDS leadership for first human-approved Aljex write; agree the shadow-invoice (non-refundable internal transfer price) so the pilot generates first-party willingness-to-pay evidence (Ledger C2).
- [ ] E&O/cyber insurance quotes (Ledger C21) before any unattended write scope.

## Capture expansion policy (if leadership offers org-wide recording)
- No blanket installs. Expansion = **rolling capture windows**: 2–3 weeks per operator, scheduled 2–4 weeks before that workflow family's build slot; individual buy-in conversation per operator; kill-list findings shared back with them afterward.
- Preconditions for any machine beyond the pilot three: M01 allowlist/redaction pipeline live (no banked raw footage), data-governance one-pager (retention/access/purpose), **IP agreement signed** (org-wide RDS data feeding product IP must be papered first — exposure is Michael's, not RDS's).
- Cap per workflow family: ~3 operators (variance capture); marginal recordings beyond that are liability, not signal.
- The volume asset is email + Aljex history (M05.5 mining), not recordings — ask for shared-inbox read access before more machines.

## Standing
- [ ] Weekly: skim `TRACKING.md`, resolve "Review findings," update this file's checkboxes.
- [ ] Run Ledger Runs 2–10 in separate sessions; fold "Brief refinements" into `docs/PRODUCT_BRIEF.md`.
