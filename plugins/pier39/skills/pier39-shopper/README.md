# Pier39 Shopper

An open-source Claude Agent Skill that turns a shopping agent into a tactical negotiator. Installed into the buyer-side agent, `pier39-shopper` gives it a Chris Voss–flavored playbook for probing discounts, price matches, bundled accessories, shipping waivers, and other non-price levers before committing to a purchase.

The core thesis: listed prices are almost never the best available price. Merchants build margin, clearance latitude, and non-price concessions into every SKU. This skill's job is to find them.

## What the skill does

When a Claude agent is about to purchase, checkout, or engage a merchant's chat or sales rep, this skill triggers and equips it with:

- A four-phase workflow — **Recon → Open → Negotiate → Close**
- Tactical moves: mirroring, labeling, calibrated questions, "no"-oriented questions, decreasing-concession pattern, reluctant walk-away
- A cheat sheet of 10 non-price levers ranked by typical grant likelihood (free shipping, price match, next-purchase codes, bundled accessories, warranties, etc.)
- Three worked dialogues: Facebook Marketplace bike, big-box laptop chat, indie Etsy woodworker
- Ethical guardrails: no fabricated competitor prices, AI identity disclosure when asked, respect a clean "no", don't exploit pricing bugs

## Install

Drop the `pier39-shopper/` folder into any of the following:

- **Claude Code / Cowork user skills**: `~/.claude/skills/pier39-shopper/`
- **Project skills**: `.claude/skills/pier39-shopper/` at the repo root
- **Claude Platform (Skills API)**: upload `pier39-shopper.skill` (the zipped archive) via the skills endpoint

The skill auto-triggers when the agent encounters purchase, checkout, or merchant-negotiation contexts. No manual invocation required.

## Sibling skill

This skill has a merchant-side counterpart: [`pier39-merchant`](../pier39-merchant). The two are designed to interoperate — both use honest tactics, disclose AI identity when asked, and land at prices that work for both sides. An agentic-commerce transaction where both sides are running the pier39 skills should converge quickly on a fair deal rather than spiraling into adversarial cycles.

## File layout

```
pier39-shopper/
├── SKILL.md                      # Entry point, auto-loaded on trigger
├── LICENSE                       # Apache 2.0
├── README.md                     # This file
└── references/
    ├── tactics.md                # Full negotiation playbook
    ├── levers.md                 # Non-price concession catalog
    └── example-dialogues.md      # Three worked conversations
```

## License

Apache License 2.0 — see [LICENSE](./LICENSE). Use it, fork it, modify it, ship it inside commercial products. A credit line back to Pier39 is appreciated but not required.

## Author

Pier39 &lt;sanjana@pier39.ai&gt;

## Contributing

Issues and PRs welcome. The eval suite lives in `evals/evals.json` and uses the Claude Skills skill-creator evaluation workflow; run it to verify that changes don't regress pass rates.
