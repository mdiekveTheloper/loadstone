# M01 — Capture ingestion (Screenpipe → normalized sessions)

**Objective:** turn raw Screenpipe capture (its local SQLite + media) into validated `capture_session` documents with allowlist enforcement, redaction, and session splitting — the pipeline every recording flows through before anyone (human or model) sees it.

**Depends on:** M00. **Human prerequisites:** none for build (synthetic golden fixture ships in this milestone); one real scrubbed Screenpipe export upgrades the fixture suite when available (HUMAN_DEPENDENCIES).

## Deliverables

`packages/capture-ingest`:

- `readScreenpipe(dbPath, mediaDir, range)` — adapter over Screenpipe's local store (frames+OCR, app/window meta, input events if present). Isolate ALL Screenpipe-format knowledge here (their schema may change; nothing else in the repo may know it).
- `normalize(raw, config)` → `CaptureSession[]`: applies app allowlist (drop non-matching frames AND their input events), redaction pass, session splitting, pseudonymization (operator map from config, never legal names).
- `redact(text)` — pattern pass over `x-redaction` fields: credentials (`password|pwd|token|api key` + trailing value), SSN-like, credit-card-like (Luhn), email→`⟨email⟩`, phone→`⟨phone⟩`. Typed content is never stored (key_burst_len only) — redaction applies to OCR/window-title/narration text.
- `split(frames, events, gapMinutes=20)` — idle gap ⇒ new session; sessions bounded at 4h.
- CLI: `pnpm ingest --db <path> --media <dir> --out fixtures|.data --operator op_x --allowlist configs/allowlist.rds.json`
- `configs/allowlist.rds.json` — starter allowlist: Aljex (browser host patterns), Greenscreens, Excel, Outlook/Gmail hosts, named customer-portal hosts; explicit denylist note: password managers, personal browsing, Teams/Slack DMs.

## Acceptance tests

1. **Golden normalization:** `fixtures/capture/screenpipe-golden/` (synthetic Screenpipe-format SQLite built by testkit) → `normalize` → matches `fixtures/capture/expected/golden-sessions.json` byte-for-byte after ULID/timestamp freezing; output validates against schema.
2. **Allowlist enforcement:** fixture containing frames from `1Password` and `chase.com` → zero frames/events from those sources in output; count assertions exact.
3. **Redaction:** fixture OCR containing `password: hunter2`, a 16-digit Luhn-valid number, and an SSN pattern → none of the raw values appear ANYWHERE in serialized output (recursive grep test); redaction placeholders present.
4. **Session split:** fixture with a 25-min idle gap → exactly 2 sessions with correct boundaries; 3h59m continuous → 1 session; 4h01m → 2.
5. **Event alignment:** every input_event ts within its session's [started_at, ended_at]; monotonic non-decreasing; app_switch events agree with frame app changes.
6. **Consent guard:** raw capture flagged with mic audio present + `mic_mode=off` in config → ingestion refuses with explicit error (never silently strips).
7. **Idempotency:** running ingest twice over the same range produces the same session_ids (deterministic derivation from operator+start ts), no duplicates persisted.

## Out of scope

Tagging, any LLM call, any UI, uploading anywhere (local filesystem only), Screenpipe purchase/install automation.

## Pitfalls

- Screenpipe's schema is undocumented and versioned loosely — the adapter must fail loudly on unknown schema versions, never guess.
- Media files (frames) stay on disk, referenced by relative path; only metadata enters the session JSON. `.gitignore` covers `.data/` and all media dirs.
- OCR text volume is large: store per-frame OCR only when the frame's app is in the allowlist AND text differs from previous frame (dedupe), else omit.
