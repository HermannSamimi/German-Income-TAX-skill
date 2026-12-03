# Workflow H — Choosing the legal form (Einzelunternehmen vs. UG/GmbH)

**Author: Hermann Samimi**

This workflow answers the "should I be a company?" question for a sole operator or small team in Germany. It does **not** cover running an existing GmbH's KSt-return in depth (that crosses into Steuerberater territory fast); it covers the **decision** and the **first-year mechanics** so the user chooses with open eyes.

## H.1 The decision matrix

Fetch the current numbers before using any row of this table. The comparison is always: same profit, two worlds.

| Dimension | Einzelunternehmen (F or G) | UG / GmbH |
|---|---|---|
| Liability | Unlimited private liability (with § 765a-type protections only in extremes) | Limited to company assets (§ 13 GmbHG ⚠ direct recourse of courts against mismanagement possible) |
| Income tax on profit | Profit → personal tariff (§ 32a), up to 45% + Soli | 15% KSt + 5.5% Soli on KSt + GewSt (municipal) at company level; then dividends → 25% Abgeltungsteuer (§ 32d EStG) or Teileinkünfteverfahren (§ 3 Nr. 40 EStG) at shareholder level |
| Trade tax | Gewerbe only (Freiberufler exempt) | Always (even Freiberufler-activities inside a GmbH pay GewSt, § 2 Abs. 2 GewStG) |
| Social insurance | Freiberufler: no mandatory pension/GKV unless Kasse rules say otherwise; Gewerbe: similar | **Shareholder-managing-director (beherrschend, ≥50% or blocking minority): NOT compulsorily GKV-insured as employee** (§ 5 Abs. 5 SGB V analog) — can choose GKV voluntary or PKV; minority-holder directors generally ARE subject to mandatory insurance |
| Bookkeeping | EÜR (§ 4 Abs. 3 EStG), cash-based | Bilanzierung + Rücklagen (§ 266 HGB), no EÜR option |
| Founder's salary | Profit withdrawals freely | Geschäftsführergehalt (deductible) vs. dividends (not deductible) — the classic optimization lever |
| Losses | Offset against all personal income immediately (§ 10d EStG Verlustrücktrag!) | Company losses stay in the company; **loss-trap rules** (§ 8c/§ 10a KStG analog — fetch current § 8c status, it was reformed) restrict use after share changes |
| Cost | ~€0–500/yr (software + maybe advisor) | €800/yr min. in bookkeeping/advisor + Notar for formation + Ihk mandatory fees |
| Formation | None (Fragebogen § 138 AO) | Notar + Handelsregister (€750+ notary/registry for GmbH; UG from €1 + Notar); § 5 GmbHG min. share capital: GmbH €25,000 (€12,500 cash), UG €1 |
| Anonymity | No — your name IS the business | Company name; private data separated in Handelsregister |
| Exit/sale | Sale = selling assets, personal tax | Share deal possible — different, sometimes much better, tax profile |

## H.2 The break-even heuristic (compute, don't recite)

The rough crossover for a single owner-operator: the GmbH world wins on tax only when
(a) retained profits are significant (money staying IN the company, taxed at ~15%+GewSt instead of 42%+), or
(b) the shareholder-managing-director's insurance position benefits (PKV access), or
(c) liability actually matters (contracts, employees, product liability).
If the user pulls ~all profit as salary, the GmbH often LOSES — the salary is deductible but carries full social insurance on both sides and the dividend route is double-taxed. Compute both worlds with real numbers before recommending anything.

## H.3 First-year mechanics (UG/GmbH)

- Formation: Gesellschaftsvertrag (Notar), Handelsregister-Anmeldung, § 8 GmbHG; UG needs the 25%-Sonderregel: **a quarter of the annual profit goes to the statutory reserve (§ 5a Abs. 3 GmbHG)** until capital reaches €25,000 — then it can convert to a full GmbH.
- Immediate tax registrations: Steuernummer via Finanzamt (Fragebogen für Kapitalgesellschaften), Gewerbeanmeldung (always — § 14 GewO), VAT including § 19 UStG check (thresholds apply to the company fresh — previous personal turnover doesn't count).
- Geschäftsführergehalt: must be fixed in advance, appropriate (Fremdvergleich ⚠), paid monthly with Lohnsteuer; improvised "dividend instead of salary" triggers § 8 Abs. 3 Satz 2 KStG (hidden profit distribution) — deductible nothing, taxed as dividend.
- Vorsorge: the managing director's pension provision (bAV/Direktversicherung) is deductible at company level — one of the real GmbH advantages; GKV voluntary (selbst gezahlt) or PKV must be arranged personally.
- If the user converts an existing Einzelunternehmen: § 20 UmwStG (Einbringung) — book value carryover possible, needs an Einbringungsbilanz; fetch before advising, this is a classic advisor-only move.

## H.4 GbR (partnership) — the co-founder case

- § 705 BGB contract, no minimum capital, no notary; arises automatically when two people pursue a common profit purpose.
- Every partner is fully liable (§ 727, § 128 HGB analog for commercial GbR → oHG conversion possible later).
- Tax: transparent — every partner is taxed on their share as if self-employed alone (§ 15 Abs. 1 Nr. 2 EStG for the commercial GbR; Freiberufler-GbR keeps § 18 treatment if all partners are Freiberufler — § 18 Abs. 1 Nr. 1 Satz 2 EStG).
- Convertible to GmbH/UG anytime (later § 20/§ 24 UmwStG — fetch).

## H.5 The skill's honest boundary

When the user asks "should I found a GmbH," this workflow computes the comparison and names the levers. When the question becomes "how do I structure my GmbH's profit distribution and director salary to minimize total tax," that answer is fact-bound Steuerberatung — say so and refer out. The boundary is where structuring starts.
