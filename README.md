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

1. **Artifact → Register** — extract pricing rules from a seeded playbook, legacy pseudo-code, or an email thread (or paste your own) into a structured register. Guardrails are mapped to a closed catalog of enforceable templates; anything that can't be mapped is flagged `UNRESOLVED` with a recommended next step, not silently dropped.
2. **The Engine** — five deterministic scoring lenses read a synthetic subscriber, one LLM call picks a regime from a closed set (never a number), a weight table and arithmetic produce an offer, and the register's armed guardrails bound it. A 5× reproducibility run shows identical offers across independent LLM calls.
3. **Break It** — an adversarial console. Manipulated requests (geo-pricing, loyalty penalties, discount-floor breaches, channel splits, etc.) get blocked with a trace back to the exact source line the guardrail was extracted from. One case is deliberately allowed through, so the demo isn't just red panels.

## Reskinning

Everything domain-specific — lens definitions, regimes, guardrail templates, seed artifacts, canned fallbacks, adversarial cases — lives in the `CONFIG` object at the top of `index.html`. Changing industry or client means editing `CONFIG`, not the engine logic below it.

## Design notes

See [`docs/design-spec.md`](docs/design-spec.md) for the approved deviations from the original brief (model choice, guardrail template catalog, token limits, the schema-violation simulator) and the architecture summary.

## Data

All data is synthetic. No real customers, prices, operators, or brand names anywhere in the artifacts, subscribers, or copy.
