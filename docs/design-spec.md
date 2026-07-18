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
