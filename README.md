# Pricing Decision Engine — Demo

A single-file, shareable demo of an AI pricing decision engine, built as a sales/showcase asset for a client meeting. Not a product — an instrument that makes one argument visible:

**The LLM classifies. Deterministic math decides. Guardrails bound the output.**

Every step in the pipeline is tagged and logged as `DETERMINISTIC`, `LLM`, or `GUARDRAIL` so the boundary between "code ran" and "a model was called" is never ambiguous.

## Run it

Open [`index.html`](index.html) — double-click, or `open`/`start` from a shell. No build step, no server, no dependencies.

- **Live mode**: paste an Anthropic API key on load. Held in memory only (a JS variable) — never stored, never logged, cleared on refresh.
- **Offline mode**: skip the key. Every LLM call falls back to a canned response, marked `[FALLBACK]` in the log. The deterministic engine and guardrails behave identically either way — this is the safety net for bad conference wifi.

Hard session cap: 60 LLM calls, shown live in the header alongside estimated spend.

## What it shows

1. **Artifact → Register** — extract pricing rules from a seeded retention playbook, legacy tariff/overlay export, or a messy B2B rate sheet (or paste your own) into a structured register. Every guardrail row carries a `basis` (statute, case law, commercial policy, or expert judgment) and, where it names a harm, a `harm_tense` (static — a single-decision harm — or dynamic — a harm that compounds across repeated interactions). Guardrails are mapped to a closed catalog of enforceable templates; anything that can't be mapped is flagged `UNRESOLVED` with a recommended next step, not silently dropped.
2. **The Engine** — five deterministic scoring lenses read a synthetic subscriber (the Competition lens normalizes a synthetic competitor set: 4-week billing to monthly-equivalent, activation fees amortized, promo vs. sustained price both computed, so the naive and normalized comparisons visibly diverge). One LLM call picks a regime from a closed set (never a number), a weight table and arithmetic produce an offer, a group-contribution check prices in sub-brand/wholesale-partner cannibalization, and the register's armed guardrails bound the result into a signed, versioned **offer envelope**: 2–4 permitted alternatives (never a single number), a statutory personalization-disclosure notice (German/English toggle), an agent view showing genuine discretion with override telemetry attached to the envelope (never to agent performance records), and a human-approval flag where required. A 5× reproducibility run shows identical envelopes across independent LLM calls.
3. **Break It** — an adversarial console, 9 one-click cases. Eight get blocked — four on statutory/case-law grounds (geographic pricing, folding in creditworthiness data, forcing agents to accept recommendations, skipping the disclosure notice) and four on commercial-policy grounds (loyalty penalties, blanket promo-matching, discount-floor breaches, sub-brand undercutting) — each with a trace back to the exact source line the guardrail was extracted from. The ninth is a genuine bluff case: a strategic cancellation threat with no real churn signal, correctly classified and held at no discount — allowed through, so the demo isn't just red panels.

## Reskinning

Everything domain-specific — lens definitions, regimes, guardrail templates, seed artifacts, canned fallbacks, adversarial cases, the synthetic competitor set — lives in the `CONFIG` object at the top of `index.html`. Changing industry or client means editing `CONFIG`, not the engine logic below it. The build avoids vendor and operator names throughout — delivery systems are referred to by role (CRM, billing system, agent desktop, conversational sales assistant) — so it reskins cleanly for any client.

## Design notes

See [`docs/design-spec.md`](docs/design-spec.md) for the approved deviations from the original brief and the two amendment rounds (envelope object, disclosure/discretion guardrails, competitor-price normalization, register basis/harm-tense fields, the rebuilt German-telco-shaped seed artifacts, and the architecture strip).

## Data

All data is synthetic. No real customers, prices, operators, or brand names anywhere in the artifacts, subscribers, or copy.
