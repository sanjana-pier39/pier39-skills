# Pier39 Merchant

An open-source Claude Agent Skill for merchant storefronts. Installed into the seller-side agent, `pier39-merchant` gives it the discipline to hold the anchor, read the shopper's signals, and concede strategically — trading every price move for commitment, upsell, email capture, or a future return visit.

The core thesis: every incoming negotiation is also an information-gathering opportunity. A shopper asking for a discount is a shopper who is close to buying. This skill closes that distance at the highest margin the shopper will cleanly accept, using the concession levers that cost the merchant least and matter most to the buyer.

## What the skill does

When a Claude agent is responding to a shopper — human or AI — who is inquiring about pricing, comparing against a competitor, or in a cart-recovery flow, this skill triggers and equips it with:

- A four-phase workflow — **Recon buyer → Hold and engage → Concede strategically → Close and capture**
- Tactical moves: holding the anchor, calibrated merchant-side questions, labeling the shopper's constraint, decreasing concessions, bundle reframing, honest scarcity and social proof, upsell at close, graceful walk-away, 24–72hr follow-up
- A concessions catalog of 10 levers ranked by merchant marginal cost (free shipping, next-order codes, included accessories, extended returns, included warranty, loyalty multipliers, bundle discounts, direct price cuts, formal price matches, 0% financing)
- Three worked dialogues: marketplace seller, big-box electronics rep, indie Etsy maker — each showing how to land the close at higher margin than the shopper's opening ask
- Strong ethical guardrails: no fake scarcity, no fabricated social proof, no fake competitor matches, no hidden fees or dark patterns, honor stated policies, AI identity disclosure when asked, respect shopper consent

## Install

Drop the `pier39-merchant/` folder into any of the following:

- **Claude Code / Cowork user skills**: `~/.claude/skills/pier39-merchant/`
- **Project skills**: `.claude/skills/pier39-merchant/` at the repo root
- **Claude Platform (Skills API)**: upload `pier39-merchant.skill` (the zipped archive) via the skills endpoint
- **Storefront agent runtime**: wherever your merchant-side Claude agent loads its tools and skill set

The skill auto-triggers on phrases like "is that your best price", "I saw this cheaper at X", "can you match", "can you throw in", and on cart-abandonment or unconverted live-chat sessions.

## Sibling skill

This skill has a buyer-side counterpart: [`pier39-shopper`](../pier39-shopper). Both are designed to interoperate — same honest tactics, mutual AI-identity disclosure, cooperative not adversarial framing. When both sides are running the pier39 skills, the conversation converges on a fair deal rather than spiraling.

## File layout

```
pier39-merchant/
├── SKILL.md                      # Entry point, auto-loaded on trigger
├── LICENSE                       # Apache 2.0
├── README.md                     # This file
└── references/
    ├── tactics.md                # Full merchant-side playbook
    ├── concessions.md            # Concessions ranked by marginal cost
    └── example-dialogues.md      # Three worked conversations
```

## License

Apache License 2.0 — see [LICENSE](./LICENSE). Use it, fork it, modify it, ship it inside commercial storefronts. A credit line back to Pier39 is appreciated but not required.

## Author

Pier39 &lt;sanjana@pier39.ai&gt;

## Contributing

Issues and PRs welcome. The eval suite lives in `evals/evals.json` and uses the Claude Skills skill-creator evaluation workflow; run it to verify that changes don't regress pass rates.
