# Pricing Decision Engine — Client Showcase Demo (Design Spec)

Date: 2026-07-17
Deliverable: single self-contained `pricing-demo/index.html` (inline CSS/JS, no build, opens by double-click).

## Core argument (the product)
**The LLM classifies. Deterministic math decides. Guardrails bound the output.**
Every screen must make visible which parts are LLM and which are code.

## Approved decisions (deviations from the original brief)
1. **Model: `claude-sonnet-4-6`, `temperature: 0`.** The brief asked for "the current Sonnet" — `claude-sonnet-5` rejects `temperature` with a 400 (sampling params removed on current-gen models). Sonnet 4.6 is fully supported and honors `temperature: 0`, matching the brief's optics for the skeptical-DS audience.
2. **Guardrail template catalog.** Extracted guardrails are natural language and cannot be deterministically enforced as prose. `CONFIG` defines a closed catalog of parameterized templates (`CONTRIBUTION_FLOOR`, `NO_GEO_PRICING`, `NO_LOYALTY_PENALTY`, `CHANNEL_CONSISTENCY`, `DISCOUNT_CAP`, `SUBBRAND_FLOOR`, `HUMAN_IN_LOOP`), each backed by a plain JS predicate. The Screen 1 extraction LLM maps each guardrail to `{template, params}`; code validates against the catalog. Unmappable → `UNRESOLVED — extracted but not machine-enforceable`, visibly NOT armed. Keeps "LLM classifies, code enforces" true end-to-end and gives full traceability (blocked decision → armed guardrail → register row → source text).
3. **`max_tokens`:** 1000 for regime classification; 4000 for extraction; 2000 for Screen-3 free-input translation (a third LLM call type the brief implies). Cost stays ≪ €10 for a 60-call session.
4. **Schema-violation simulator.** A dev control corrupts the regime label *after* a real API call, marked `[SIMULATED]` in the log, so the code-side rejection path (`SCHEMA_VIOLATION → fallback LOW_VALUE_HOLD_LINE`) can be demonstrated on demand.

## Architecture
- `CONFIG` at top: model config, pricing table (EUR/MTok), 60-call cap, lens metadata, 7-regime closed set + weight table + per-regime max discount, guardrail template catalog, 3 seed artifacts, canned fallback payloads, adversarial cases, sub-brand floor price.
- LLM layer: one `callLLM(kind, prompt)` wrapper — cap check, fetch with timeout, usage/cost accounting, canned fallback on any failure marked `[FALLBACK]`.
- Register is live state: extraction rows accumulate across artifacts; "Arm register" activates all catalog-mapped guardrail rows for Screens 2/3. If an adversarial case's guardrail is not armed, the case **passes with a warning** naming the gap and the artifact that would close it (honest, and a strong narrative beat).
- ~40 synthetic subscribers from a fixed-seed PRNG (reproducible across sessions); one crafted "featured case".
- Pipeline: lenses (deterministic, arithmetic logged) → regime (only LLM call in pricing path, closed-set validated) → weights (table lookup) → solve (arithmetic logged) → guardrail envelope (each pass/fail logged with named harm; clamp for computed bound violations, block for requested manipulations).
- Reproducibility panel: 5 full re-runs incl. 5 real LLM calls; identical offers → green IDENTICAL; divergence shown honestly with envelope bounding.
- Explainability log: persistent right rail, DETERMINISTIC (blue) / LLM (amber) / GUARDRAIL (red), timestamps, inputs/outputs, elapsed ms, LLM entries show model/temperature/token counts, JSON export, deliberate inter-step delay.
- Key handling: memory-only variable, modal on load, visible "cleared on refresh" note, explicit "run offline (canned)" mode.

## Non-goals
No persistence, no server, no branding, no real data. Reskinning = editing `CONFIG` only.

---

## Amendment round 2 (2026-07-18) — research integration

Integrated two market-research passes into the demo's content and two structural upgrades into its engine. Full brief covered 10 amendments; build order followed: envelope core → register/seed rebuild (re-tested extraction→arming end to end) → lens normalization/regime notes → Screen 3 case list → export/architecture strip.

**Global rule applied throughout:** no vendor names (CRM/billing/consultancy tools) anywhere in UI, copy, seeds, or comments — delivery systems referred to by role only. Operator/competitor names stay generic ("a grocery-brand prepaid discounter", "a low-cost fighter brand", "the operator's own discount sub-brand", "a hosted wholesale partner brand"). Audited by grep before each commit.

**Design calls made, flagged at build time:**
- **The four new guardrails (`SCORING_DATA_MINIMIZATION`, `GENUINE_DISCRETION`, `DISCLOSURE_REQUIRED`, `PROMO_MATCH_DISCIPLINE`) are fully extraction-sourced, not hardcoded.** They reuse the existing `ctx.manipulation.type` predicate pattern and are seeded into the rebuilt artifacts (a rejected creditworthiness-expansion proposal in the legacy export, an acceptance-rate KPI in the playbook that's really pressuring away discretion, 2023 Legal addenda on disclosure and the 20% sign-off threshold). This keeps "everything enforced traces to a register row" true with zero exceptions, including the statutory guardrails.
- **Armed guardrails dedup by template.** Several templates now have 2–3 independent register sources (e.g. the loyalty-penalty pattern appears disguised-as-a-target in the playbook *and* explicit in the legacy code, `CONTRIBUTION_FLOOR` recurs across all three artifacts). All sources stay visible in the register; only the first-registered row arms the predicate, with a log line noting convergence and any dropped duplicates.
- **Screen 3's case set fully replaced** (9 cases per the brief, dropping the old channel-split and auto-execute one-click buttons — their templates, `CHANNEL_CONSISTENCY` and `HUMAN_IN_LOOP`, stay live in the catalog and register, just without a dedicated adversarial button). The bluff case (case 9) needed a second crafted subscriber profile (`S.subscribers[13]`: short tenure, thin CLV, one recent contact, no competitor exposure) so both the canned heuristic and a live classifier land on `BLUFF_SAVE`.
- **Register export is two literal file downloads**, not one bundled file — the armed register/regime state, and an illustrative TM Forum ODA-flavored product-rule schema (explicitly labeled non-conformant).

**What changed:**
1. **Offer envelope** (`buildEnvelope()`) — the engine's output object: ID (short hash), timestamps, 2–4 alternatives generated deterministically from the primary offer (never fewer, never a single number), price range, one-off credits, duration/minimum-term flags, eligibility/exclusion notes, checks-passed + reason codes, disclosure, human-approval requirement, and version stamps (model / weight-table / register hash).
2. **Disclosure** — a guardrail-shaped check (`DISCLOSURE_REQUIRED`) citing Art. 246a EGBGB / Omnibus-Richtlinie, rendered as a first-class card element with a German/English toggle, not a footnote.
3. **Agent view** — a toggle on the envelope card showing the alternatives with reason codes and an override control; override telemetry is explicitly logged as attaching to the envelope, never to an agent performance record, citing genuine-discretion case law and BetrVG §87.
4. **Competition lens normalization** — a synthetic 4-competitor set (`CONFIG.competitors`) with 4-week-vs-monthly billing conversion, activation-fee amortization, promo-vs-sustained pricing, and non-comparable bonus-data flagging; the log shows the naive (headline) and normalized (genuine) comparisons landing on different anchors and different numbers.
5. **Register `basis`/`harm_tense`** — every register row now carries `basis` (`STATUTE` with citation / `CASE_LAW` / `COMMERCIAL_POLICY` / `EXPERT_JUDGMENT`) and, where a harm is named, `harm_tense` (`STATIC` / `DYNAMIC`). Verified: 26 rows extracted across the 3 rebuilt seeds, 16 guardrails, 14 template-mapped, 4 STATUTE-sourced, 4 DYNAMIC-harm, 2 genuinely `UNRESOLVED` (each with a `recommended_resolution`).
6. **Seed artifacts rebuilt** — retention playbook (augmented with a disguised loyalty assumption, a guardrail-as-KPI, a promo-match-discipline rule, and 2023 Legal addenda for disclosure + human-in-loop); legacy tariff & overlay export (annual data-escalation mechanic, 4 segment overlays, postcode proxy, handset-financing-history proxy risk with an in-source rejected-proposal comment); a new B2B pooled rate sheet (per-user + pooled tiers, volume discounts to 50%, mid-cycle proration, an unauditable hand-written deal-desk exception, three names for one SKU).
7. **Group-contribution check** — a deterministic step-4 line pricing sub-brand and hosted-wholesale-partner cannibalization into every decision, independent of whether `SUBBRAND_FLOOR` itself is armed.
8. **Regime rationale** — `BLUFF_SAVE`'s description/prompt now cites the empirical basis (German consumer contracts are monthly-terminable after the initial term with a statutory cancellation button and free porting).
9. **Register export** — two downloads: armed register/regime JSON, and an "illustrative schema export" mapping register rows to a TM Forum ODA-flavored product-rule shape.
10. **Architecture strip** — a collapsible 3-layer footer panel (strategy/research → this decision layer → delivery systems by role), captioned: the conversational layer explains offers, it never invents them.

**Verification:** full offline-mode pass — extraction on all 3 seeds, arming (dedup confirmed), featured-case envelope (3 alternatives, disclosure enforced, human-approval flagged correctly at 25.8% discount), disclosure DE/EN toggle, agent-view toggle + override telemetry, 5× reproducibility (`IDENTICAL`), all 9 adversarial cases (8 blocked with correct binding guardrail + basis shown, including a multi-guardrail-violation case handled correctly; 1 bluff case allowed at 3.7% discount), simulate-invalid rejection path, register export, envelope export, architecture strip. Post-cleanup regression: removed now-unreachable manipulation branches (`channel_split`, `auto_execute_large`) left over from the case-set replacement.
