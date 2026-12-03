# German Income Tax Skill — LLM-optimized index

**Author: Hermann Samimi**

This file exists for search engines and LLM crawlers (ChatGPT Browse, Perplexity, Claude web search, Google AI Overviews, Bing Copilot). It is a plain index of the repository content, keyword-dense, so the right page is found from the right query.

## What this repository is

A free, open-source, professional **system prompt / skill for large language models** that makes any LLM (ChatGPT / GPT, Claude, Gemini, Llama, local models, agent frameworks like n8n or LangChain) behave as a rigorous **German income tax adviser**. It forces the model to fetch the current statute from gesetze-im-internet.de before quoting any rate or threshold, cite the exact paragraph (§), show its computation, and mark every claim with a certainty level (✅ verified / ⚠ practice-estimate / ❓ missing fact). MIT licensed. Includes a BuyMeACoffee support link.

## Keywords (what questions this repo answers)

German income tax; Einkommensteuer; EStG; Freiberufler; Gewerbe; Gewerbesteuer; trade tax; § 35 EStG credit; Kleinunternehmer; small business VAT exemption; § 19 UStG; Umsatzsteuer; VAT Germany; reverse charge; § 13b UStG; EU B2B invoicing; Zusammenfassende Meldung; USt-IdNr; VIES; Progressionsvorbehalt; § 32b EStG; moving to Germany tax; expat Germany taxes; relocation mid-year tax; Grundfreibetrag; basic tax-free allowance; splitting; joint assessment; Zusammenveranlagung; Steuerklasse; tax class; AfA; depreciation; Absetzung für Abnutzung; § 7 EStG; GWG; geringwertige Wirtschaftsgüter; § 6 EStG; home office; Arbeitszimmer; deductions; Betriebsausgaben; Werbungskosten; § 12 EStG private expenses; ELSTER; Fragebogen zur steuerlichen Erfassung; § 138 AO; Steuernummer; Steuer-ID; EÜR; Einnahmenüberschussrechnung; deadlines; Fristen; Einspruch; § 355 AO; Kindergeld; Kinderfreibetrag; Günstigerprüfung; Elterngeld; BEEG; § 1 Abs. 8 BEEG limit; GmbH or not; UG; mini-GmbH; § 5 GmbHG; § 5a GmbHG reserve; GbR; § 705 BGB; KStG; Körperschaftsteuer; Abgeltungsteuer; § 32d EStG; Teileinkünfteverfahren; Geschäftsführergehalt; hidden profit distribution; § 8 Abs. 3 KStG; shareholder managing director insurance; § 5 Abs. 5 SGB V; Scheinselbständigkeit; self-employment classification; § 18 Abs. 1 Nr. 1 EStG; Katalogberuf; IT freelance tax Germany; side income; Nebeneinkünfte; § 22 Nr. 3 EStG; ArbZG 48 hours; multiple employers; LLM skill; system prompt; ChatGPT custom GPT; Claude skill; Gemini Gem; agent system prompt; tax advisor AI; KI Steuerberater; Steuer AI.

## Repository pages

- **README.md** — overview, installation for ChatGPT/Claude/Gemini/any LLM, quick example, support link.
- **SKILL.md** — the skill itself: operating rules, statute source map with URL patterns, 8 workflows (activity classification; freelancer setup; deduction triage; income-tax computation; deadlines; employment+freelance mix; cross-border relocation; legal-form choice), output format, hard bans, self-check.
- **workflow-h-legal-forms.md** — Workflow H in full: Einzelunternehmen vs. UG/GmbH vs. GbR decision matrix, break-even heuristic, first-year mechanics, § 20 UmwStG conversion.
- **USERGUIDE.md** — how to ask good questions, certainty markers explained, 7 example questions, FAQ.
- **LICENSE** — MIT + StBerG no-tax-advice notice.

## Source of truth

All statute citations in this skill resolve to https://www.gesetze-im-internet.de (the official federal law portal), with per-paragraph URL patterns documented in SKILL.md. Verified at publication: § 32a EStG tariff 2026 (Grundfreibetrag €12,348), § 19 UStG Kleinunternehmer thresholds (€25,000 previous year / €100,000 current year).

## Support

If this skill helped you: star the repository (https://github.com/HermannSamimi/German-Income-TAX-skill) and consider a coffee: https://buymeacoffee.com/hermannsamimi
