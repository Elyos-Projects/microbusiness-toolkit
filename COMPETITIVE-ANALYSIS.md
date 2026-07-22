# Competitive & Improvement Analysis — microbusiness-toolkit

> Scope: open, plain-language toolkit (bookkeeping, pricing, registration/formalization basics)
> for informal and very small entrepreneurs, esp. low-income/informal-economy/developing contexts.
> Sources cited inline; web-researched 2026-06-29. Analyzes `PLAN.md` v0.1.0 + `TASKS.md`.

---

## 1. Correctness & completeness review of PLAN.md

The plan is unusually mature for a v0.1 draft. It already internalizes the hardest constraints of
this domain — the "not advice" boundary, jurisdiction variance, product-neutrality, synthetic-data
discipline, and an honest `verifiedNeed=false` posture until a partner lands. The findings below are
mostly refinements and a few genuine gaps, not structural failures.

**Strong / correct as written**
- **"Not advice" boundary is treated as enforced data, not styling** (D4: `notAdvice.required` +
  disclaimer block enforced by CI, with auto-escalation of `registration`/`formalization`/non-neutral
  jurisdiction to `medium`). This is the right architecture — it makes the highest-risk failure mode
  (individualized regulated advice) structurally hard, not merely discouraged. Correct and unusually
  rigorous.
- **Principles-core vs. jurisdiction-pack split (D3)** is the single most important correctness
  decision in the plan and it is right (see jurisdiction-variance below).
- **Product-neutrality as a hard gate (D5)** directly counters the dominant competitor failure mode
  (bank/vendor-funded "free" content that funnels to a product). Well-justified.
- **Synthetic-data-only + no PII/financial storage** is correct and de-risks the project to a near-zero
  privacy surface.

**Gaps / corrections — most important first**

1. **Jurisdiction variance is acknowledged but under-scoped operationally (highest-value finding).**
   The plan correctly states registration/tax/licensing "differ by country/state — can't be generic"
   and isolates them into expert-reviewed packs. But the medium/high *line itself* is deferred to
   Open Q7 and `mbt-policy-003`, and the plan currently treats jurisdiction as `country` | `subnational`
   via ISO-3166. Two real-world frictions are not yet addressed: (a) within federal systems (US states,
   Indian states, Nigerian states, EU members) the binding rules are frequently **subnational AND
   sectoral** (a food vendor vs. a tailor face different licensing in the same city) — ISO-3166 alone
   under-models this; (b) the plan should state explicitly that **even the "neutral principles core"
   must avoid implying a universal procedure** ("you must register if revenue exceeds a threshold" is
   itself a jurisdiction claim). Recommend the policy doc enumerate *which concepts are truly
   jurisdiction-neutral* (e.g. "what a tax-registration threshold is" — neutral; "the threshold is X" —
   pack-only). This is the correctness spine of the whole project.

2. **Informal-economy / unbanked realities are named in the audience but not yet reflected in the
   template design assumptions.** The plan targets users who are "unbanked, mobile-only or no internet"
   — and 1.4B adults are unbanked globally, with 165M unbanked adults receiving wages **in cash only**
   ([World Bank Global Findex 2021](https://www.worldbank.org/en/news/feature/2022/07/21/covid-19-boosted-the-adoption-of-digital-financial-services)).
   Yet the seed templates (invoice, receipt, "separating personal/business money," cash-flow forecast)
   implicitly assume bank accounts, formal invoicing, and literate record-keeping. The plan should add
   an explicit **"cash-first / unbanked-first" design rule**: every template must work with a cash box
   and a paper notebook before it assumes a bank account or a phone. "Separate your money" should be
   teachable as *two physical tins*, not *two accounts*. This is the difference between content that
   reaches the stated beneficiary and content that quietly excludes them.

3. **Realistic, non-get-rich-quick framing is implied but not an explicit gate.** Non-goals reject
   loan/grant matchmaking and product hype, and the brief flags "avoid get-rich-quick framing," but
   there is **no positive editorial rule** requiring honest framing of risk, failure rates, thin
   margins, and the reality that many microbusinesses are survival livelihoods, not growth ventures.
   Recommend adding to `mbt-guide-002` an explicit anti-hype clause (no income promises, no "passive
   income," no implied guaranteed outcomes) as a checklist item alongside product-neutrality.

4. **Accuracy / evidence base could be strengthened by adopting "rules of thumb" pedagogy.** The plan's
   plain-language bar (CEFR B1, worked examples) is good, but the strongest evidence in this field is
   that **simplified heuristic "rules-of-thumb" training outperforms standard accounting instruction,
   especially for low-skilled entrepreneurs**
   ([Drexler, Fischer & Schoar, "Keeping it Simple"](http://www.womensworldbanking.org/youthsavingsguidelinks-EN/KeepingItSimple_ADrexler_GFischer_ASchoar.pdf)).
   The plan should make rules-of-thumb an explicit content-design principle, not just "plain language."

5. **Accessibility is well-specified for *digital* (WCAG-AA, low-bandwidth, print/offline) but the
   numeracy/literacy floor is unresolved (Open Q8).** Given the audience, pictographic and audio
   variants are not a nice-to-have; they are arguably required for the lowest-literacy tier. The plan
   correctly flags links to `open-pictograms` / `read-aloud-audio` but leaves the floor undecided — this
   should be settled with the first partner, since it determines whether the corpus is usable at all by
   the poorest users.

6. **Scope is disciplined and the non-goals are excellent** (no app, no PII, no matchmaking, no evasion).
   One scope risk: "marketing" appears in the project brief's remit but is **absent from the topic
   enum** (bookkeeping/pricing/registration/formalization/record-keeping/glossary). Either add a
   `marketing` topic (low-risk, high-demand for traders) or explicitly de-scope it in the plan; right
   now it is silently dropped.

7. **Sustainability is genuinely strong** (static hosting ≈ $0, CC0/CC-BY/MIT forkability, re-review
   cadence for stale jurisdiction facts). The honest weak point — correctly flagged — is the **TBD
   maintainer/owner and TBD partner**: both are hard external dependencies and the Definition of
   Shipped's "≥1 partner adoption" clause cannot be met without them. The fallback "delivered =
   downloadable pack" definition is a sound de-risking move. Note the **domain-reviewer bus factor**:
   the entire medium-risk track depends on securing a jurisdiction-competent volunteer reviewer at
   ≥2 resources/week — this is the most fragile real-world bottleneck and deserves a named owner sooner.

---

## 2. Competitive landscape

| Player | What it is | Strengths | Weaknesses (vs. our wedge) |
| --- | --- | --- | --- |
| **ILO Start & Improve Your Business (SIYB)** | World's largest enterprise-training program: GYB/SYB/IYB/EYB packages | ~6M beneficiaries, 70+ countries, deep methodology, e-SIYB online tools ([ILO](https://www.ilo.org/start-and-improve-your-business-siyb)) | **Trainer materials are gated to certified trainers only**; delivery is trainer-mediated (not self-serve drop-in resources); pre-May-2023 materials are not openly licensed (see note) |
| **US SBA / SCORE / SBDC** | Federally funded mentoring + templates + ~950 service points | SCORE/SBDC serve ~650k US clients/yr; rich free templates; strong, authoritative ([SCORE](https://www.score.org/templates-resources), [SBA](https://www.sba.gov/local-assistance/resource-partners/small-business-development-centers-sbdc), [Congress.gov](https://www.congress.gov/crs-product/IF12402)) | **US-only jurisdiction**; SCORE templates are copyrighted (not openly remixable/translatable); assumes formal, banked, US-context businesses |
| **Kiva / Accion** | Microlending platforms | Global reach, trust, embedded in MFI networks; Kiva U toolkits for educators ([Kiva](https://www.kiva.org/), [Kiva U](https://www.kiva.org/kivau/toolkits)) | Education is **referred to partners**, not their own open, remixable curriculum; core product is *capital*, not *know-how*; some content is loan-funnel-adjacent |
| **Khan Academy (entrepreneurship/finance)** | Free nonprofit courseware ([Khan Academy](https://www.khanacademy.org/college-careers-more/career-content/career-profiles-start-a-business)) | Free, trusted, high production quality, video | US-centric, **CC BY-NC-SA (non-commercial, not CC0)** so limited remix/print/translation rights; not micro/informal-business focused; video assumes bandwidth + literacy |
| **Google "Grow"/AI cert, Meta Boost** | Big-tech free small-biz training ([Grow with Google](https://grow.google/)) | Polished, free, large reach | **Product-tethered** (funnels to Google AI/Workspace, Meta ad tools) — the exact pattern the plan refuses; not openly licensed; growth/marketing framing assumes already-online businesses |
| **Microfinance / financial-literacy orgs** (Women's World Banking, etc.) | Field curricula + research | Evidence-based; "rules of thumb" pedagogy proven effective for low-skilled ([Drexler et al.](http://www.womensworldbanking.org/youthsavingsguidelinks-EN/KeepingItSimple_ADrexler_GFischer_ASchoar.pdf)) | Curricula often institution-internal, not openly published as a remixable corpus; tied to a lender's clients |
| **Hesperian "Where There Is No Doctor"** (analog, not a competitor) | Open-copyright community health guides | THE proof of model: 100+ languages, 1M+ copies, low-literacy, offline, free-to-copy ([Hesperian](https://en.hesperian.org/hhg/New_Where_There_Is_No_Doctor), [Wikipedia](https://en.wikipedia.org/wiki/Where_There_Is_No_Doctor)) | Health domain, not business — but it is the **exact template** we should copy for micro-enterprise |

**Important licensing note (both threat and opportunity):** Since **3 May 2023, ILO publications are
licensed CC BY 4.0** ([ILO Rights & Permissions](https://www.ilo.org/rights-and-permissions)). This
means recent ILO SME/SIYB-adjacent *entrepreneur-level* material is now legally reusable/remixable —
which both (a) gives our project a high-quality, openly-licensed *source* to cite and adapt, and (b)
slightly narrows the "no one has openly licensed this" gap. Pre-2023 ILO material is **not**
automatically CC and must be checked per the plan's allow-list discipline. The plan's source-license
verification gate handles this correctly; this should be called out as a concrete sourcing opportunity.

---

## 3. Gaps we can fill

1. **No openly-licensed (CC0/CC-BY), remixable, *translatable* micro-business basics corpus exists.**
   SBA/SCORE = copyrighted + US-only; ILO trainer materials = gated; Khan = NC license; big-tech =
   product-tied. There is a genuine open-content hole. (Hesperian proves the model works in an adjacent
   domain.)
2. **Self-serve, trainer-optional content.** SIYB requires a certified trainer; SBDC requires a
   counselor. Nothing serves the entrepreneur (or the intermediary) directly as drop-in, fork-it,
   print-it resources.
3. **Cash-first / unbanked-first design.** Almost all existing templates assume bank accounts and
   formal invoicing; 1.4B adults are unbanked. A toolkit that works with a cash tin and a paper book
   is a real gap.
4. **A clean jurisdiction-neutral *principles* layer separated from country specifics.** Competitors
   are either fully US-bound or fully generic; the deliberate "principles core + expert-reviewed packs"
   split is rare and valuable.
5. **Honest, anti-hype, survival-livelihood framing.** Most "start a business" content is
   growth/optimism-coded; very little speaks to thin-margin survival enterprises realistically.
6. **Machine-readable, schema-validated content** that partners can pipe into apps, courses, print
   packs, IVR/audio, and translations — almost nobody publishes business basics as structured open data.

---

## 4. Differentiators to win

1. **Open + remixable + translatable by design (CC0 templates / CC-BY guides / MIT code).** The
   "Hesperian for micro-business" position — the only one that lets a Nigerian MFI, a Peruvian
   cooperative, and a US library all fork and localize the same source. *This is the single strongest
   differentiator.*
2. **Product-neutral and unfunnelled.** No bank/lender/processor/software steering, no affiliate links —
   structurally enforced. Wins trust that Google/Meta/bank content cannot.
3. **Jurisdiction-honest:** a principles core that admits what it doesn't know, plus expert-reviewed
   packs that point to the official source — never pretending to be universal legal/tax truth.
4. **Cash-first, low-literacy, offline-first** artifacts (CSV/ODS/PDF, print packs, WCAG-AA), reaching
   the unbanked/low-bandwidth users competitors design past.
5. **Structured open data**, so the corpus is a reusable substrate (courses/apps/audio/translations),
   not a dead-end website.
6. **Evidence-based pedagogy** (rules-of-thumb, synthetic worked examples) rather than generic prose.

---

## 5. Claude API leverage — and the hard boundaries

**Where Claude adds leverage (drafting under human review):**
- **Draft plain-language guides and templates from authoritative public sources**, hitting a CEFR-B1
  reading level with synthetic worked examples — exactly the high-fan-out, bounded "one resource = one
  task" shape the plan defines.
- **Region-adaptation scaffolding:** given an expert-supplied set of *verified* facts for a
  jurisdiction, Claude drafts the pack prose, restructures the neutral core into local examples, and
  flags every sentence that makes a jurisdiction claim for expert verification.
- **Generate varied synthetic worked examples** (a tailor, a vegetable seller, a phone-repair stall)
  across currencies/contexts so numeracy examples feel local — using only fabricated figures.
- **Translation drafting + back-translation QA** for the localization framework (M4), always
  human-reviewed by a native speaker.
- **Editorial/compliance assists:** product-neutrality lint (flag brand/bank/processor terms), reading-
  level checks, glossary cross-link graph generation, disclaimer-presence checks, "this sentence is a
  jurisdiction claim" detection to route content to the right risk tier.
- **Accessibility variants:** draft pictographic captions and read-aloud/audio scripts for the
  lowest-literacy tier (ties to `open-pictograms` / `read-aloud-audio`).

**Where Claude must NOT decide (hard boundaries — these are gates, not preferences):**
- **No jurisdiction-specific legal/tax/registration facts may originate from the model.** Thresholds,
  fees, registration steps, legal-structure rules are **jurisdiction-specific and must come from the
  official authority and a human expert**, never from model memory — fabricated or stale rules are the
  top harm vector. Claude may *format and explain* expert-supplied facts; it may not *supply* them.
- **No individualized advice.** Claude must never tell a specific user whether to register, which
  structure to choose, or what tax they owe — that auto-escalates to `high` and is reframed to "consult
  a qualified local adviser / official source."
- **No fabricated citations or rules.** Every factual claim needs ≥2 verifiable, human-checked sources
  (packs: ≥1 official government authority). Model-asserted facts without a verified source fail the gate.
- **No income promises / get-rich-quick or growth framing.** Honest, anti-hype framing is a human
  editorial judgment Claude drafts toward but does not get to relax.
- **No product/brand recommendations.** Even when "helpful," the model must not name a bank, lender,
  processor, or app — product-neutrality is enforced, not advisory.
- **Final sign-off is human:** editorial reviewer (author ≠ reviewer) for every resource; jurisdiction-
  competent domain reviewer for every medium-risk pack. Claude output is always a *draft*.

---

## 6. Ten concrete optimizations

1. **Add an explicit "cash-first / unbanked-first" design rule** to the style guide: every template
   must work with a cash box + paper notebook before assuming a bank account or smartphone.
2. **Adopt "rules-of-thumb" pedagogy explicitly** (cite Drexler et al.) as a content-design principle,
   with a "one memorable rule per guide" requirement (e.g. "keep business money in a separate tin").
3. **Add an anti-hype / realistic-framing checklist item** (no income promises, no "passive income,"
   acknowledge survival-livelihood + failure reality) alongside product-neutrality in the reviewer
   checklist.
4. **Resolve the `marketing` topic gap:** either add `marketing` to the topic enum (low-risk, high-demand
   for traders: word-of-mouth, simple signage, repeat customers) or explicitly de-scope it in the plan.
5. **Extend the jurisdiction model beyond ISO-3166** to capture **sector** (e.g. food/health-licensed vs.
   general) so packs can express "in this place, food vendors additionally need X."
6. **Define the neutral/pack line concretely in policy:** enumerate which concepts are truly neutral
   ("what a threshold is") vs. pack-only ("the threshold is X"); make this a worked rubric, not prose.
7. **Pre-commit a low-literacy tier:** decide the numeracy/literacy floor (Open Q8) with the first
   partner and require pictographic + audio variants for the core templates, not just text.
8. **Mine ILO CC BY 4.0 (post-2023) and government public-domain material** as a verified sourcing lane;
   maintain a curated, license-checked source registry to accelerate authoring within the allow-list.
9. **Ship a "localize this pack" contributor kit** (template + checklist + expert-reviewer rubric) so a
   new partner can stand up a jurisdiction in a known, bounded process — directly de-risks the
   domain-reviewer bottleneck and powers forkability.
10. **Build a recency/"as-of" badge into the SSG** that visibly surfaces `lastReviewed` and auto-flags
    packs past their re-review interval as "may be out of date — check the official source," turning the
    staleness risk into a visible, honest UX signal.

---

## 7. Parallel & perpendicular spin-offs

- **Reusable region-adaptable guidance engine (the big one):** the architecture here — a
  jurisdiction-neutral principles core + ISO/sector-scoped, expert-reviewed packs + a "not advice" data
  gate + product-neutrality lint + provenance/license allow-list — is **not micro-business-specific**.
  Extract it as a shared Hee-Lee Oss library ("guidance-engine") that any regulated-but-helpful content
  project can adopt. This is the highest-leverage spin-off.
- **`financial-literacy-open` (parallel):** personal/household money basics (saving, debt, budgeting)
  share the unbanked-first design, rules-of-thumb pedagogy, and CC0 templates — natural sibling, shared
  glossary and style guide.
- **`benefits-navigator` (perpendicular, higher-risk):** the plan explicitly defers eligibility/grant
  matchmaking to this higher-risk project; the guidance engine's jurisdiction/"not advice" machinery is
  exactly what benefits-navigator needs, but with stronger expert review.
- **`repair-cafe-kits` / `tool-atlas` (parallel):** many micro-businesses are repair/maker trades; a
  pricing or bookkeeping guide can cross-link to repair skills (tool-atlas) and community repair models
  — shared "informal livelihood" audience and offline/print distribution channels.
- **`open-pictograms` / `read-aloud-audio` (perpendicular, accessibility):** the low-literacy/numeracy
  floor work feeds and is fed by these; the microbusiness corpus is a concrete first customer for
  pictographic + audio variants.

---

## 8. Open questions

1. **Neutral vs. pack line:** can the policy doc produce a *testable* rubric for which concepts are
   genuinely jurisdiction-neutral, or will every "should I register" edge always need a pack? (Blocks the
   schema's auto-escalation rules.)
2. **Cash-first vs. digital-payment reality:** in many target markets mobile money (M-Pesa-style) is now
   dominant — should the design be "cash-first" or "cash-and-mobile-money-first," and how do we stay
   product-neutral while acknowledging mobile money exists?
3. **Domain-reviewer supply:** what is the realistic recruitment path and incentive for jurisdiction-
   competent volunteer reviewers at ≥2/week? This is the most fragile real-world dependency.
4. **Marketing scope:** in or out? If in, what is the risk tier (likely low) and how does it avoid
   platform/product steering?
5. **Literacy/numeracy floor:** how low do we design for, and are pictographic/audio variants required
   for the core templates at launch or deferred?
6. **First jurisdiction selection criteria:** should the pilot jurisdiction be chosen for *reviewer
   availability* and *open-source-friendly government data* rather than just whoever the first partner is?
7. **Recency model:** what re-review interval (annual? on-law-change?) keeps packs honest without
   overwhelming a thin reviewer pool — and what is the auto-withdraw policy for stale packs?
8. **Measuring real outcomes:** the behavior-change metric (≥40% take a concrete action) depends on a
   partner-run survey — is a ≥20-respondent/90-day floor achievable for the likely first partner, and who
   owns building the literacy-appropriate, translated instrument (mbt-research-506)?

---

### Sources
- ILO SIYB: https://www.ilo.org/start-and-improve-your-business-siyb · https://www.itcilo.org/courses/ilo-certification-programme-siyb-trainers
- ILO Rights & Permissions (CC BY 4.0 since 2023-05-03): https://www.ilo.org/rights-and-permissions
- SCORE templates: https://www.score.org/templates-resources · SBA SBDC: https://www.sba.gov/local-assistance/resource-partners/small-business-development-centers-sbdc · CRS on SBDC: https://www.congress.gov/crs-product/IF12402
- Kiva: https://www.kiva.org/ · Kiva U: https://www.kiva.org/kivau/toolkits
- Khan Academy entrepreneurship: https://www.khanacademy.org/college-careers-more/career-content/career-profiles-start-a-business
- Grow with Google: https://grow.google/
- Hesperian "Where There Is No Doctor": https://en.hesperian.org/hhg/New_Where_There_Is_No_Doctor · https://en.wikipedia.org/wiki/Where_There_Is_No_Doctor
- World Bank Global Findex 2021: https://www.worldbank.org/en/news/feature/2022/07/21/covid-19-boosted-the-adoption-of-digital-financial-services
- Drexler, Fischer & Schoar, "Keeping it Simple: Financial Literacy and Rules of Thumb": http://www.womensworldbanking.org/youthsavingsguidelinks-EN/KeepingItSimple_ADrexler_GFischer_ASchoar.pdf
