# Open-source ecosystem survey

**Survey date / source access date:** 2026-07-16  
**Scope:** M00–M12, grounded in `AGENTS.md`, `docs/ADRS.md`, `schemas/README.md`, `spec/M00-repo-scaffold.md` through `spec/M04-extraction-service.md`, and `spec/BACKLOG.md`.  
**Method:** Repository and project documentation, operative license files, releases/commits, issue and pull-request activity, test/CI evidence, and negative searches such as “production issues,” “license change,” and “migrating off.” Stars were not used as an adoption signal. Health is a point-in-time assessment; where GitHub did not expose a reliable maintainer count, the table says so instead of inferring one from stars.

## Verdict vocabulary and gates

- **ADOPT:** Use behind a Loadstone-owned interface; pin the version and preserve the project’s license notices.
- **FORK:** Vendor a permissively licensed revision and accept a named maintenance/security/provenance burden.
- **PATTERN-ONLY:** Copy the architecture or interaction pattern, not product code or a runtime dependency.
- **AVOID:** Fails license, health, architecture, schema-fit, or operational-weight gates.

MIT, Apache-2.0, BSD, and ISC are eligible. AGPL, SSPL, BUSL, fair-source, non-commercial, or commercially restricted code is not eligible for linkage into the commercial product. An eligible license is necessary but not sufficient. A project with fewer than two maintainers **and** no release in the prior twelve months is not adopted; it is either forked with explicit burden or avoided.

**Fit gates:** (1) TypeScript/in-process compatibility, or a justified isolated adapter; (2) local-first operation without a mandatory service; (3) no replacement or leakage of frozen JSON Schema contracts; (4) deterministic fixture/offline testing; and (5) delivery of the milestone capability rather than adjacent features. The table’s “Stack fit” and risk cells record failures; a candidate that needs a service, alternate schema, or framework cannot be ADOPT unless isolated behind an approved boundary. Health snapshots use the latest release/default-branch activity visible on the access date, issue/PR evidence where available, tests/CI, and active release/merge ownership. “Unknown” is treated conservatively, not as evidence of multiple maintainers.

Effort estimates are directional **engineer-weeks saved versus implementing the same capability bespoke**, not vendor claims or schedule commitments. Negative savings means integration would likely cost more than building the narrow Loadstone requirement.

# Executive summary

## Five highest-leverage adoptions

| Rank | Recommendation | Verdict | Estimated saving | Why it is leverage |
|---:|---|---|---:|---|
| 1 | Fork the last clearly pre-relicense, MIT Screenpipe capture revision, subject to file-level provenance and platform spikes | **FORK** | **8–12 weeks** | It is the only surveyed foundation close to M01’s cross-platform screen/OCR/window/input-event requirement. Current Screenpipe is commercially restricted; the fork must remain strictly pre-cutover and Loadstone must own platform/security maintenance. |
| 2 | Vercel AI SDK under a narrow `packages/modelclient` interface | **ADOPT** | **3–5 weeks** | It supplies TypeScript-native provider normalization, streaming, structured output, middleware, usage metadata, and mock models without making an agent framework architectural. Loadstone still owns cassette semantics and the cost ledger. |
| 3 | Deterministic parser primitives: PostalMime and pdf-parse 2.x, plus a provenance-vendored SheetJS CE fork if its audit clears | **ADOPT + FORK** | **7–12 weeks combined** | MIME, PDF object/text handling, and OOXML are commodity parsing problems. Freight interpretation and target-schema mapping remain Loadstone’s differentiated layer. |
| 4 | WXT for attended extension capture plus Playwright for deterministic browser tests/replay fixtures | **ADOPT** | **2–4 weeks** | This directly supports ADR-0002’s attended, DOM-first path without introducing cloud browsers or an autonomous browser framework. Stagehand remains a later, bounded automation option. |
| 5 | promptfoo as an optional execution/reporting shell around a Loadstone-owned weighted scorer | **ADOPT** | **1–2 weeks** | It is already named as useful in ADR-0009 and provides local TypeScript execution, custom assertions, JSON checks, cost/latency metrics, and report ergonomics. It does **not** replace the `eval_case` scorer or M03 `Evaluator` contract. |

**Net:** adopt commodity primitives and UI/test shells; build the governed seams bespoke. The differentiated code remains capture normalization/redaction policy, tagging-to-contract export, the rule lifecycle/backtest gate, field-criticality scoring, approval safety, freight-specific interpretation, and the corrections flywheel.

## Immediate decisions before implementation

1. **M01 cannot assume current Screenpipe is eligible OSS.** On 2026-06-10 Screenpipe moved from MIT to a commercial source-available license. Current versions are **AVOID** under the stated gate. Keep M01’s frozen `readScreenpipe` fixture-backed adapter scope, but separately decide whether production capture will use a provenance-bounded fork at exact parent commit [`892199f742e46d0c5d9e8c06687b35ca7c2b6547`](https://github.com/screenpipe/screenpipe/commit/892199f742e46d0c5d9e8c06687b35ca7c2b6547) or a paid recorder. A different recorder/contract is a future spec/schema decision, not a silent M01 substitution.
2. **M02 should stay a small Vite app.** Label Studio proves the timeline interaction, but its Python application, labeling configuration, and result schema fight Loadstone’s fixed contracts. Adopt a small timeline component only after a keyboard/accessibility spike.
3. **M03 should remain bespoke.** Rules engines evaluate expressions; they do not provide Loadstone’s governed lifecycle, clean-backtest gate, immutable active records, atomic supersede, or deterministic entity retrieval.
4. **M04 should split commodity execution from semantic truth.** Adopt parser/model/eval primitives, but keep app-level semantic cassettes, weighted field scoring, strict-document scoring, routing assertions, and the model-call ledger as Loadstone code.
5. **M05+ should not add queue infrastructure yet.** A small SQLite/Drizzle leased-jobs table is a better fit than Temporal, Redis/BullMQ, or PostgreSQL/pg-boss until measured concurrency requires a service.

# Milestone-by-milestone recommendations

## M00 — Repo scaffold, CI, and schema parity

**Adopt** Drizzle ORM/migrations, AJV, Zod, Vitest, and the specified pnpm/TypeScript tooling. Keep JSON Schema as the contract source and check in generated SQL migrations; use `drizzle-kit generate`/`migrate`, not `push`, for durable databases. Do not introduce queue, eval, annotation, or model frameworks in the scaffold; define narrow replaceable interfaces only when their milestone arrives.

## M01 — Capture ingestion

**Fork** exact commit [`892199f742e46d0c5d9e8c06687b35ca7c2b6547`](https://github.com/screenpipe/screenpipe/commit/892199f742e46d0c5d9e8c06687b35ca7c2b6547)—the parent of the [2026-06-10 core-license change](https://github.com/screenpipe/screenpipe/commit/81e412ff5315dd7f6e270bed1911fadb2de5dc44)—only after a file-level license/provenance audit, a two-OS fixture spike, and an explicit fork-security owner. This recorder decision is outside M01’s implementation scope: M01 should still implement its specified fixture-backed `readScreenpipe` adapter, allowlisting, typed-content suppression, recursive redaction, deterministic IDs, and session splitting. OpenAdapt is a future recorder reference, not a silent alternate M01 contract. Use TypeScript regex/checksum detectors first; add Compromise only as advisory NER and Presidio only if measured recall justifies a Python sidecar.

## M02 — Tagging, playbook drafts, and eval export

Build the Vite/React application bespoke around the frozen `capture_session`, `workflow_step`, `playbook`, and `eval_case` contracts. **Adopt** `react-timeline-editor` only if a spike proves keyboard editing, snapping, virtualization, and accessibility; use Omakase Player only if synchronized media playback is needed. Label Studio is **PATTERN-ONLY**, because embedding and translating its task/result model would cost more than the narrow UI.

## M03 — Rules registry and backtest gate

Build the Drizzle/SQLite store, append-only audit log, lifecycle transactions, retrieval query, and `Evaluator` seam bespoke. A provenance-pinned **fork** of `json-logic-js` may be evaluated later as a constrained expression interpreter, but it must never own persistence, activation, or taxonomy. Its last release/activity was 2024 and contribution history is overwhelmingly single-maintainer, so it does not clear the ADOPT health gate. General rule engines do not reduce the difficult work and risk semantic drift from the fixed `rule` schema.

## M04 — Extraction service and eval harness

**Adopt** PostalMime for RFC822/MIME, pdf-parse 2.x for text-first PDFs, a provenance-vendored **fork** of SheetJS CE for spreadsheets if its audit clears, Vercel AI SDK behind Loadstone’s model interface, MSW for provider-boundary streaming tests, and promptfoo optionally for run/report ergonomics. Build freight mapping, Zod validation/repair routing, rules checks, per-field confidence, semantic cassette recording/replay, the cost ledger, schema-aware weighted scoring, strict-document scoring, expected-routing checks, and M03 evaluator integration bespoke. No surveyed generic harness expresses the full `eval_case` semantics without an adapter. The Vooma contract-scope check remains a human prerequisite before this pipeline targets order workflows RDS already licenses.

## M05 — Aljex read-only client and load-state sync

Use a thin HTTP client plus recorded, scrubbed application-level cassettes; MSW or Nock can enforce requests, but the canonical fixture should be a Loadstone-normalized response rather than an opaque HAR. Use a small SQLite/Drizzle leased-jobs table only if sync must be resumable. Do not adopt Temporal, BullMQ, or pg-boss before measured distributed-work requirements.

## M05.5 — Email-mining seeder

Reuse PostalMime and the same modelclient/eval/rules seams. If the future M05.5 spec demonstrates resumability needs, implement a milestone-local durability mechanism first; do not presume a shared jobs substrate before ADR-0001 permits extracting one from working milestones. Rule proposals still enter M03 as untrusted proposals and require backtest plus human activation. Do not adopt an agent or orchestration framework for what is a bounded offline batch.

## M06 — Approval queue and review UI

Build the approval lifecycle, canonical payload hash checks, expiry, idempotency, version checks, correction split, and SQLite audit trail bespoke from the fixed schema and ADR-0005. HumanLayer and LangGraph are **PATTERN-ONLY** references for pause/resume semantics; gotoHuman may later be an optional notification/presentation adapter, never the source of authorization. An external approval response must be revalidated against the local row before any action can execute.

## M07 — Attended spot-quote cockpit

**Adopt** WXT for the installed browser-extension shell and Playwright for extension tests, locator fixtures, traces, storage-state test setup, and HAR/network replay where appropriate. The future M07 spec must explicitly mark live attended reads as **shadow mode** under the no-live-I/O guardrail; automated tests remain scrubbed fixtures/replay. Read DOM/context from the operator’s existing session and persist only scrubbed, allowlisted observations. Defer Stagehand `act()` and Browserbase cloud sessions: M07 is attended and read-only, not browser automation.

## M08 — Corrections flywheel

Reuse the bespoke eval scorer and M03 lifecycle. At M08, ADR-0001 permits extracting shared scheduling/durability only from proven milestone-local mechanisms; until then, a weekly report can be an explicit command or a narrowly scoped local job. No fine-tuning platform, vector database, LangGraph, or generic memory framework is justified by the current scale. The useful OSS is already below the differentiated loop: modelclient, parsers, and optional promptfoo reports.

## M09 — Shadow mode

Use a milestone-local leased-job mechanism only if the future shadow-mode spec proves crash recovery requires one, preserving deterministic run keys and versioned outputs. Extract a shared jobs abstraction only after multiple working milestones demonstrate the same need. Compare agent output with M05 sync data using the bespoke scorer and Markdown report generation. Do not introduce a hosted observability platform until local reports fail a demonstrated need.

## M10 — First approved write

Retain the M06 local approval row as the only authorization source and add execution idempotency/compensation tests around the M05 client. Revisit the jobs implementation before writes: if multiple workers or durable long timers are now proven needs, pg-boss becomes a candidate only after a Postgres ADR; Temporal remains excessive for a single create-only workflow.

## M11 — Metrics and reporting

Generate the required monthly report as plain Markdown from deterministic SQL queries first. Evidence.dev is the preferred **conditional adoption** if users later require filterable, interactive, static-hosted dashboards; Observable Framework is a stronger choice for custom JavaScript visualization, but requires more chart code. Neither should be added merely to produce the backlog’s one monthly document.

## M12 — Hardening and handoff

Apply the retention job to whatever milestone-local or post-M08 shared durability mechanism has actually been proven; test lease recovery if leases exist, duplicate execution, backup/restore, and visible permanent failure. Pin every adopted dependency, archive operative license texts, document the Screenpipe fork boundary, and test migrations from both blank and representative prior databases. The runbook should include replacing every wrapped dependency so OSS adoption does not become architectural lock-in.

# Lane shortlists

These are the **2–4 strongest candidates per requested lane**. The full table retains additional rejected comparators because recording why they fail prevents future relitigation.

| Lane | Shortlist |
|---|---|
| 1. Capture & ingestion | Pre-change Screenpipe commit (FORK); current Screenpipe (AVOID—license); OpenAdapt (PATTERN-ONLY); Pensieve (AVOID—no input events) |
| 2. PII redaction | Compromise (ADOPT advisory NER); Presidio (PATTERN-ONLY/optional sidecar); OpenRedaction (PATTERN-ONLY); Gitleaks detector patterns (PATTERN-ONLY) |
| 3. Timeline annotation | react-timeline-editor (ADOPT after spike); Omakase Player (conditional ADOPT); Label Studio (PATTERN-ONLY); WaveSurfer React (PATTERN-ONLY) |
| 4. Eval harnesses | promptfoo (ADOPT runner/reporter); Langfuse (PATTERN-ONLY); Braintrust AutoEvals (PATTERN-ONLY); OpenAI evals (AVOID) |
| 5. HITL/approvals | Bespoke SQLite approval service (build); HumanLayer (PATTERN-ONLY); gotoHuman SDK (PATTERN-ONLY); LangGraph interrupts (PATTERN-ONLY) |
| 6. Model client/cassettes | Vercel AI SDK (ADOPT); LiteLLM (PATTERN-ONLY); OpenRouter SDK (optional adapter/PATTERN-ONLY); MSW (ADOPT boundary tests) |
| 7. Document/freight/EDI parsing | PostalMime (ADOPT); pdf-parse + PDF.js fallback (ADOPT); SheetJS CE audited fork (FORK); EDIFlow (FORK candidate) |
| 8. Rules/registry | Bespoke Drizzle registry (build); json-logic-js (FORK only if needed); json-rules-engine (PATTERN-ONLY); node-rules (AVOID) |
| 9. Browser/portal | WXT (ADOPT); Playwright (ADOPT tests/replay); Stagehand v3 (PATTERN-ONLY until later automation); Browserbase (AVOID for M07) |
| 10. Ops/reporting | Drizzle (ADOPT); milestone-local SQLite durability (build only when proven); Evidence.dev (PATTERN-ONLY); BullMQ/pg-boss (horizon references) |

# Full scored candidate table

The health column is deliberately concise but dated. “Bus factor unclear” means the public evidence did not support a defensible count; the verdict is conservative. Source links point to operative repositories, releases, licenses, docs, or representative adverse issues, all accessed 2026-07-16.

| Candidate | Lane | License | Health — commits/issues/bus factor, dated | Stack fit | Verdict | Est. effort saved | Risk notes |
|---|---|---|---|---|---|---:|---|
| [Current Screenpipe](https://github.com/screenpipe/screenpipe) | Capture | **Screenpipe Commercial License; non-commercial/source-available** | Very active; releases and CI current in July 2026; broad contributor activity, but active Windows/updater/timeline/DB issues | Excellent local SQLite capture fit; Rust/Tauri binary behind TS adapter | **AVOID** | 8–12 wks technically | Commercial use requires a paid license; telemetry is enabled by default; current code cannot be treated as OSS. [License](https://github.com/screenpipe/screenpipe/blob/main/LICENSE.md), [license change](https://screenpipe.com/blog/screenpipe-license-update). |
| [Screenpipe pre-change commit](https://github.com/screenpipe/screenpipe/commit/892199f742e46d0c5d9e8c06687b35ca7c2b6547) | Capture | MIT at the audited pre-cutover tree; exclude separately licensed `ee/` | Exact boundary: commit `892199f…`, parent of the 2026-06-10 license-change commit `81e412ff…`; upstream remains active but post-cutover patches cannot be copied automatically | Closest fit to screen/OCR/window/input events and local DB; fixture-backed adapter remains M01 scope | **FORK** | **8–12 wks** | Loadstone inherits signing, OS permissions, security patches, schema drift, and likely low fork bus factor. Audit every file/dependency, archive the tree/license, preserve notices, avoid trademarks, obtain counsel. |
| [OpenAdapt Capture/Desktop](https://github.com/OpenAdaptAI/openadapt-capture) | Capture | MIT | Capture v0.5.4 released 2026-07-12; Desktop v0.3.2 released 2026-07-15; project explicitly pre-alpha with incomplete desktop integration | Records screen plus keyboard/mouse/window events; needs normalization and packaging | **PATTERN-ONLY** | 4–8 wks | Production readiness, permissions, Tauri IPC/updater, and packaging are unresolved. Candidate fallback if Screenpipe fork fails. |
| [Pensieve](https://github.com/arkohut/pensieve) | Capture | Apache-2.0 | v0.37.0 released 2026-06-19; active but maintainer/bus-factor evidence is limited | Local multi-display screenshots/OCR/indexing; no verified input-event stream | **AVOID** | 2–4 wks | Fails ADR-0010/M01 input-event alignment; remote-model configuration can expose captured data. |
| [Presidio](https://github.com/data-privacy-stack/presidio) | PII redaction | MIT | v2.2.363 dated 2026-06-28; active CI, Python-version matrix, Docker E2E, differential coverage; governance transitioned from Microsoft to community | Rich regex/NER/checksum recognizers, but Python service/process in TS app | **PATTERN-ONLY** | 1–2 wks only if NER needed | Upstream explicitly disclaims complete detection; deployment/model weight is negative for M01’s named patterns. [Limitations](https://presidio.dataprivacystack.org/analyzer/). |
| [Compromise](https://github.com/spencermountain/compromise) | PII redaction | MIT | v14.16.0 dated 2026-07-14; active tests/CI and releases; multiple contributors, with open name/tagging defects | Native local JS/TS heuristic NER | **ADOPT** | 0.5–1 wk | Advisory NER only; English-centric and known false positives/negatives. Never override deterministic detectors. |
| [OpenRedaction](https://github.com/sam247/openredaction) | PII redaction | MIT | Current repository advertises 570+ patterns; maintainer redundancy and independent test/issue evidence insufficient | TS/local pattern inventory is adaptable | **PATTERN-ONLY** | 1–2 wks | Health gate not proven; audit every pattern and disable network/AI paths. |
| [Gitleaks](https://github.com/gitleaks/gitleaks) | PII / credentials | MIT | v8.30.1 dated 2026-03-21; broad fixtures, race-enabled Go tests, active security maintenance; 262 open issues | Strong secret-pattern reference/CLI, not an embedded TS redactor | **PATTERN-ONLY** | 0.5–1 wk | Repository-secret rules are noisy on OCR prose; build runtime Luhn/credential detection in TS. |
| [Label Studio Community](https://github.com/HumanSignal/label-studio) | Annotation UI | Apache-2.0 | v1.23.0 dated 2026-03-13; large organization and test suite; 878 open issues indicates broad surface | Capable video/timeline labeling, but full Python app and foreign task/result schemas | **PATTERN-ONLY** | 0 net | Standalone frontend embedding is deprecated; schema/UI integration likely costs more than narrow Vite build. [Timeline docs](https://labelstud.io/tags/timelinelabels), [frontend docs](https://labelstud.io/guide/frontend.html). |
| [react-timeline-editor](https://github.com/xzdarcy/react-timeline-editor) | Annotation UI | MIT | v1.0.0 dated 2026-01-25; 79 commits, 40 open issues, small maintainer footprint | React/TS draggable ranges map cleanly to step boundaries | **ADOPT** | 1–2 wks | Gate adoption on keyboard/accessibility, virtualization, snapping, and local smoke tests; own an escape hatch if maintenance stalls. |
| [Omakase Player](https://github.com/byomakase/omakase-player) | Annotation UI | Apache-2.0 | tag 1.1.0/default branch dated 2026-07-16; 3 open issues and test directory; contributor history is effectively single-maintainer | TS frame-accurate player with point/duration marker tracks | **ADOPT** | 1–2 wks when playback needed | Clears the stated conjunctive health gate by current release, but bus factor is one: isolate behind a marker/playback adapter and retain a removal path. More media player than tagging form. |
| [WaveSurfer React](https://github.com/katspaugh/wavesurfer-react) | Annotation UI | MIT | Active WaveSurfer ecosystem; wrapper health is smaller and maintainer depth unclear | React waveform regions/timeline | **PATTERN-ONLY** | 0.5–1.5 wks | Audio is not core to M02 and mic is off by default; unnecessary media lifecycle complexity. |
| [promptfoo](https://github.com/promptfoo/promptfoo) | Eval harness | MIT | v0.121.19 dated 2026-07-14; ~9k commits, active releases/issues/PRs, substantial TypeScript tests | Excellent local Node/custom-assertion/report fit | **ADOPT** | **1–2 wks** | Keep Loadstone scorer authoritative. Pin current releases because security fixes are not backported; verify telemetry-off. [Security policy](https://github.com/promptfoo/promptfoo/security). |
| [Langfuse](https://github.com/langfuse/langfuse) | Eval/observability | MIT core, separate `ee` license | Active v3 releases in July 2026; large team/tests/issues; v4 architecture still moving | TS SDK, datasets/experiments/scores; heavy self-hosted service | **PATTERN-ONLY** | 1–2 wks for UI only | Path/image-level license audit required; operational database stack and evaluator reliability issues outweigh M04 need. [License](https://github.com/langfuse/langfuse/blob/main/LICENSE), [`ee` license](https://github.com/langfuse/langfuse/blob/main/ee/LICENSE). |
| [OpenAI evals](https://github.com/openai/evals) | Eval harness | MIT | Legacy Python repo; hosted Evals announced read-only 2026-10-31 and shutdown 2026-11-30 | Python/custom graders; poor TS/local fit | **AVOID** | 0–1 wk | Product deprecation, provider coupling, and cross-language bridge; no advantage over bespoke scorer plus promptfoo. |
| [Braintrust AutoEvals](https://github.com/braintrustdata/autoevals) | Eval harness | MIT | JS v0.3.0 dated 2026-06-09; active TS/Python package, platform maintained by Braintrust | Useful exact/heuristic/judge scorers; no Loadstone criticality model | **PATTERN-ONLY** | 0.5–1 wk | Managed-platform pricing/coupling; JSON serialization equality is not schema-aware per-field diffing. |
| [HumanLayer](https://github.com/humanlayer/humanlayer) | HITL approvals | Apache-2.0 | ~2k commits; last stable `codelayer-0.20.0` dated 2025-12-23; repository describes prior path as deprecated/public-issues-only | TS approval UX patterns | **PATTERN-ONLY** | 0.5–1 wk | Does not provide ADR-0005 hash/expiry/idempotency gate; successor/API direction uncertain. |
| [gotoHuman JS SDK](https://github.com/gotohuman/gotohuman-js-sdk) | HITL approvals | MIT client SDK; hosted service terms separate | Current TS SDK and docs; small SDK maintainer surface, hosted service health not inferable from OSS repo | Good optional inbox/edit/webhook integration | **PATTERN-ONLY** | 1–2 wks for UI | MIT client is not an OSS approval service. Data residency, DPA, pricing, webhook auth, uptime, and vendor schema are separate gates. |
| [LangGraph interrupts](https://github.com/langchain-ai/langgraphjs) | HITL approvals | MIT | Active July 2026 releases and large ecosystem; tests/docs current | Durable interrupt/checkpointer/thread pattern | **PATTERN-ONLY** | 0 | Violates no-framework constraint. Resume restarts the interrupted node, so pre-interrupt effects must be idempotent. [Interrupt docs](https://docs.langchain.com/oss/javascript/langgraph/interrupts). |
| [Inngest](https://github.com/inngest/inngest) | HITL approvals | Apache-2 SDKs; **SSPL server/CLI** | Active commercial project and SDKs | Durable waits/events, but service/runtime required | **AVOID** | 0–1 wk | Server/CLI fail the commercial-license gate and add orchestration not required by the fixed approval row. |
| [Vercel AI SDK](https://github.com/vercel/ai) | Model client | Apache-2.0 | `ai@7.0.30` dated 2026-07-16; broad maintainer base, frequent releases, extensive Vitest suite | Best TS provider/stream/schema/middleware/mock fit | **ADOPT** | **3–5 wks** | Major-version churn and provider-specific behavior; wrap all types and pin. [Testing](https://ai-sdk.dev/docs/ai-sdk-core/testing), [middleware](https://ai-sdk.dev/docs/ai-sdk-core/middleware). |
| [LiteLLM](https://github.com/BerriAI/litellm) | Model client/proxy | MIT core; separately licensed enterprise code | Very active rapid releases through July 2026, large Python test surface/team | Broad routing/cost/fallback proxy, but separate Python service | **PATTERN-ONLY** | 2–4 wks gateway work, minus 1–3 ops | Excessive for two providers; provider schema/SSE edge cases and rapid upgrades. A March 2026 reported package compromise makes provenance/pinning especially important. |
| [OpenRouter TypeScript SDK](https://github.com/OpenRouterTeam/typescript-sdk) | Model client | Apache-2.0 | v0.13.60 dated 2026-07-16; active but smaller, vendor-centered maintainer surface | Strong TS/streaming/JSON Schema/hooks for OpenRouter | **PATTERN-ONLY** | 1–2 wks for one adapter | Provider portability becomes OpenRouter-mediated service coupling; ESM-only constraint. Add only as an optional provider. |
| [Token.js](https://docs.tokenjs.ai/) | Model client | MIT | Current TS project, but release/issue/bus-factor evidence weaker than AI SDK | Basic provider/stream/tool/JSON abstraction | **AVOID** | 1–2 wks | Less evidence for middleware, deterministic testing, and structured-output guarantees; no advantage over AI SDK. |
| [MSW](https://github.com/mswjs/msw) | LLM cassettes | MIT | v2.15.0 dated 2026-07-08; active multi-maintainer project/tests; recent SSE concurrency/finalization work | Browser + Node request interception; hand-authored deterministic SSE | **ADOPT** | 1–2 wks | Use for boundary tests, not as canonical cassette store; exact SSE semantics still belong in fixtures. |
| [Nock](https://github.com/nock/nock) | LLM/HTTP cassettes | MIT | v14.0.16 dated 2026-06-26; mature Node project, active v15 work/tests | Excellent Node request assertions and ordinary replay; manual streams possible | **ADOPT** | 1 wk | Node-only; recorders do not reliably preserve token/chunk timing. Prefer MSW when shared browser/Node fixtures matter. |
| [Polly.js](https://github.com/Netflix/pollyjs) | LLM/HTTP cassettes | Apache-2.0 | v6.0.7 dated 2025-05-31; no release within 12 months and comparatively low activity | HAR-oriented ordinary HTTP recording | **AVOID** | 1 wk | Fails health gate and HAR does not faithfully preserve streaming chunk boundaries/timing. |
| [PostalMime](https://github.com/postalsys/postal-mime) | Document parsing | MIT-0 | v2.7.5 dated 2026-06-25; active encoding fixes; maintainer-backed project, though bus factor is not broad | TS declarations; Node/browser/worker; MIME headers/body/attachments | **ADOPT** | **2–3 wks** | Pin and fuzz malformed MIME. Chosen over Mailparser for new work per upstream guidance. |
| [Mailparser](https://github.com/nodemailer/mailparser) | Document parsing | MIT | v3.9.14 dated 2026-07-05, but upstream states maintenance-only and recommends PostalMime for new projects | Mature Node parser | **AVOID** | 3 wks | Recent publication does not reverse maintenance posture; avoid starting a migration immediately. |
| [pdf-parse 2.x](https://github.com/mehmet-kozan/pdf-parse) | Document parsing | Apache-2.0 | v2.4.5 dated 2025-10; active 2.x repository but smaller maintainer surface than PDF.js | TypeScript/Node text-first extraction with images/preliminary tables | **ADOPT** | **2–4 wks** | 2.x breaks old API assumptions; table extraction is not semantic. Pin and test adversarial PDFs. |
| [PDF.js](https://github.com/mozilla/pdf.js) | Document parsing | Apache-2.0 | v6.1.200 dated 2026-06-27; Mozilla-backed, broad contributors, extensive tests | Low-level PDF parsing/rendering; heavier Node integration | **ADOPT** | 3–5 wks where needed | Use as fallback/underlying engine, not the default abstraction; bundling/workers/font handling add weight. |
| [Unstructured](https://github.com/Unstructured-IO/unstructured) | Document parsing | Apache-2.0 core; transitive/optional assets vary | Active large project, tests/releases; production self-hosting requires substantial Python/container stack | Broad document partitioning/OCR, poor TS embedded fit | **AVOID** | 4–8 wks capability, negative net | Operational, model, dependency-license, auth, and monitoring burden exceeds M04 text-layer requirement. |
| [SheetJS CE canonical](https://git.sheetjs.com/SheetJS/sheetjs) | Document parsing | Apache-2.0 CE; Pro commercial | CE 0.20.3 is older than 12 months; canonical development/distribution moved to self-hosted Gitea, while GitHub stopped in 2024 and public npm `xlsx` remains 0.18.5; release/merge bus factor is not independently established | Strong JS workbook parsing, but provenance packaging must be isolated | **FORK** | **3–5 wks** | **LICENSE/DISTRIBUTION AMBIGUITY:** vendor an audited canonical commit/tarball, archive source/license/checksum, and name an update owner; do not rely on stale npm provenance. [Install docs](https://docs.sheetjs.com/docs/getting-started/installation/nodejs/). |
| [SheetJS GitHub/npm `xlsx`](https://github.com/SheetJS/sheetjs) | Document parsing | Historical Apache-2.0 snapshot | GitHub explicitly points to Gitea; npm release is stale | Familiar API but non-canonical supply path | **AVOID** | 0 | Loudly avoid unpinned/stale distribution even though CE code is permissive. |
| [ExcelJS](https://github.com/exceljs/exceljs) | Document parsing | MIT | Latest v4.4.0 dated 2023-10-19; issue activity continues but no release in >2 years; maintainer redundancy not enough to clear gate | Good TS workbook model | **AVOID** | 3–5 wks | Fails freshness gate absent an explicit maintained fork. |
| [Warp freight parser](https://github.com/wearewarp/warp-tools/tree/main/apps/freight-parser) | Freight parsing | MIT | Small current monorepo component; no broad maintainer/test evidence for parser | TS regex/text heuristics for rate-cons/BOL/invoices | **PATTERN-ONLY** | 1–3 wks | No OCR, narrow fixtures, likely carrier-template brittleness. No credible mature freight-specific parser was found. |
| [EDIFlow](https://github.com/ediflow-lib/core) | EDI parsing | MIT | v0.2.0 dated 2026-02-10, last update 2026-05-15; 141 commits; README claims 857 tests/90%+ critical coverage; very small/single-maintainer footprint | Promising TS X12/EDIFACT parse/validate/build | **FORK** | 3–6 wks | Health rule requires vendoring and owning conformance/security. Audit claimed tests and implement 204/210/214 profiles. |
| [node-x12](https://github.com/aaronhuggins/node-x12) | EDI parsing | MIT | Stable v1.6.1 from 2020, prerelease 2022; maintenance mode since 2021; later PR activity without release | Generic Node X12 parser/generator/query | **AVOID** | 2–4 wks | Fails freshness gate; a fork is possible but EDIFlow is a more current fork candidate. |
| [Stedi EDI platform/OSS bits](https://www.stedi.com/docs/edi-platform/operate/parse-edi) | EDI parsing | Mixed: some OSS artifacts; hosted parser commercial | Healthy commercial platform; no verified permissive embeddable 204/210/214 runtime | Strong hosted validation/transformation, not local OSS | **AVOID** | 4–8 wks as service | Hosted/vendor/data dependency and mixed artifact licensing. Parser-code licenses do not grant X12 standards-content rights. |
| [json-rules-engine](https://github.com/CacheControl/json-rules-engine) | Rules | ISC | package v7.3.2 dated 2026-02-16, but formal GitHub latest v6.5.0 from 2023; ~61 open issues and few visible core maintainers | TS JSON conditions/facts/operators | **PATTERN-ONLY** | 1–1.5 wks gross | Release-channel discrepancy, ESM/date/docs issues, and no governance lifecycle; adapter work erases savings. |
| [json-logic-js](https://github.com/jwadhams/json-logic-js) | Rules | MIT | v2.0.5 and last default-branch commit 2024-07-09; 84 open issues; contribution history is overwhelmingly one maintainer (91 top-author commits; other listed contributors one each) | Deterministic JSON expression interpreter | **FORK** | 0.5–1 wk if expressions needed | Fails health gate: no release within 12 months and effective bus factor one. Vendor only if a named Loadstone maintainer owns security/operator review and freezes allowed operators. It is not the registry. |
| [node-rules](https://github.com/mithunsatheesh/node-rules) | Rules | MIT | formal v9.0.0 from 2023; repo version work in 2025; limited maintainer depth | JS forward chaining, foreign object model | **AVOID** | <1 wk | Fails health/fit gates and supplies none of M03 governance. |
| [durable_rules](https://github.com/jruizgit/rules) | Rules | MIT | formal alpha release from 2014; limited 2025 compatibility maintenance | Python/C stateful engine, not TS-native | **AVOID** | 0 | Runtime and architectural mismatch; excessive complexity. |
| [WXT](https://github.com/wxt-dev/wxt) | Browser/portal | MIT | v0.20.27 dated 2026-06-23; default-branch activity 2026-07-11; named code owners and module contributors | TS Manifest V2/V3 extension framework | **ADOPT** | **1–2 wks** | Maintainer concentration, cross-browser permissions/CSP, and browser-store policy still require tests. |
| [Plasmo](https://github.com/PlasmoHQ/plasmo) | Browser/portal | MIT | latest visible release/main activity 2025-05-17; maintainer roster less transparent | TS/React extension framework | **AVOID** | 1–2 wks | Just outside freshness gate on survey date and weaker browser-platform maintenance signal than WXT. |
| [Playwright](https://github.com/microsoft/playwright) | Browser/portal | Apache-2.0 | v1.61.1 dated 2026-06-23; Microsoft-backed, broad maintainers, extensive cross-browser tests | Excellent TS codegen, traces, storage state, HAR mocking | **ADOPT** | **1–2 wks** | Not the attended capture shell. Trace viewing is not execution replay; request routing can alter normal HTTP caching. |
| [Stagehand v3](https://github.com/browserbase/stagehand) | Browser/portal | MIT | v3.7.x dated July 2026; active organization/tests/releases/issues | TS/Zod, DOM-first observe/extract/act over browser sessions | **PATTERN-ONLY** | 2–4 wks later | Defer until scoped automation. Known reports cover storage persistence, CDP races, cache misses, Zod/provider compatibility. [Issues](https://github.com/browserbase/stagehand/issues). |
| [Browserbase](https://www.browserbase.com/) | Browser/portal | Hosted commercial platform; individual SDK/OSS projects vary | Active company/service; service health is not an OSS repo property | Remote browser sessions/contexts | **AVOID** | 2–3 wks remote infra | Conflicts with local-first attended capture; privacy, network, vendor, pricing, and context-cache limits. |
| [Temporal TS SDK](https://github.com/temporalio/sdk-typescript) | Ops/queues | MIT | v1.20.3 dated 2026-07-15; broad team, ~1.4k commits, 157 issues, strong tests | Excellent TS durable workflows, requires Temporal service | **PATTERN-ONLY** | Negative now | SQLite is a dev-server option, not a drop-in app queue; service/framework violates ADR-0009. |
| [BullMQ](https://github.com/taskforcesh/bullmq) | Ops/queues | MIT | v5.80.x dated 2026-07-16; ~3.5k commits, active team/tests, 279 issues | Mature TS queue; requires Redis | **PATTERN-ONLY** | Negative now | Reconsider only for measured distributed workers/rate limits; Redis violates SQLite-first current deployment. |
| [pg-boss](https://github.com/timgit/pg-boss) | Ops/queues | MIT | v12.26.1 dated 2026-07-16; ~1.6k commits, 18 issues, active maintainer set/tests | Node relational queue; requires PostgreSQL 13+ | **PATTERN-ONLY** | Negative now | Strong future candidate only after a Postgres ADR; not a configuration-only addition today. |
| [Liteque](https://github.com/hoarder-app/liteque) | Ops/queues | MIT | v0.8.0 dated 2026-01-02; 55 commits, 1 issue, CI/Vitest, very small maintainer footprint | SQLite-native TS queue | **PATTERN-ONLY** | 1–2 days | Concurrency/crash semantics insufficiently documented; bespoke narrow jobs table is easier to verify. |
| [Drizzle ORM](https://github.com/drizzle-team/drizzle-orm) | Ops/database | Apache-2.0 | active releases through 2026-03-27; large team/community/tests/issues | Native TS, SQLite/Postgres/MySQL, migration tooling | **ADOPT** | **2–4 wks** | Pin versions; test blank and upgrade migrations; keep JSON Schema authoritative. [Migrations](https://orm.drizzle.team/docs/migrations). |
| [Evidence.dev](https://github.com/evidence-dev/evidence) | Ops/reporting | MIT | v40.1.8 dated 2026-02-06; ~10k commits, 249 issues, active organization | Markdown/SQL static dashboards | **PATTERN-ONLY** | 3–7 days when needed | Passes license/deployment gates but adds a large build surface for one monthly report. Adopt only after interactive demand. |
| [Observable Framework](https://github.com/observablehq/framework) | Ops/reporting | ISC | v1.13.4 dated 2026-03-02; ~1.2k commits, 141 issues, active organization | Static data loaders plus JS visualization | **PATTERN-ONLY** | 3–7 days when needed | More chart code and browser build complexity than plain Markdown; better for exploratory custom visualization. |

# Lane conclusions

## 1. Capture and ingestion

The current product is the strongest technical fit and a hard license failure. A pre-change MIT fork is the only high-leverage path found, but it converts upstream bus factor into Loadstone’s responsibility and must not silently consume post-cutover fixes. OpenAdapt is the fallback prototype; Pensieve is not a substitute because screenshots without input events do not satisfy ADR-0010.

## 2. PII redaction

M01’s named detections are small and deterministic: implement regex, Luhn/checksum, credential-context rules, replacement tokens, recursive output scanning, and golden false-positive/false-negative cases directly. Compromise can add cheap local NER recall; Presidio is useful only if evaluation later demonstrates enough missed contextual PII to justify a Python sidecar. No detector is a privacy guarantee.

## 3. Timeline annotation

Label Studio confirms the interaction model but not the integration choice. A Loadstone-owned Vite UI using a small timeline component preserves keyboard speed, local-only operation, and contract fidelity with less code than adapting Label Studio’s task model. Keep playback libraries optional so M02 does not become a media workstation.

## 4. Evaluation

Promptfoo is the best runner, not the spec. The source of truth remains a recursive schema-aware scorer that emits per-field diffs, applies Loadstone’s critical/major/minor weights, enforces all-critical strict document accuracy, compares expected routing, aggregates model-call cost/latency, and implements M03’s `Evaluator`. Langfuse is operationally disproportionate; OpenAI evals is a poor/deprecating fit; AutoEvals adds little.

## 5. Human approval

The fixed `approval` schema and ADR-0005 transaction are the product safety boundary, so a hosted inbox or graph interrupt cannot own it. Borrow pause/resume and notification patterns, but persist and validate exact payload/hash/actor/time/expiry/idempotency/compensation locally. External review UIs remain replaceable projections of a local row.

## 6. Model abstraction and cassettes

AI SDK should sit below a Loadstone-owned interface so major changes and provider-specific types cannot leak into extraction. Record **semantic application cassettes** after provider normalization: canonical request key, selected provider/model, normalized stream events, final parsed result, usage, pinned price calculation, cost, and latency. MSW/Nock test wire boundaries; raw HAR/Polly recordings are not authoritative because they are provider-specific and do not preserve meaningful stream chunks reliably.

## 7. Document and EDI parsing

Adopt format primitives, not domain interpretation. PostalMime and pdf-parse/PDF.js, plus a provenance-vendored SheetJS CE fork if its audit clears, remove commodity work; Loadstone still owns attachment precedence, freight fields, ambiguity routing, and schema validation. No mature freight-specific rate-confirmation/BOL parser passed the health/fit gate. For EDI, EDIFlow is a plausible fork seed, but X12 204/210/214 implementation-guide content has separate licensing: [X12 IP use](https://x12.org/products/ip-use) and [licensing program](https://x12.org/products/licensing-program) must be reviewed before shipping schemas or guide-derived tables.

## 8. Rules and registry

Bespoke is correct. A general evaluator saves at most a week while adding an alternate rule schema and still leaving all governance work. At RDS scale, indexed SQLite filters and deterministic ordering are simpler, safer, and more testable than a rules framework.

## 9. Browser and portal

WXT is the attended capture shell; Playwright is the test/replay tool. Stagehand’s DOM-first approach aligns with the M07+ horizon, but `act()` and cloud browser sessions do not belong in read-only M07. If later adopted, isolate Stagehand, pin it, cache deterministic observations, screenshot every action, and force HITL on DOM drift exactly as ADR-0002 requires.

## 10. Operations glue

Do not add a queue product before a queue problem exists. If a milestone proves it needs durability, implement and verify a milestone-local jobs mechanism; ADR-0001 allows extracting shared queue fabric only from multiple working paths at M08+. Plain Markdown fulfills M11; Evidence.dev is the first reporting product to reconsider when interactive filtering is requested.

# Anti-confirmation checks on the top recommendations

## Pre-relicense Screenpipe fork

The negative search found the central issue rather than a minor caveat: Screenpipe changed to a commercial source-available license in June 2026. Current code is therefore ineligible, and a historical fork cannot cherry-pick later fixes without license/provenance review. Public reports also describe Windows audio exclusions, updater relaunch failures, timeline behavior defects, SQLite lock contention/slow search, and possible frame loss; the fork needs soak tests, two named maintainers, security triage, and a replacement plan.

Sources: [license announcement](https://screenpipe.com/blog/screenpipe-license-update), [current license](https://github.com/screenpipe/screenpipe/blob/main/LICENSE.md), [issues](https://github.com/screenpipe/screenpipe/issues), [testing](https://github.com/screenpipe/screenpipe/blob/main/TESTING.md).

## Vercel AI SDK

The negative search found meaningful major-version churn: v6/v7 removed or renamed mock APIs and changed provider behavior, and provider-specific compatibility issues recur. This does not outweigh the integration savings, but it requires a Loadstone-owned boundary, a pinned major, provider contract tests, and deliberate upgrades rather than floating versions.

Sources: [v7 migration guide](https://ai-sdk.dev/docs/migration-guides/migration-guide-7-0), [representative issue](https://github.com/vercel/ai/issues/8662), [testing API](https://ai-sdk.dev/docs/ai-sdk-core/testing).

## PostalMime, pdf-parse, and SheetJS CE

PostalMime is recommended by the Mailparser maintainer for new work, but malformed MIME and charset edge cases still require fixtures. pdf-parse 2.x is a different API line from the long-circulated 1.x package and has a smaller maintainer surface than PDF.js. SheetJS has the largest supply-chain warning: the canonical source moved to self-hosted Gitea while GitHub/npm artifacts are stale; adoption is permitted only from a pinned, archived, license-reviewed canonical revision.

Sources: [PostalMime](https://github.com/postalsys/postal-mime), [Mailparser](https://github.com/nodemailer/mailparser), [pdf-parse releases](https://github.com/mehmet-kozan/pdf-parse/releases), [SheetJS mirror notice](https://github.com/SheetJS/sheetjs), [SheetJS installation](https://docs.sheetjs.com/docs/getting-started/installation/nodejs/).

## WXT and Playwright

WXT is current, but browser-extension permission, CSP, service-worker lifecycle, and cross-browser differences remain application risks, and ownership is more concentrated than Playwright’s. Playwright traces are inspectable records, not arbitrary action replay, and HAR interception can change normal browser caching. M07 needs explicit offline extension tests rather than assuming these tools reproduce an operator session.

Sources: [WXT](https://github.com/wxt-dev/wxt), [Playwright codegen](https://playwright.dev/docs/codegen), [trace viewer](https://playwright.dev/docs/trace-viewer-intro), [mock APIs](https://playwright.dev/docs/mock).

## promptfoo

The negative search found open questions around weighting semantics, multi-rubric judge cost, and telemetry behavior. Loadstone must not map generic assertion `weight` directly to criticality without its own tests, and CI must verify no network traffic in fixture mode. Promptfoo’s security policy says fixes are not backported, so the dependency must remain current and pinned.

Sources: [assertions](https://www.promptfoo.dev/docs/configuration/expected-outputs/), [Node API](https://www.promptfoo.dev/docs/usage/node-package/), [telemetry](https://www.promptfoo.dev/docs/configuration/telemetry/), [security](https://github.com/promptfoo/promptfoo/security), [issues](https://github.com/promptfoo/promptfoo/issues).

# ADR challenges

No surveyed project justifies reversing the settled TypeScript monorepo, SQLite-first, no-fine-tuning, no-multi-agent-framework, or attended DOM-first decisions.

One decision needs clarification **below ADR level but before M01 implementation**: the M01 spec names Screenpipe as its source, while the current upstream is no longer permissively licensed for commercial use. The evidence supports either (a) a new decision record authorizing and governing a provenance-bounded fork of the last MIT revision, or (b) changing the M01 adapter target. It does **not** support treating current Screenpipe as ordinary OSS.

A second future licensing decision may be needed before EDI becomes scheduled: X12 parser code can be open source while X12 standards, implementation guides, schemas, codes, and derived tables remain separately licensed. This is a procurement/content-rights gate, not an argument against deterministic EDI parsing.

# Do NOT adopt

This list is intentionally blunt so future sessions do not repeatedly reopen failed options without new evidence.

- **Current Screenpipe:** commercial source-available license; not eligible OSS for this product.
- **Pensieve as M01 capture:** no verified input-event stream, so it cannot support event alignment or production-grade segmentation.
- **Presidio as mandatory M01 infrastructure:** Python/service/model burden exceeds the named deterministic redaction requirements; use only after measured recall evidence.
- **Label Studio as the embedded M02 app:** application and schema impedance exceed the narrow Vite UI’s build cost.
- **OpenAI evals:** Python/provider coupling plus hosted-product retirement; promptfoo and bespoke scoring fit better.
- **Langfuse as the M04 evaluator:** mixed license boundary and large self-hosted operational stack; useful only as a later observability reference.
- **HumanLayer, gotoHuman, LangGraph, or Inngest as approval authority:** none replaces ADR-0005’s local transaction; Inngest server also fails the SSPL gate.
- **LiteLLM proxy for the initial two-provider client:** powerful but operationally excessive; use AI SDK in process.
- **Polly.js for LLM streams:** stale release and HAR-level replay does not preserve semantic chunk events.
- **Mailparser for new code:** upstream recommends PostalMime and keeps Mailparser in maintenance mode.
- **Unstructured in M04:** Python/container/transitive-dependency burden for capabilities explicitly out of scope.
- **Unpinned npm `xlsx` or the stale SheetJS GitHub mirror:** canonical-source ambiguity is a supply-chain risk even though SheetJS CE is Apache-2.0.
- **ExcelJS:** no release since 2023; fails the health gate without an explicit fork.
- **Warp freight parser as a production dependency:** useful prototype only; small, heuristic, no OCR, inadequate bus-factor/test evidence.
- **node-x12:** maintenance mode and stale releases.
- **Stedi as OSS parser:** hosted commercial platform and mixed OSS artifacts; not an embeddable permissive runtime.
- **json-rules-engine/node-rules/durable_rules as M03:** expression evaluation is not governed registry lifecycle; the frameworks add schema/runtime cost.
- **Plasmo for a new M07 extension:** stale relative to WXT and weaker ownership/maintenance signals.
- **Stagehand or Browserbase in M07:** automation/cloud sessions are outside the attended read-only milestone. Reconsider Stagehand only for later bounded automation.
- **Temporal, BullMQ, or pg-boss now:** each introduces a service/runtime that conflicts with SQLite-first needs; retain as horizon references.
- **Evidence.dev or Observable Framework for the first M11 report:** both are permissive and viable, but plain Markdown meets the requirement with less surface.

# Suggested `TRACKING.md` deferred observations

The following are suggested entries only; this survey does **not** edit `TRACKING.md`.

- **M01 — Capture dependency license gate:** Current Screenpipe moved to a commercial source-available license in June 2026. M01 still builds its specified fixture-backed `readScreenpipe` adapter. Separately decide whether real capture uses audited pre-change commit `892199f742e46d0c5d9e8c06687b35ca7c2b6547` or a paid recorder; require file/dependency audit, two-OS spike, telemetry-off verification, and named fork maintenance owner.
- **M01 — Redaction escalation criterion:** Start with deterministic TypeScript regex/Luhn/credential detectors plus recursive leak tests. Add Compromise or a Presidio sidecar only if a labeled corpus demonstrates material missed PII and records the recall gain versus deployment cost.
- **M02 — Timeline component spike:** Test `react-timeline-editor` for keyboard-only boundary edits, snapping, virtualization, accessibility, and exact schema export before adopting; fall back to bespoke ranges if it fails.
- **M04 — SheetJS provenance gate:** Do not install stale npm `xlsx`. Pin and archive a canonical SheetJS CE source revision and operative Apache-2.0 license, or replace it with a narrow OOXML implementation.
- **M04 — Semantic cassette format:** The M04 spec keys cassettes by input hash. If a richer key is needed, specify canonical fields, SHA-256 algorithm, prompt/provider/model/version namespacing, and collision behavior before changing that contract. Cassette bodies should store provider-normalized stream events, final parsed output, usage, cost, and latency; raw HTTP/HAR remains diagnostic only.
- **M04 — Promptfoo boundary:** promptfoo may execute/report evals, but the Loadstone recursive weighted scorer and M03 `Evaluator` remain authoritative; verify telemetry-off and no-network fixture mode.
- **M04+ — EDI rights:** Before shipping 204/210/214 profiles or guide-derived tables, verify X12 content licensing separately from parser-code licenses. EDIFlow is a fork candidate, not an approved dependency.
- **M06 — External HITL UI:** Any gotoHuman-class integration is a replaceable projection of the local approval row. External decisions must be authenticated and revalidated locally against payload hash, expiry, version, and idempotency.
- **M07 — Extension choice:** Use WXT for attended DOM capture and Playwright for tests. Stagehand remains deferred until a scoped automation spec with deterministic cache, screenshot audit, and DOM-drift HITL exists.
- **M05+ — Queue threshold:** Do not predeclare shared queue fabric. If a future milestone demonstrates resumability needs, build its smallest verifiable local mechanism; at M08+, extract common Drizzle/SQLite jobs only if multiple working paths converge. Reconsider BullMQ/pg-boss/Temporal only after measured distributed-worker or durable-long-timer requirements.
- **M11 — Reporting threshold:** Generate Markdown first; reconsider Evidence.dev only when leadership requests interactive filtering/drill-down that cannot be met by the monthly artifact.

# M00–M04 re-scope suggestions before building

## M00

No material scope change. Keep Drizzle migration use explicit and avoid prematurely scaffolding queue/model/eval frameworks. Add dependency-license archiving to the eventual supply-chain process, especially for vendored/forked code, without expanding M00 into a platform milestone.

## M01

Re-scope the real-recorder dependency decision, not M01’s frozen contract: M01 still implements the specified fixture-backed Screenpipe-format adapter and closed `capture_session` source values. Separately freeze exact pre-change commit `892199f742e46d0c5d9e8c06687b35ca7c2b6547` if the fork audit clears, or procure a paid recorder. A different recorder/adapter target requires a future spec and any necessary versioned schema/fixture change. Keep baseline redaction TypeScript-native; Presidio should not become a build prerequisite unless a labeled redaction evaluation shows a recall gap.

## M02

Keep the plain Vite app and add a short component spike before committing to a timeline library. Do not adopt Label Studio’s server or task schema. If Omakase/media playback is not required to meet the 1.5× tagging target, leave it out.

## M03

No scope change: bespoke is validated. Make any expression-language support explicitly optional and subordinate to the frozen `rule` schema; do not let adoption of json-logic broaden M03 into a general rules platform.

## M04

Replace the generic “SheetJS” dependency statement with a provenance-vendored SheetJS CE fork or a named fallback because npm/GitHub are not canonical and CE’s release does not clear the health gate. Adopt PostalMime, pdf-parse/PDF.js, AI SDK, and optional promptfoo, but retain the spec’s input-hash cassette key unless a namespaced canonical-key amendment is defined; Loadstone’s weighted scorer—not promptfoo’s generic weights—remains the acceptance authority. Freight-specific mapping remains bespoke **inside M04**. EDI profiles remain out of scope unless separately specified with dedicated fixtures and X12 rights. Preserve the Vooma contract-scope prerequisite before targeting order workflows RDS already licenses.
