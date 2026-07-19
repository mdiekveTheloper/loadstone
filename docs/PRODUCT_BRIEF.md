# Product Brief: In-House AI Workflow Automation → Mid-Market Brokerage Product

**Author:** Michael Charles · **Date:** July 16, 2026 · **Status:** Founding brief v1.2 — under active verification (`Thesis_Ledger.md`; Run 1 complete: C1 REFUTED, C2/C3 REVISED — refinements applied below)
**Revenue definition (governs all sizing):** "$20M–$150M" means **gross freight billings** (broker gross revenue), not net revenue/GP. RDS ≈ $68M gross billings run-rate on this definition.
**Purpose of this document:** Self-contained ground truth for a fresh working session. It defines the product, the market position, the architecture, the flywheel, and the roadmap. Treat everything here as current state; open items are marked. This document is strictly about building the product — RDS internal operations appear only as pilot facts.

---

## 1. Thesis

Pallet ($50M raised, 70+ enterprise customers) sells one thing at its core: **a correction loop wrapped around a customer's SOPs** — agents that do back-office data work (order entry, load building, document parsing, invoice audit, billing), escalate ambiguity to humans, and improve from every correction until accuracy holds at 97%+.

That loop is not proprietary physics. Its expensive parts — forward-deployed engineers to extract SOPs, custom models for cross-customer scale — are artifacts of serving enterprises. We replicate the loop at mid-market cost:

- **Screenpipe screen recordings + manual workflow tagging** replace forward-deployed engineering as the SOP-extraction method.
- **Frontier models + few-shot examples from the customer's own data** replace custom model training (at mid-market volume, prompting beats fine-tuning on both cost and accuracy).
- **RDS Capacity Solutions is the test pilot**: full data access, an Aljex feed already landing in our own data lake, leadership and operator buy-in, and real workflow volume to prove the loop on.

Once RDS runs its back-office workflows optimally, we productize and sell to similar-sized brokerages — **the layer directly below Pallet's ICP** — reached through Greg's warm industry network.

**One-sentence version:** Pallet sells a correction loop around your SOPs at enterprise prices; we sell the same loop to the mid-market, using screen capture instead of forward-deployed engineers.

---

## 2. Market position

From the July 2026 Logistics Brokerage AI Landscape review (38 vendors, evidence-ranked):

| Segment | Who serves it | Price signals |
|---|---|---|
| Enterprise custom agents | Pallet, Augment, LSP44 | Custom enterprise; **Pallet quoted RDS $70K minimum for one e2e workflow (July 2026, direct quote)** |
| Enterprise workflow agents | Vooma, HappyRobot, Miles | Custom / usage-led |
| SMB transparent-cost tools | Drumkit ($1,500/mo pilot, $6–9/load), CloneOps (~$1,070/mo), Keelway ($799/mo), MVMNT, AscendAI | Published but narrow: single-workflow tools, not custom agent loops |
| **Mid-market custom agents (our slot)** | **Mentium** ($3.2M seed 10/2025; AP/payments first, expanding; customers Sethmar, Heartland — head-on threat); otherwise nobody capture-based | Target: full custom-agent loop at a fraction of the $70K/workflow anchor |
| BPO incumbents adding AI (the real budget-line rival) | **Lean Solutions Group / LeanTek AgentEdge** (10,000+ staff inside brokerages; AI load building/quoting launched 2026; acquired Tabi Connect); DDC FPO | PH back-office seat: **$924–$1,764/mo** — our per-workflow price must displace ≥1.5 seats or run 24/7 |
| Horizontal capture→agent (moat clock) | Sola ($21M, a16z), Autotab, Caddi, MS Power Automate "Record with Copilot" | Capture method ~12 months from commodity; freight packaging + rules/corrections corpus is the defensible part |

Market context (revised per Ledger Run 1): in a mixed late-2025 survey of 187 brokers, forwarders, broker agents, and 3PL professionals, 41% reported deploying AI tools and 48% did not — directional only; it does not isolate our segment or scaled workflow deployment. **The target segment is concentrated, not census-sized: public data cannot establish a count of $20M–$150M-billings brokerages, and the best distributions suggest hundreds, not thousands, above $20M** (C1 refuted). Implications: (a) the 12-month plan needs ~3 customers from that concentrated pool via warm intros — unaffected; (b) a venture-scale TAM story requires either widening the ICP (forwarders, carriers' back offices — the capture method is TMS-agnostic and Pallet validates all operation types) or a defensible count built from deduplicated FMCSA data joined to revenue data — open ledger question; (c) the 3–10 back-office-FTE filter is a **discovery variable, not a screen** — record staffing, outsourced FTEs, volume, TMS, and GP in every buyer conversation.

**Positioning line:** more automation than the point tools, more affordable than the enterprise agents, and deployed by recording how your best people actually work instead of flying an engineer in.

---

## 3. Why we win: the capture wedge

The industry's bottleneck is not models — it's extracting how work actually happens. Competitors solve it three ways: discovery workshops (slow, lossy), forward-deployed engineers (Pallet — accurate but ~$200K+/head, only pencils at enterprise contract sizes), or generic templates (point tools — cheap but shallow).

Ours: **record the work itself.**

1. Capture agent runs on operators' machines (screen-only; mic muted by default, push-to-talk for narrated runs; calls never recorded — consent posture verified per state). **Phase 1 uses paid Screenpipe seats** (note: Screenpipe is YC S26, ~$25/mo app subscription, source not licensed for commercial redistribution). **From Phase 2 we ship our own purpose-built capture agent** — a deliberately smaller build than Screenpipe: session-based recording (not 24/7 ambient), low-rate frames + input-event metadata, app allowlist (only approved work apps ever recorded), local encryption, retention/purge, consent screens. ~4–8 weeks on native OS APIs (ScreenCaptureKit / Windows Graphics Capture). Owning capture is what passes customer security reviews and lets the capture format be designed for playbook extraction rather than search.
2. Recordings + narrated runs are **manually tagged** into workflow steps: trigger, systems touched, decision points, judgment vs. deterministic steps.
3. Tagging output = two artifacts per workflow: a **versioned playbook** (SOP as structured file) and a **labeled eval set** (real inputs paired with correct outputs). The eval set is the product spec and the accuracy benchmark.
4. **Roadmap: automate the tagging itself.** Multimodal models segmenting recordings into steps and drafting playbooks is already partially feasible and improves with every model generation. Manual tagging is a temporary cost that becomes a product feature — and this is the compounding bet: **every improvement in models and harnesses drops our deployment cost while Pallet's FDE cost stays human-shaped.**

Ground-truth recordings also give us something no vendor gets in a sales cycle: actual pre-automation time-on-task baselines, so ROI claims are measured, not modeled.

**Evidence notes (July 2026 research):** (a) The recorder must log **input events (clicks/keys/scrolls) alongside frames** — instrumented capture → structured steps is production-ready today (ShowUI-Aloha line); pure-video segmentation isn't yet, and is the ~12-month auto-tagging bet. (b) Capture→agent is being productized horizontally (Sola, Autotab, Caddi, Power Automate Record with Copilot) — the capture primitive alone is ~12 months from commodity, so the moat is freight-domain packaging + per-account rules + corrections corpus, and speed matters. (c) Two passive channels complement recordings: **email-history mining** (infer per-customer rules from historical threads — Pallet's Forge inferred all 20,000+ of Everest's memories from their inbox; we have Graph API access at the pilot) and **TMS transaction-history mining** (draft v1 SOPs from system logs and past transactions — Pallet does this when no written SOPs exist; the RDS data lake already holds the Aljex history). Recordings capture the how; email and TMS history capture the rules; narration captures the why.

---

## 4. Product architecture

Six components in a loop. Single-tenant at RDS first; multi-tenant packaging is Phase 2 work.

| # | Component | Function | Implementation (v1) |
|---|---|---|---|
| 1 | Ingestion | Email, docs, TMS data, portals in | MS Graph for inboxes; Aljex feed (already live at RDS); browser agents for customer portals; CSV/Excel |
| 2 | Extraction | Unstructured → structured | Frontier model API + few-shot examples from customer data; model-agnostic harness (swap models freely; harness > model) |
| 3 | Playbook | Operating rules per workflow | Versioned markdown/YAML outside code; human-editable, auditable |
| 4 | Memory | Production history improves agents | Customer data lake + a **corrections table**: (input, agent output, human correction, reason) per event |
| 5 | Execution + guardrails | Act on systems, safely | Staged writes (agent stages → human confirms → commit); schema + business-rule validation (rate bounds, lane sanity); confidence thresholds route to review |
| 6 | Human loop + audit | Escalation, correction, measurement | Approve/correct/reject UI (Teams approvals on day one); full action log; accuracy scored against eval set continuously |
| 7 | **Customer rules registry** | Per-account SLAs, escalation paths, process quirks — cross-cutting, consulted by every agent alongside playbooks | **Atomic plain-English facts with metadata** (topic, customer, facility, carrier), auto-taxonomized — Pallet's exact memory design ("Auto-approve 5% discounts for Gold customers"; "Chassis rentals $40/day, two-day minimum"). Starter taxonomy from their published categories: customer defaults (FOB terms, equipment), process edge cases, carrier-specific instructions, facility appointment rules. Sizing datum: they cite ~20 rules/customer (4,000 at a 200-account brokerage) → RDS ≈ 1,000–1,600 facts. This layer, not extraction, is where write errors live |
| 8 | **Canonical load-state spine** | One shipment entity + lifecycle stages all agents read/write through | Pilot data lake with Aljex feed, formalized as a load object + stage model (~80% exists) |

**Design principles:**
- Build the thin vertical slice through all six for one workflow; never build a platform first. Shared fabric is extracted from working agents (#2, #3), not designed.
- Human confirm on every consequential write until ≥30 consecutive days at threshold accuracy; then relax stepwise (approve-all → exceptions-only → spot-audit).
- Everything documented and on standard SDKs — hand-off-able by design (also the key-person mitigation).
- **Deliberately not built** (enterprise-scale problems, not ours): custom model training, multi-model orchestration fabric, vector-memory infrastructure, generic agent platform.

**Definition of a proven playbook:** accuracy ≥ agreed threshold on the eval set for ~30 consecutive days at production volume, with maintenance under a few hours/week. "Proven playbook" is the unit of both product progress and sales collateral.

**v1 technical choices (evidence-backed, July 2026):**
- **Evals:** field-level + strict document-level accuracy with per-field criticality weights; backtest on every prompt/model change (promptfoo or self-hosted Langfuse in CI); LLM-as-judge only for fuzzy fields, calibrated against human corrections; error-analysis-first (metrics derive from a failure taxonomy, seeded by the corrections table).
- **Flywheel mechanics:** correction → retrieval few-shot immediately; recurring corrections promoted to explicit playbook/registry rules; never fine-tune at this scale (ACE-class playbook write-path beats fine-tuning). **Guard against correction poisoning:** store what-was-on-the-document separately from business-rule enrichment — the corrections table's "reason" column enforces the split, and the review UI makes the operator's reasoning **mandatory** (Pallet converts the operator's explanation, not just the fix, into memory).
- **Backtest-before-commit (Pallet "Continuous Intelligence" pattern):** when a correction is promoted to a rule, replay it against the historical eval set before activation to prevent accuracy regression; optional human approval on rule commits; only validated rules enter the registry. This is the flywheel's own safety gate.
- **Historical-inference before escalation:** on low-confidence fields, check TMS history for a probable match first (e.g., ambiguous pickup address → this shipper's recent pickup addresses) — cheap accuracy win, fewer escalations.
- **Judge checks rule application, not fluency:** the validation step verifies the retrieved rules were correctly applied (addresses validated? windows within facility hours?) and returns failed drafts with specific feedback — Generator+Judge, miniaturized.
- **Writes:** risk-tiered tool calls — reads auto-execute; system-of-record writes are draft-only until approval; approvals validate the exact payload and expire when stale; DB-backed approval queue (HumanLayer/LangGraph-interrupt pattern, own implementation).
- **Portals:** DOM-first (Stagehand v3-class: AI resolves once, then cached deterministic replay) with vision fallback; per-portal scoped micro-tasks only — long-horizon unattended computer-use is not production-ready (OSWorld 2.0 long-horizon ≈ 20%); screenshot audit on every step; DOM-drift → human.
- **Harness:** Claude Agent SDK or plain tool loop + own approval queue; add durable-execution (Temporal-class) only if resumability pain appears; no multi-agent frameworks.

---

## 5. The flywheel

**Within a customer:** process real work → escalate ambiguity → human corrects → correction updates playbook + few-shot examples → accuracy rises → autonomy widens → more workflows captured.

**Across customers:** every deployment grows the **playbook library**. Mid-market brokerages share workflow shapes (spot quoting, load build/post, track-and-trace data entry, carrier invoice chase, POD collection, billing audit). Aljex-based brokers especially — an underserved niche the enterprise vendors don't certify first. Customer N's deployment starts from the library, not from zero: capture confirms deltas instead of discovering everything.

**With technology progress:** better models raise extraction accuracy with zero engineering; better harnesses cut maintenance; multimodal progress automates the tagging step itself. Our cost per deployed workflow falls every quarter while the human-heavy competitors' cost floor doesn't. The flywheel spins faster the further AI improves — that asymmetry is the long-term moat.

**Compounding cuts both ways (scenario sensitivity, per AI-2027-class forecasts):** the plan requires only the straight-line trends (task-horizon doubling, falling cost, maturing harnesses — Ledger C10–C12), not aggressive takeoff. If progress runs *faster* than trend, the software layer commoditizes for everyone — including competitors and eventually buyers themselves. What survives fast-AI worlds: proprietary ground truth (recordings, rules, corrections corpus), distribution and trust (warm network, published DPA, accountable human), and deployed position (the flywheel absorbs each model upgrade on day one). Strategy under either speed: race to own data + relationships; treat the harness as depreciating.

---

## 6. Roadmap

**Standing first-principles gate (all phases):** before any workflow is automated, its tagged steps pass a deletion review — question the requirement → delete → simplify → automate, in that order. Steps that exist only because of fixable upstream defects (missing EDI/API, duplicate entry, workarounds) go to a **kill list** with the upstream fix named, not to an agent. The kill list is itself deliverable value ("we told you NOT to automate X — fix the feed instead") and the trust-builder no tool vendor offers. Inherited-assumption audit lives in the Thesis Ledger (C25–C29, Run 11): broker persistence, product-vs-service form, the $70K anchor's realness, automate-vs-eliminate, RDS generalizability.

**Phase 1 — Prove the loop at RDS (now → ~Day 90).**
Capture (Screenpipe live, approvals and operator buy-in already secured) → decompose and tag → build the vertical slice for workflow #1 (spot-quote cockpit: read-only, high volume) → workflow #2 (load build/posting: staged writes) → run the correction flywheel until playbooks are proven. Phase 1 also stands up the **customer rules registry**, **email-history mining** (registry seeding), and the **load-state spine** — all three serve workflows #1–2 directly. Exit criteria: ≥2 proven playbooks, measured time savings vs. recorded baselines, maintenance hours documented, RDS P&L impact stated in GP terms.

**Phase 2 — Productize (Day ~90–180).**
Extract the shared harness from working agents. Multi-tenant data isolation. **Build the in-house capture agent** (session-based, allowlisted apps, encrypted local, purge policy — replaces Screenpipe before any external deployment). Packaging: capture kit (our agent + tagging), playbook library, agent runtime, review UI, monthly accuracy report. Add **per-account exception routing** (escalations follow the rules registry, not a generic queue) and **training mode** (playbooks auto-render as human SOPs; new-hire assistant — Prism benchmark: 13→4 week ramp; measure the same at RDS's current hiring cohort). Design-partner pricing model. RDS becomes the living case study with real numbers. Track **deployment speed** as a first-class KPI from here on (Pallet benchmarks: 6-week go-live claim, 8-week POCs, 30/60-day risk-free trials; our target: same-day capture install, ≤2 weeks to first staged action).

**Phase 3 — First external customers (Day ~180+).**
2–3 similar-sized brokerages via Greg's warm network, design-partner terms. Aljex shops first (playbook library reuse is highest). Each deployment must beat the benchmark: faster and cheaper than a $70K/workflow enterprise quote, deeper than point tools. Prove repeatability of the capture → playbook → agent pipeline on someone else's operation.

**Phase 4 — Scale the wedge.**
Automate recording segmentation and playbook drafting (tagging becomes review). Self-serve capture kit. Playbook library as the durable asset. Productize the pilot's ops dashboard as the second SKU (**Atlas-lite**: margin leakage, quote win rates, SLA adherence, un-invoiced carriers — same data lake that runs the agents; Pallet validated the two-product shape with Atlas). Revisit build-vs-partner on comms/voice agents (Vooma/HappyRobot territory) — we complement them in v1, never compete head-on early. Watch the Descartes pattern: they embed partners into Aljex (Parade CoDriver, 2025) — a certified-partner path is both our best channel and a competition vector.

---

## 7. Business model (directional)

- **Anchor:** Pallet's $70K minimum per workflow is the ceiling; Drumkit's $6–9/load and $1,500/mo pilots mark the floor of buyer expectations.
- **Price-test range (not proven willingness to pay — Ledger C2):** per-workflow subscription in the **$1.5K–$4K/month** range (capture, deployment, corrections loop, accuracy reporting included), or per-load pricing where volume suits. Current list-offer comparables: Drumkit $1,500 refundable pilot; Rose Rocket from $2,080; Tai $2,465/$4,595; BrokerPro $950; MVMNT $127/user; Keelway $799+add-ons — **all list offers, none verified payments**. Zero verified retained payments by a target-segment broker exist publicly; willingness to pay is proven only by our own paid pilots. Year-one customer value target: automation comparable to an enterprise deployment at 25–40% of its cost, with measured (not modeled) ROI.
- **Validation gates before scaling sales (Ledger refinement):** ≥10 target-segment buyer interviews; ≥3 paid pilots at **non-refundable** prices; ≥2 conversions retained six months; track paid-pilot acceptance rate, month-3 conversion, and discount-adjusted realized price as the Phase 2→3 gate metrics. At RDS: use a **non-refundable internal transfer price / shadow invoice** for the pilot to create first-party willingness evidence rather than relationship-subsidized proof.
- **Market direction is transactional:** Pallet's CRO/CEO state clients "only pay per shipment processed" (the $70K quote = a minimum commitment on that model); Drumkit prices $6–9/load. Strong argument for a hybrid: modest platform fee + per-processed-shipment rate with a published floor — mid-market buyers can then compare us per-load against both Pallet and a BPO seat.
- Design-partner discounts in Phase 3 in exchange for reference rights and playbook-library contributions.
- Costs per customer: model/API usage (hundreds/month, falling), capture hardware $0 (software-only), tagging labor (falls to near-zero by Phase 4).

Open item: entity, pricing validation, and contract templates are Phase 2 work.

---

## 8. Moat

1. **Capture method, owned end-to-end** — ground-truth recordings + eval sets from our own capture agent (allowlisted, session-based, security-review-friendly); vendors quoting from demos can't match the fidelity or the measured-baseline ROI story, and we don't rent our wedge from a third party.
2. **Playbook library + rules registry + corrections corpus** — compounding, customer-funded, mid-market-broker-shaped; the asset that makes customer N cheaper than customer N−1. (Extraction itself is commodity — Vooma already ships email/PDF→TMS load building; the per-account rules and corrections history are what can't be copied.)
3. **Cost structure** — no forward-deployed engineers; deployment cost falls with model progress (asymmetry vs. Pallet).
4. **Niche depth** — Aljex and mid-market TMS integrations the enterprise vendors don't prioritize.
5. **Proof asset + metric honesty** — RDS as an operating brokerage case study with P&L-level before/after numbers and named-workflow metrics. We publish the three numbers vendor case studies conspicuously omit: price, timeline-to-value, maintenance burden. (Pallet's headline figures are denominator-gamed: Eassons "98% touchless" was scoped to one customer's loads; STG "95%" is "of the orders Pallet processed"; Mallory "100%" is post-human-review.)
6. **Distribution** — Greg's warm network for the first cohort; brokerage is a relationship industry and cold enterprise sales is where startups burn.
7. **Contract honesty** — Pallet publishes no MSA/DPA/SLA/AI-training clause anywhere; its website ToS caps liability at 6 months of fees, disclaims all data-loss responsibility, and claims feedback as its sole property. We publish a real DPA (explicit no-training-on-your-data, full export rights, honest liability) as a sales artifact. In a market with **zero independent reviews of any vendor** (verified: no Reddit/HN/G2 practitioner accounts exist), published terms + published metrics fill a trust vacuum.
8. **Metric discipline, Chain-style** — Chain wins credibility with tiered no-touch definitions and denominators (84% zero-touch loads, 93% of carrier messages, per-tier eligibility). We adopt that reporting standard from day one; Pallet's own unpublished Memory-Bench shows the loop is the product (memory layer lifts first-try accuracy **22%→62% across seven frontier models** — their data, our thesis).
9. **Time-to-first-agent** — competitors' claims: Mentium "minutes" (config, not capture), Chain "value in first week," Vooma weeks of working sessions, Pallet 40 days first / 48 hours incremental. Our benchmark to demo: **recording → staged-action agent in under one week**, with the rules registry as an auditable artifact none of them sell.

---

## 9. Risks and required agreements

| Risk | Mitigation / required action |
|---|---|
| **IP ownership ambiguity** — product built while serving RDS as IT provider | **Required before Phase 2:** written agreement — product IP owned by Michael's entity; RDS gets pilot pricing/perpetual terms + consideration for Greg's introductions (e.g., referral share or early-partner terms). Get this on paper early; it protects both sides and the friendship. |
| Key person (solo builder) | Standard SDKs, documented playbooks, handoff-ready repos from day one; first contractor hire gated on Phase 3 revenue |
| Recording consent varies by state | Screen-only + mic-off default is the product standard; per-state consent check in the deployment checklist (CIPA-class statutes) |
| Portal brittleness (bucket-2 agents) | Monitoring + graceful fallback to manual; maintenance hours tracked as a first-class metric |
| Pallet (or Vooma) moves down-market | Speed + niche depth + cost asymmetry; our capture wedge is also simply a better data source than their discovery process. **July 2026 re-check — window tightening:** Agent PM role now covers "enterprise **and mid-market**"; two unpublished SMB case-study drafts sit in their CMS (Grove Transportation; Victory Final Mile "saved 20% in office staffing"); a growth role is building an SEO/paid/outbound engine; pricing is per-shipment with 30-day risk-free trials — the machinery for a down-market motion is being assembled. Their org math still protects us near-term (~8 GTM hires vs 3 delivery; London expansion consuming focus; no new funding since May 2025), but treat down-market entry as *when*, not *if* |
| Enterprise customers build in-house (churn pattern above us) | STG — a flagship Pallet customer — acquired Carrier Logistics to build its **own** agentic AI platform. Neutral-to-positive for us: confirms big shops eventually insource, which is exactly why the durable segment is mid-market (can't build), and why our exit conversations may include acqui-hire by a customer |
| **Mentium** (closest direct competitor: AI digital workers for brokerage back office, mid-market customers) | Out-run on deployment speed (capture vs. their config), Aljex depth, and published metrics; track their expansion from AP/payments into load building |
| **BPO price war** (LeanTek AgentEdge at BPO-seat prices; PH seat $924–1,764/mo) | Position on data ownership, measured accuracy, and 24/7 execution; price each workflow against ≥1.5 displaced seats, never head-to-head per-seat |
| **Aljex API caveats** (no record locking in API; server enforces minimal validation; per-tenant response schemas; no sandbox) | Concurrent-write guard (read-verify-write with version check); the rules registry replicates UI-level validation before any write — this is why component #7 is mandatory, not optional; shadow-mode staged writes on the production tenant before enabling commits |
| Model/API dependency | Model-agnostic harness; two providers minimum in config; eval set makes swaps verifiable in hours |
| Screenpipe dependency (Phase 1 only) | Paid seats for the RDS pilot; no commercial redistribution of their source; replaced by our own capture agent in Phase 2 before any external deployment |
| RDS pilot underdelivers | Kill criteria below — the product thesis dies cheaply if the loop doesn't prove at home |

---

## 10. Success metrics and kill criteria

**Phase 1 gates (RDS):** ≥2 proven playbooks (per §4 definition); ≥30% measured time reduction on target workflows vs. recorded baselines; error/correction rate trending down for 4+ consecutive weeks; maintenance < 5 hrs/week total.
**Phase 3 gates:** first external deployment reaches proven-playbook status in ≤ half the RDS timeline; design-partner renewal intent.
**Kill criteria:** if after 90 days of honest flywheel operation at RDS no workflow reaches proven status, or maintenance consumes the savings, the mid-market product thesis is falsified at the cost of one pilot — write up findings, keep the RDS tooling, stop.

---

## Appendix A — RDS pilot facts (reference)

- Non-asset brokerage, Brea CA, founded 2019; ~$68M+ revenue run-rate (Q1 2026: $17.1M revenue, $1.87M GP, GM ~11% targeting 12); truckload brokerage + intermodal drayage + 100k+ sq ft transload; 24/7 expedited service.
- TMS: **Aljex** (Descartes), plus many customer platforms/portals (UFP, Home Depot spot boards, Blue Yonder, SAP for one major account). Aljex feed already ingesting into an RDS-owned database (data lake) — built, live.
- Existing AI: **Vooma** deployed for coverage communications and track-and-trace (performing well). Our product complements it — back-office data workflows, not comms.
- Pilot workflows, in build order: (1) spot-quote cockpit — one operator quotes 500–600 loads/day across portals; agent aggregates portal loads + last-5 comparable Aljex executions + pricing analytics onto one page, human submits every quote (read-only). (2) Load build & posting — daily spreadsheet spanning Aljex/Greenscreens/Blue Yonder/SAP; agent extracts and stages, operator confirms every write. (3) Finance follow-up — draft-only chase emails for un-invoiced carriers and aging AR. (4) Carrier rate-sheet → Aljex bridge as EDI lands.
- **Vooma-overlap caution:** Vooma's fixed menu (Quote/Build/Schedule/Cover/Track; Collect "coming soon") covers *email-based* order entry — but not portal spot-boards, multi-system spreadsheet flows, invoice/AP audit, billing, or per-account custom logic. RDS pilot workflows are chosen to sit entirely in that gap; check RDS's Vooma contract scope before building anything adjacent to Build.
- Operators recorded: two back-office staff; leadership (Greg, Rebekah, Mark, Ramiro) and both operators have approved recording. Screen-only policy.
- Approvals, buy-in, and consent posture: cleared as of July 16, 2026.

## Appendix B — Competitive reference (from July 2026 landscape review + direct quotes)

- Pallet: $70K min/workflow (direct quote to RDS, July 2026); 70+ enterprise customers; custom models + FDE model; references: Knight-Swift, Lineage, STG, Everest, Mallory Alexander.
- Enterprise workflow leaders (evidence-adjusted scores): Augment 79.7, HappyRobot 79.1, Vooma 78.6, LSP44 76.0, Pallet 75.3.
- SMB price anchors: Drumkit $1,500/mo pilot + $6–9/load; CloneOps $1,070/mo; Keelway $799/mo; MVMNT $63–127/user/mo; Rose Rocket from $2,080/mo; Tai $995–7,925/mo.
- Fraud/governance table stakes for any agent product: identity checks, permissions, audit logs, consent workflow, deterministic escalation (TIA: 22% of surveyed brokers lost >$200K to fraud in six months).
- Pallet platform components (July 2026): Agents, Forge (agent factory, "6-week go-live"), Memory (memory types incl. LEARNING and HUMAN_INTERVENTION; semantic+structured parallel retrieval), Intelligence (multi-model consensus via OpenRouter: GPT-5, o3, Gemini 2.5 Pro, Grok 4, Llama 4), Fabric (MCP connectors incl. on-prem AS400), Platform (permissions, 99.9% uptime, audit). Generator+Judge "Deep Reasoning" with human escalation. FDEs at $160–200K + go-live bonuses; "one of our first FDEs" job post = young function. Custom models trained on production agent traces; claimed 70% inference-cost cut.
- Pallet three-layer runtime articulation ("CoPallet", blog/memory-reasoning-overview): **Memory Layer** — SOPs broken into thousands of atomic plain-English memories, auto-taxonomized by topic/customer/location; can draft v1 SOPs from system logs when nothing is written. **Reasoning Layer** — retrieve all memories for customer+workflow → draft → Judge verifies correct rule application → revise-or-pass loop → unfamiliar scenario escalates; plus multi-model reasoning and historical inference (check TMS history before escalating ambiguous fields). **Interaction Layer** — email/API/portal/voice execution (explicitly called commodity by their own head of product engineering: "All automation tools can perform the Interaction Layer... what sets vendors apart is under the hood").
- Pallet Forge mechanics (May 2026): point at target workflow → learns from historical emails/chats/ops data → assembles agent → **thousands of simulations, auto-diagnosing failures** until accuracy clears the bar ("5–6x faster iteration"); "where APIs don't exist, Pallet builds them." Deployment benchmarks to beat: first customer live in 40 days (Eassons); **each additional customer account onboarded in 48 hours** ("examples Wednesday, live Friday").
- Pallet Continuous Intelligence (Feb 2026): exception → operator resolves **and explains reasoning** → explanation converted to structured memory → **backtested against historical scenarios before activation** (regression guard) → optional manual approval → only validated memories committed; "thousands of new memories per day across customers," creation+validation in seconds. Most common memory categories: customer defaults (FOB terms, equipment type), process edge cases (COO requirements), carrier-specific instructions (regional vs. national per lane), facility appointment rules.
- New-entrant register (verify at run date): Mentium ($3.2M, Lerer Hippeau, AP-first, brokerage digital workers); Lean Solutions LeanTek AgentEdge (BPO incumbent, load building/quoting AI, acquired Tabi Connect); Levity ($79/mo self-serve email automation floor); Sola/$21M, Autotab, Caddi (horizontal capture→agent); Kognitos (Century: 50K BOLs/mo); Chain (90+ brokerages, 3M loads, booking agent June 2026).
- Aljex integration facts: Aljex Live API (REST, per-tenant, GLN SSO tokens; docs: aljex-docs.descartes.com); API enforces minimal validation and no record locking; partners integrate via REST (Vooma, Parade), 5-min batch (Highway), or Chrome extension overlay (Greenscreens). Descartes partner program "United by Design" (referral tier free, no self-serve dev program); tenant-scoped access via a mutual customer requires no formal partnership. Descartes embeds partner AI (Parade CoDriver in Aljex, Apr 2025); MacroPoint OpsForce (Mar 2026) covers visibility exceptions. Open gaps in Aljex-native AI: quoting, email-to-order building, scheduling. 45% of brokers name tool integration the #1 automation barrier.
- Pallet business facts (off-site, July 2026): legal entity Cashew Systems, Inc.; ~$3M ARR / ~60 customers at Series A (Oct 2024), 70+ enterprise customers and ~130 employees by 2026; $27M Series B (May 2025, General Catalyst + Bain) — no funding since; pricing = pay-per-shipment-processed with minimum commitments, 30-day risk-free; org: ~8 open GTM roles vs 3 delivery, first EMEA hire (London AE, unannounced London GM); CTO Nilkanth Patel, CRO Andrew Geisse, Head of Deployments Jeff Zhao; roadmap (CEO): "automate all logistics admin within 10 years." Website ToS: liability cap 6 months' fees, no public DPA/SLA/AI-training terms. Unpublished Memory-Bench (their CMS): memory layer lifts first-try accuracy 22%→62% across seven frontier models. Fabric connectors deploy inside customer VPC, schema-restricted (AS400: green-screen driving or DB2 ODBC/JDBC) — adopt the same posture for our Aljex connector.
- Vooma coverage map (July 2026): Quote (email quoting), Build (email/PDF/spreadsheet → TMS order entry, human review step), Schedule, Cover (DAT/Truckstop posting + booking), Track; Collect = "coming soon." Public API objects: quotes, shipments, orders, movements/stops, appointments, customers, carriers (bidirectional webhooks). Does NOT do: portal spot-boards, invoice/AP audit, billing, claims, custom per-account flows. Aljex "out-of-the-box" claim but connector docs are stubs. Best denominated metrics: Zengistics 98% of order entry automated; Whitewater 86% of posted loads booked; DTS +5% margin on Vooma-booked loads.
- Mentium method (July 2026): plain-English instruction config (not capture), embedded in email inbox; corrections typed as new instructions in real time; where no API exists they "access databases directly and retro-engineer" legacy TMSs; own TMS API + MCP at api.mentium.io; "up to 70% of tasks zero-touch" (denominator undefined); ~9–10 people, Austin. Weakness vs us: rules live as prompt text — no governed, backtested per-account registry.
- Chain metrics bar (July 2026): 3M+ production loads, 80–90+ brokerages; tiered no-touch disclosure — L1 conversational vs chat-eligible loads (86% at one enterprise), Kingsgate 84% zero-touch loads / 93% carrier messages AI-handled / ~13% exceptions; variance drivers named: data-entry discipline, TMS field access, exception ownership. No Aljex connector (McLeod, Turvo, Tai, MercuryGate, Revenova, 3GTMS, Sunnybrook). Nothing pre-booking or financial.

*Sources: Logistics Brokerage AI Landscape (July 2026, 85pp); RDS Q1 2026 P&L; RDS leadership meeting (July 8, 2026); Pallet quote call (July 2026); public vendor disclosures.*
