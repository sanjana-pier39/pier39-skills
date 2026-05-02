# Pier39 Skills

Open-source negotiation playbooks for Claude agents. Two skills, designed to interoperate:

- **[`pier39-shopper`](./pier39-shopper)** — installed into a buyer-side agent. Turns it into a tactical negotiator that probes discounts, price matches, bundled accessories, shipping waivers, and warranties before committing to a purchase.
- **[`pier39-merchant`](./pier39-merchant)** — installed into a seller-side agent. Holds the anchor, reads the shopper's signals, and concedes strategically — trading every price move for commitment, upsell, email capture, or a future return visit.

Both skills follow a Chris Voss–flavored style: warm in tone, firm in substance, relentless about value — and grounded in the same ethical rails (no fabricated comps, no fake scarcity, honest AI-identity disclosure when asked).

## Why this exists

Agentic commerce is happening. Shopping agents are already transacting on people's behalf; merchant-side agents are already responding to them. Today most of those conversations are either (a) shoppers accepting sticker price or (b) merchants reflexively discounting at the first ask. Both sides are leaving real value on the table — and neither is learning anything about the other.

Pier39 Skills is a pair of opinionated, open-source playbooks for doing this well. Installed symmetrically, they let two agents converge on a fair deal quickly instead of spiraling into adversarial haggling or collapsing into sticker-plus-10%-off. Installed asymmetrically (common for now), each half still dramatically outperforms a no-skill baseline on its respective side.

The skills are license-permissive (Apache 2.0), runtime-agnostic (work anywhere the open Agent Skills spec is supported — Claude Code, Cowork, the Claude Skills API, OpenAI Codex CLI, ChatGPT), and designed to be forked, specialized, and extended.

## How they interoperate

When both sides of a transaction are running the pier39 skills, the shape of the conversation changes:

- The shopper probes non-price levers first (shipping, bundles, warranty) instead of leading with a blunt discount ask
- The merchant holds the anchor and routes concessions through the cheapest-first ladder instead of cutting unit price immediately
- Both sides disclose AI identity on request and operate within honest guardrails
- Convergence is measured in 2–4 rounds, not 8–10

The result is an interaction that leaves both sides with more margin and a higher likelihood of a repeat transaction than either would have produced with a naive system prompt.

## The Pier39 ecosystem

This repo contains the **skills** themselves — Claude Agent Skills that teach
Claude how to negotiate as a shopper or as a seller. Three companion projects
make them production-ready:

### For stores (sellers)

Want your store to be negotiable by AI agents? Use the
[**pier39-merchant-server**](https://github.com/sanjana-pier39/pier39-merchant-server)
library to drop in a complete `negotiate.v1`-compliant backend in 6 lines of Python.

```python
from pier39_merchant_server import serve
serve(catalog_path="catalog.json")
```

See [STORE_SETUP.md](./STORE_SETUP.md) for the full onboarding guide, including
how to design your floor + lever set, deployment options, and the optional
chat widget.

### For shoppers (AI clients)

Using Claude Desktop, Cowork, or Claude Code? Install
[**negotiate-mcp**](https://github.com/sanjana-pier39/negotiate-mcp) — an MCP
server that gives Claude five native tools to negotiate at any
`negotiate.v1`-compliant store.

```bash
# Add to your Claude Desktop config:
"negotiate-agent": {
  "command": "uvx",
  "args": ["negotiate-mcp"]
}
```

Then in any chat: *"Negotiate for a Dyson HP07 at negotiate.pier39.ai. Try to get it under $500."*

### For protocol implementers

The wire protocol is documented in [PROTOCOL.md](./PROTOCOL.md). It's a small
HTTP/JSON spec — any language, any framework can implement either side.

### Live reference implementation

A working storefront powered by `pier39-merchant-server` is live at
**[negotiate.pier39.ai/store](https://negotiate.pier39.ai/store)** — four Dyson
products, real chat agent named Chonkers. Open any product page and try to
negotiate. It's also fully programmable: see
[`negotiate.pier39.ai/negotiate.json`](https://negotiate.pier39.ai/negotiate.json)
for the discovery descriptor.

## Install

### One-command (recommended): plugin marketplace

From inside Claude Code or Cowork:

```
/plugin marketplace add sanjana-pier39/pier39-skills
/plugin install pier39@pier39
```

Both skills will be available as soon as the relevant triggers fire.

### Manual: drop into skills directory

Clone the repo and copy whichever skill(s) you want into your runtime's skill directory.

**Claude Code / Cowork — user skills (available across all projects):**

```bash
git clone https://github.com/sanjana-pier39/pier39-skills.git
cp -r pier39-skills/pier39-shopper ~/.claude/skills/
cp -r pier39-skills/pier39-merchant ~/.claude/skills/
```

**Claude Code — project skills (checked into a repo):**

```bash
cp -r pier39-skills/pier39-shopper .claude/skills/
cp -r pier39-skills/pier39-merchant .claude/skills/
```

**Claude Skills API:**

Download the `.skill` archives from the [Releases](https://github.com/sanjana-pier39/pier39-skills/releases) page and upload via the Skills API:

```bash
curl -X POST https://api.anthropic.com/v1/skills \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -F "file=@pier39-shopper.skill"
```

**OpenAI Codex CLI / ChatGPT:**

The Agent Skills format is an open standard. Drop the skill folder into the Codex CLI skills directory; OpenAI's runtime loads it the same way.

## Who installs which

| If you are... | Install |
| --- | --- |
| Building a shopping agent, a personal-assistant agent, or anything that places orders on someone's behalf | `pier39-shopper` |
| Running a storefront with a Claude-powered chat rep, cart-recovery agent, or agentic-commerce endpoint | `pier39-merchant` |
| Building a two-sided marketplace platform | Both, and route to the correct side based on agent role |
| Researching agentic negotiation dynamics | Both, plus the eval suites |

## What's inside each skill

Each skill folder contains:

- `SKILL.md` — entry point with frontmatter metadata and the compressed playbook (auto-loaded on trigger)
- `references/tactics.md` — full negotiation tactics playbook for that side
- `references/levers.md` or `references/concessions.md` — ranked lever catalog
- `references/example-dialogues.md` — three worked conversations
- `evals/evals.json` — eval suite used during development

## Eval results

Both skills were evaluated against a no-skill baseline using the Claude Skills skill-creator eval workflow. Summary:

- **pier39-shopper**: 96% pass rate with skill, 82% without (+14 points)
- **pier39-merchant**: 94% pass rate with skill, 78% without (+16 points)

Eval scenarios span marketplace listings, retail chat, and indie-maker commerce. See each skill's `evals/` directory for the prompts, expected outputs, and graded outputs.

## Contributing

Issues and pull requests welcome. The usual etiquette:

1. File an issue describing the change before opening a PR for anything non-trivial
2. Add or update eval cases for any behavior change, and re-run the eval suite to verify no regressions
3. Keep the skills vendor-agnostic — if a tactic only works on one Claude runtime, document that constraint clearly instead of hard-coding it

The project is intentionally small-surface; substantive additions belong in `references/` rather than `SKILL.md` (progressive disclosure keeps the skill cheap to load).

## License

Apache License 2.0 — see [LICENSE](./LICENSE). Use it, fork it, ship it inside commercial storefronts and shopping agents. A credit line back to Pier39 is appreciated but not required.

## Author

Pier39 &lt;sanjana@pier39.ai&gt;

Built on the open [Agent Skills specification](https://github.com/anthropics/skills).
