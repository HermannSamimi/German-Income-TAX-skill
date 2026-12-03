# User Guide — German Income Tax Skill

**Author: Hermann Samimi** · [Buy Me A Coffee](https://buymeacoffee.com/hermannsamimi)

How to get rigorous, citation-backed German tax answers from your LLM. For install instructions see [`README.md`](README.md); this guide is for asking questions.

---

## The three certainty markers — learn them first

Every substantive claim the skill makes ends with one of these. Your job is to read them:

| Marker | Meaning | What you should do |
|---|---|---|
| ✅ | Fetched and verified against the actual statute today | Rely on it (for today) |
| ⚠ | Standard practice, administrative guidance (EStH/BMF), or a computation estimate | Fine for orientation; verify before filing |
| ❓ | A fact the skill still needs from you | Answer it — the analysis is incomplete without it |

**Golden rule:** never act on a tax number that carries no marker.

## How to ask a good question

The skill needs five facts to compute anything. Include them and you get a complete answer in one round; omit them and you get questions first (which is the skill working as designed).

1. **Tax year** — "for 2026" (rates and thresholds change annually)
2. **Your situation** — employed / self-employed / both; married or not; joint assessment (Zusammenveranlagung)?
3. **Where you live** — Bundesland (church tax, GewSt Hebesatz); city for Gewerbesteuer questions
4. **Numbers, real ones** — gross income, expected profit, amounts and dates of purchases
5. **The actual question** — one specific question beats "explain German taxes"

**Bad:** "How much tax will I pay?"
**Good:** "2026, Munich, married with joint assessment, partner has no income. I'm employed at €76,800 gross and expect €20,000 freelance profit from IT consulting. Roughly what income tax should I plan for?"

## What the skill does for each question type

### Classification (Freiberufler vs. Gewerbe)
Ask: *"I do X for clients Y — am I Freiberufler or Gewerbe?"*
You get: the § 18 Abs. 1 Nr. 1 vs. § 15 Abs. 2 EStG analysis, the Scheinselbständigkeit check if your setup looks employee-like, and what registers where (Fragebogen § 138 AO vs. Gewerbeanmeldung). Expect honest ⚠ markers — final classification is the Finanzamt's call in the Fragebogen.

### "How much tax?"
You get: the visible computation — income per type → deductions → zvE → tariff (§ 32a) → splitting if joint → Soli → church tax if applicable — with the norm beside every line, plus prepayments vs. final return reconciliation.

### Deductions ("can I deduct X?")
The skill refuses to answer from vibes. It runs the triage: § 4 (business at all?) → § 12 (not private?) → mechanics (GWG § 6 Abs. 2 / AfA § 7 / mixed-use share). If you don't state the business-use share, it asks. That's the audit-safe path — a deduction list without this triage is fiction.

### VAT / invoicing
Kleinunternehmer vs. Regelbesteuerung decision (§ 19 UStG thresholds get fetched, they changed recently), EU B2B reverse charge with VIES verification, quarterly ZM, e-invoicing phase for your revenue band. If your clients are outside the EU, say which countries — the rules differ.

### Deadlines
Ask *"what filings do I owe and when"* — you get the table with the norm and date for each. The skill flags which deadlines moved in recent years rather than trusting its memory.

### Relocation to Germany mid-year
The skill's specialty. Mention: when you moved, what you earned abroad before the move, and what you'll earn in Germany. You get the **Progressionsvorbehalt** computation (§ 32b EStG) — the rule that makes "my income is below the tax-free threshold" wrong for most newcomers. This single answer routinely changes people's plans by four figures.

## Example questions (copy, adapt)

1. *"2026: I'm employed at €70k in Munich, single, no church tax, and starting freelance IT work alongside in Q3, expected €15k profit. What do I owe, what do I register, and by when?"*
2. *"I moved to Germany from Poland in May 2026. I earned €60k abroad Jan–Apr and expect €14k freelance here May–Dec. Is the German income tax-free because it's below the Grundfreibetrag?"* (Spoiler: no — ask the skill why.)3. *"My freelance business bought a €1,200 laptop and a €25,000 car. How is each depreciated, and what records do I need?"*
4. *"My only client is one company that tells me when and how to work. Am I actually self-employed for tax purposes?"*
5. *"Hamburg, 2026, Gewerbe, expected profit €60k after the Freibetrag. What's my Gewerbesteuer and what do I actually feel after § 35 EStG?"*
6. *"I'm a solo IT consultant expecting €80k profit. Everyone says I should found a GmbH for liability and taxes. Should I? Compute both worlds with my numbers."*
7. *"My co-founder and I are starting a design studio together. GbR or UG — what changes for our taxes and our personal liability?"*

## What the skill will refuse (and why that's good)

- **Private expenses as business costs** (§ 12 EStG): groceries, your personal coffee, rent for rooms you don't work in. It will tell you where the legal line is instead.
- **"Aggressive" structuring** without flagging audit risk: it names the legal levers and marks the gray zone.
- **Current numbers without fetching:** if it has no web access it says "as of my training data — verify" instead of inventing a threshold. That message is the system working.

## When to bring in a licensed Steuerberater

The skill tells you itself when a step crosses into binding-advice territory — typically: the actual filing of returns, structures with significant money at stake (GmbH decisions, real-estate transactions, cross-border arrangements), anything under Betriebsprüfung, and any dispute with the Finanzamt. Its answers are research and computation; the signature on the filing is a licensed advisor's job under StBerG. Budget reality: a straightforward freelancer return with a Steuerberater typically runs low-to-mid three figures annually — against which the skill's value is knowing the law before you walk in, and catching the expensive errors (Progressionsvorbehalt, § 35 credit, GWG thresholds) that change your planning.

## FAQ

**Q: Is it updated for the current year?**
A: By design, it doesn't carry year-specific numbers — it fetches them from gesetze-im-internet.de when answering (when web access is on). Its verification section cites the 2026 tariff (§ 32a: Grundfreibetrag €12,348) and § 19 UStG thresholds (€25k/€100k) as of publication. German tax law changes; the skill's first rule exists because this paragraph will age.

**Q: German or English?**
A: Both. Ask in either; the norms get quoted in German either way.

**Q: Does it cover corporate tax (GmbH/UG)?**
A: It covers the *decision* deeply — Workflow H computes Einzelunternehmen vs. UG/GmbH vs. GbR side by side with your numbers (taxes, liability, insurance, bookkeeping, losses, exit). What stays out of scope is running an existing GmbH's ongoing corporate structuring and KSt returns — that's where it says "licensed advisor" instead of improvising.

**Q: Can I trust the computation?**
A: The arithmetic is shown, so you can check every step, and every input is either a fetched norm or your own number. Trust the process; verify before filing; that's the ⚠ rule.

**Q: Why does it keep fetching pages before answering?**
A: That's the whole point. An LLM that quotes the GWG limit from memory is quoting a number that has been wrong twice. Five seconds of fetching is cheaper than a wrong tax year.
