# Glossary

**Aljex** — Descartes Aljex, RDS's TMS (system of record for loads). "Aljex Live API": per-tenant REST API; minimal server-side validation; no record locking (see ADR-0005).
**BOL / POD** — Bill of lading / proof of delivery documents.
**Capture session** — One recorded working period on one operator's machine (frames + input events + optional narration), normalized per `capture_session.schema.json`.
**Check call** — Status call/email to a carrier about an in-transit load.
**Cover / covered** — Assigning a carrier to a load. "Uncovered" = booked but no carrier yet.
**Detention / lumper / accessorial** — Extra charges beyond linehaul (waiting time, unloading labor, etc.).
**Eval case** — A labeled example (input + frozen context + expected output) used to measure agent accuracy; the unit of ground truth (ADR-0011).
**FSC** — Fuel surcharge.
**Load / shipment / order** — One movement of freight; in Aljex identified by a pro number. Canonical internal representation: `load_state.schema.json`.
**Load board** — DAT / Truckstop: marketplaces where brokers post loads for carriers.
**Playbook** — Versioned, structured SOP for one workflow; steps reference rules; drafted from tagged capture sessions.
**Pro number** — Aljex's load identifier.
**Rate con** — Rate confirmation: the contract document sent to a carrier for a load.
**Rule** — One atomic, plain-English operating fact with taxonomy metadata (customer/facility/carrier/topic), lifecycle proposed → backtested → active (schema: `rule.schema.json`).
**Spot quote** — One-off price for a load (vs. contract/award pricing). Jeremy's workflow: 500–600/day across customer portals.
**Tender** — Customer's offer of a load to the brokerage (email, EDI, or portal).
**TMS** — Transportation management system.
**Touch / no-touch** — Human interaction with a load/task; "no-touch %" always needs its denominator stated (see Chain's tiered disclosure model).
