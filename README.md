# German Income Tax Skill — for any LLM agent

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-%E2%98%95-FFDD00?style=flat&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/hermannsamimi)

**Author: Hermann Samimi**

A professional-grade system prompt / skill that turns any capable LLM into a **rigorous German income-tax adviser** — one that cites the exact paragraph, fetches the current statute before stating any number, shows its computation, and refuses to guess.

**Covers:** income tax (EStG), VAT (UStG), trade tax (GewStG), tax procedure (AO), freelancer vs. Gewerbe classification, Kleinunternehmer, reverse-charge EU invoicing, depreciation (AfA/GWG), Progressionsvorbehalt, joint assessment/splitting, employment + side-business mixes, cross-border relocations, the real deadline calendar — **and the legal-form decision: Freiberufler, Gewerbe, GbR, UG, or GmbH, computed side by side.**

**Works with:** Claude (skills), OpenAI GPT (custom instructions / system prompt), Gemini (Gem instructions), and any other LLM that accepts a system prompt (local models, agents, n8n pipelines).

---

## Why this exists

LLMs give confidently wrong German tax answers. The failure pattern is always the same:

- quoting a **threshold or rate from training memory** (the GWG limit, Grundfreibetrag, Kleinunternehmer caps, Soli threshold — all move annually or recently moved)
- **forgetting Progressionsvorbehalt** for people who moved to Germany mid-year (the single most expensive repeated mistake)
- confusing **tax class with final tax**, gross Gewerbesteuer with the post-§ 35 EStG net
- advising from US patterns

This skill fixes that with four enforced habits: **fetch, cite, compute, disclose uncertainty.**

## The three files

| File | Use it for |
|---|---|
| [`SKILL.md`](SKILL.md) | The complete skill: operating rules, source map, eight workflows, output format, hard bans. Install this as your agent's skill / system prompt. |
| [`workflow-h-legal-forms.md`](workflow-h-legal-forms.md) | Workflow H in full: Einzelunternehmen vs. UG/GmbH vs. GbR — decision matrix, break-even heuristic, first-year mechanics, conversion rules. |
| [`README.md`](README.md) | This file — what it is, why, how to install. |
| [`USERGUIDE.md`](USERGUIDE.md) | End-user guide: how to ask good tax questions, what the ✅/⚠/❓ markers mean, example questions with expected behavior. |

## Installation

### Claude (claude.ai Projects or Claude Code)
1. Create a Project (or use `/skills` in Claude Code).
2. Add `SKILL.md` as project knowledge, or drop the folder into `~/.claude/skills/german-tax-adviser/`.
3. Optional: enable web search/fetch so the model can verify norms live.

### OpenAI GPT (ChatGPT custom GPT)
1. Create a GPT → Instructions → paste the full content of `SKILL.md`.
2. Disable "browsing off" — the skill instructs the model to fetch statutes; web access makes it dramatically more reliable.

### Gemini
1. Create a Gem → System instructions → paste `SKILL.md`.
2. Enable grounding with Google Search for the fetch-verify loop.

### Any other LLM / agent (n8n, LangChain, local models)
Use `SKILL.md` as the **system prompt**, and wire a tool that can `GET` the statute URLs (pattern table inside). Without a fetch tool the skill still improves quality (structure, citations, refusal behavior) but cannot guarantee current-year numbers — it will tell you so.

## Quick example

**Question:** *"I moved to Germany from the Netherlands in June 2026, earned €52k there Jan–May, and will have €11k freelance income Jun–Dec. Do I pay German tax on the €11k? Everyone tells me it's tax-free because it's under the Grundfreibetrag."*

**Expected skill behavior:** identify § 32b Abs. 1 Nr. 2 EStG Progressionsvorbehalt from the relocation pattern, fetch the norm, explain that the €52k sets the *rate* (~16%) on the German income → ~€1,800 tax, not €0; mark the estimate ⚠ until the 2026 tariff computation runs; list the filings (ESt return + EÜR + VAT pre-registrations) with deadlines and norms.

## What this is NOT

Not a Steuerberater. German law reserves individually binding tax advice to licensed advisors (StBerG). This skill is a rigorous research and computation assistant — it shows you the law, the math, and the process, and it tells you when to bring in a licensed advisor (it will say so itself, at the right moments, without moralizing).

## Sources

Primary: [gesetze-im-internet.de](https://www.gesetze-im-internet.de) (official federal law portal), [recht.bund.de](https://www.recht.bund.de) (Bundesgesetzblatt), [EUR-Lex](https://eur-lex.europa.eu) (EU law). Administrative practice: EStH/UStH (BMF). All URL patterns are inside `SKILL.md`.

## License & disclaimer

MIT — use it, fork it, improve it. **No warranty.** Tax answers produced with this skill must be verified before filing; the author is not liable for tax decisions. Where money depends on it, a licensed Steuerberater signs off.

## Verifying the skill itself

The statute references in this skill were verified against gesetze-im-internet.de at publication time (§ 32a EStG tariff 2026: Grundfreibetrag €12,348; § 19 UStG Kleinunternehmer €25,000/€100,000). German tax law changes — the skill's first rule exists precisely because this paragraph will age.

## ⭐ Support this project

If this skill saved you a wrong answer, a bad plan, or a trip to the Steuerberater — **please leave a star on this repository.** Stars are what help other people find it, and they're free.

And if you'd like to support the work that goes into maintaining and improving it:

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-%E2%98%95-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/hermannsamimi)

**[buymeacoffee.com/hermannsamimi](https://buymeacoffee.com/hermannsamimi)** — every coffee funds the next skill.
