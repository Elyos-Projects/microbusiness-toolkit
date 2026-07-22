# PLAN.md — microbusiness-toolkit

> Status: Draft · Version: 0.1.0 · Last updated: 2026-06-28 · Owner: TBD (maintainer — TO BE SECURED; must be named before M0 exit, target 2026-07-12) · Lane: donated

> **Ownership gate.** The Owner/Maintainer is currently **TBD — TO BE SECURED**. A named
> maintainer **must be filled before M0 exit** (hard M0 gate, not a nicety); target date to name
> the Owner is **2026-07-12**. Until then the schema, the editorial/"not-advice" policy, and the
> Definition of Shipped have no accountable owner and M0 cannot be declared done.

> **Source note.** No standalone proposal file exists yet at
> `governance/proposals/microbusiness-toolkit.md`. This plan is derived from the portfolio
> ROADMAP entry (Track 10) and the project brief: *open templates/guides for informal & small
> entrepreneurs (bookkeeping, pricing, registration basics); product-neutral; not professional
> advice; low risk.* Authoring the proposal is itself an M0 task (mbt-decide-000 captures the
> framing decisions). Where this plan and a future proposal disagree, the ratified proposal wins.

## Executive summary

**microbusiness-toolkit** is an open, reusable library of **plain-language guides and fill-in
templates** for informal and very small entrepreneurs — market traders, home-based makers,
single-person service providers, smallholder sellers, and the support workers who help them. It
covers the everyday business basics that separate a surviving microbusiness from a failing one:
**keeping simple records (bookkeeping), pricing work so it is actually profitable, and
understanding the basics of registering and formalizing** when that is beneficial.

The core insight: the practical knowledge that lets a microbusiness keep money straight, price
for profit, and formalize is normally transmitted through family, mentors, paid advisers, or
business-support programs — leaving the poorest and most informal entrepreneurs, who most need it,
without it. The open web's answer is a mix of country-specific government PDFs, paywalled
courses, and product-pushing "free" tools from banks and software vendors. microbusiness-toolkit
produces **product-neutral, openly-licensed** content: **CC-BY-4.0 guides** and **CC0 fill-in
templates** in **open, offline-friendly formats** (CSV / OpenDocument / printable PDF / Markdown),
stored as **machine-readable, schema-validated resources** so partners can remix them into courses,
apps, print packs, and translations.

Each guide or template is a self-contained, bounded unit — **one resource = one task** with high
fan-out — which fits Hee-Lee Oss' donated lane well. **Overall risk is low**, but the content sits next
to regulated domains. Anything that becomes **jurisdiction-specific** (how to register a business,
tax-registration thresholds, choosing a legal structure) is **medium risk**: it must carry a
mandatory **"not professional advice"** framing and be reviewed by a **domain-competent reviewer
for that jurisdiction** before it ships. Content that would cross into individualized legal, tax,
or financial *advice* — or that would help anyone evade a legal obligation — is **out of scope and
refused** (it would auto-escalate to `high` and be reframed to "consult a qualified local adviser").

The headline gates are: (1) a **"not advice" + jurisdiction gate** — every regulated-domain
resource is principles-based or clearly jurisdiction-scoped, carries the standard disclaimer, and
(for jurisdiction packs) is locally expert-reviewed; (2) a **license/provenance gate** — original
content only, citing authoritative public/PD/CC sources (government and IGO guidance) without
copying; and (3) a **product-neutrality gate** — no brand, bank, payment-processor, lender, or
software recommendations, no affiliate links, no for-profit primary benefit.

## Problem & beneficiaries

**Who is helped.** Informal and micro-scale entrepreneurs who run a livelihood with little or no
formal business training, and the people who support them:

- Sole traders and home-based businesses (food, crafts, repairs, tailoring, beauty, tutoring).
- Market and street vendors, smallholder producers selling surplus, gig/own-account workers.
- People moving from informal to formal operation (registering, opening a business account,
  becoming tax-aware) who need to understand the basics first.
- **Intermediaries** — microfinance loan officers, small-business development centers, women's and
  refugee entrepreneurship programs, cooperatives, libraries, and adult-education tutors — who need
  free, remixable, translatable teaching material.

Many beneficiaries have **constrained literacy/numeracy, low bandwidth, mobile-only or no internet,
and limited time**. This shapes the whole design: plain language, low-numeracy-friendly worked
examples, printable/offline artifacts, and small downloads.

**The need.** The premise — that lack of basic bookkeeping/pricing/formalization know-how is a
real barrier for microentrepreneurs — is well supported by the existence of microfinance financial-
literacy programs, ILO/World Bank small-business training curricula, and SBDC/enterprise-agency
advice services worldwide. That is a credible *general* need. However, a **specific partner
organization that will adopt the toolkit, confirm it fits real beneficiaries, and report use is TO
BE SECURED.** Until such a partner signs on, `verifiedNeed` on individual tasks is honestly set to
**`false`**, and the Definition of Shipped's "adopted by ≥ 1 partner" clause is an open dependency,
not an assumption.

**Partner org.** TO BE SECURED — target profiles: a microfinance institution or MFI network, a
small-business development center / enterprise agency, a women's or refugee/migrant
entrepreneurship nonprofit, a cooperative federation, or a public-library small-business program.
Outreach is itself a milestone task (M1). Because regulated-domain content is jurisdiction-specific,
the **first partner also anchors the first jurisdiction pack** (M3).

**Why not the existing web.** Existing material is (a) not openly licensed, so it cannot be remixed
into local-language courses or apps; (b) usually tied to one country's rules with no clean
principles layer; (c) frequently produced by banks/software vendors and steered toward a product;
and (d) rarely designed for low-literacy, offline, mobile-first use. microbusiness-toolkit is the
open, product-neutral, remixable, offline-friendly alternative.

## Goals and non-goals

**Goals**
- Publish a browsable, openly-licensed library of **plain-language guides** (CC-BY-4.0) and
  **fill-in templates** (CC0) covering bookkeeping, pricing, and registration/formalization basics.
- Keep the content **product-neutral** — teach concepts and decisions, never recommend a specific
  brand, bank, lender, processor, or software.
- Make everything **machine-readable** (schema-validated) and available in **open, offline-friendly
  formats** (CSV, OpenDocument, printable PDF, Markdown) so partners can remix, print, and translate.
- Separate a **jurisdiction-neutral principles core** from clearly-labeled **jurisdiction packs**,
  so the regulated-domain content is honest about where it does and does not apply.
- Hold a **"not professional advice"** standard: regulated-domain (medium-risk) resources carry the
  standard disclaimer and pass a domain-competent reviewer for the relevant jurisdiction.
- Make resources **bounded and forkable** for high-quality donated-lane fan-out.
- Secure ≥ 1 partner that adopts the toolkit and reports real beneficiary use.

**Non-goals**
- **Not** individualized legal, tax, accounting, or financial advice for a specific person or
  business — the toolkit teaches general literacy and provides blank templates only.
- **Not** a directory or recommender of banks, lenders, payment processors, accounting software,
  marketplaces, or any product/brand; **no affiliate links, no sponsorships.**
- **Not** a bookkeeping/accounting *application* or SaaS — it ships documents and blank templates,
  not a hosted ledger that stores users' financial data.
- **Not** a grant-finder, loan-matchmaker, or eligibility-screening service for any specific
  program (that is closer to the high-risk `benefits-navigator` and is out of scope).
- **Not** a source of guidance on evading registration, tax, customs, labor, or licensing
  obligations, on structuring to launder money, or on disguising a for-profit as something else —
  explicitly refused and flagged.
- **Not** a host for personal financial data; templates are blank, and worked examples use
  **synthetic** figures only.
- **Not** a definitive legal reference; jurisdiction packs are *orientation* that point users to the
  official source and a qualified local adviser, not a substitute for them.

## Success metrics (outcomes)

Outcome-based and beneficiary-centric. Vanity metrics (raw pageviews, downloads, stars) are
explicitly **not** primary.

| Metric | Baseline (2026-06-28) | Target (first 2 phases) |
| --- | --- | --- |
| Peer-reviewed, published resources (guides + templates) | 0 | 20+ (a ≥ 12-item jurisdiction-neutral core, plus templates) |
| Support orgs / programs adopting the toolkit | 0 | ≥ 1 with written adoption + use report |
| Beneficiary-reported usefulness ("helped me keep records / price / understand registration") | n/a | ≥ 80% agree, **≥ 20 respondents** over a **rolling 90-day** post-adoption window (target ≥ 30% response rate) |
| Beneficiary behavior change (self-reported: started keeping records, re-priced, or began formalizing) | n/a | ≥ 40% of surveyed beneficiaries report ≥ 1 concrete action taken |
| Medium-risk (jurisdiction-pack) resources shipped with completed local-expert review + disclaimer | 0 | 100% of medium-risk resources (no exceptions) |
| Resources with recorded source provenance + valid license | n/a | 100% (hard gate) |
| Product-neutrality compliance (no brand/affiliate content) | n/a | 100% (hard gate; CI + review) |
| Downstream reuse (translations, course/app integrations, print packs citing the toolkit) | 0 | ≥ 1 documented external reuse |
| Schema-valid machine-readable template pack published | none | 1 versioned release (CC0 templates + CC-BY guides) |

Note: partner adoption, **beneficiary usefulness, and behavior change** are the **true outcome
measures**; resource count and dataset release are enablers, not the goal. The usefulness/behavior
metrics depend on the beneficiary survey instrument — backlogged as **mbt-research-506** and a
prerequisite for reporting them; the sample size (≥ 20) and 90-day window are the floor that survey
must be designed to hit. The survey must be **literacy-appropriate and translated** for the partner's
beneficiaries.

## Scope

**In scope**
- A **resource schema** (JSON Schema) capturing: title, slug, type (`guide` | `template`), topic
  (bookkeeping | pricing | registration | formalization | record-keeping | glossary), audience,
  reading level, jurisdiction scope (`neutral` | ISO-3166 codes), riskTier, the **not-advice
  disclaimer block**, body/sections, worked examples (synthetic data), template artifacts (file +
  open format + license), product-neutrality assertion, sources (with license), version,
  lastReviewed, reviewers.
- A **style + plain-language guide** and a **"not-advice / jurisdiction / product-neutrality"
  policy** that define the editorial bar and the medium/high risk rubric.
- Jurisdiction-neutral **core content**: bookkeeping basics, separating personal/business money,
  simple record-keeping, pricing for profit (cost-based + break-even), invoicing/receipts, simple
  budgeting/cash-flow, and a glossary.
- **Templates**: income/expense cash book, invoice, receipt, simple budget / cash-flow forecast,
  basic profit calculation — all in CSV + OpenDocument + printable PDF.
- **Jurisdiction packs** (medium-risk): registration basics, tax-registration basics, and
  business-structure overview for one pilot jurisdiction, each locally expert-reviewed.
- A **static-site renderer** over validated resources, plus a downloadable, versioned pack.
- Per-source provenance records; an offline/print-friendly export path.

**Out of scope (will NOT do)**
- Brand/product/bank/lender/processor/software recommendations, price comparisons, affiliate links.
- A hosted bookkeeping/accounting app or any service that stores a user's real financial data.
- Individualized legal/tax/accounting/financial advice, eligibility screening, or
  loan/grant matchmaking.
- Definitive legal interpretation; jurisdiction packs orient and point to official sources, they do
  not adjudicate.
- Any guidance to evade legal/tax/licensing/labor obligations, to launder money, or to
  misrepresent a business — explicitly refused.
- Collection or storage of beneficiary PII or financial figures; worked examples are synthetic.
- Comprehensive coverage of every country at launch — jurisdiction packs are added deliberately,
  one expert-reviewed pilot at a time.

## Solution approach & architecture

A **content-and-data project** with a thin software layer. The valuable artifact is the structured,
reviewed corpus of guides and templates; the static site is a renderer over it.

**Components**
1. **Schema package** — a versioned JSON Schema for a resource, validated in CI via AJV (mirrors
   `packages/schema` conventions).
2. **Content corpus** — one file per resource. The **authoring format (structured JSON vs
   Markdown-with-front-matter compiled to JSON) is decided in M0**, before seed authoring, because
   the schema, validation tooling, and authoring workflow all depend on it; prose lives in defined
   fields, authored in Markdown either way. Organized by topic and jurisdiction scope.
3. **Template artifacts + provenance store** — each fill-in template ships as **CSV + OpenDocument
   (.ods/.odt) + printable PDF**, generated from a single source of truth where practical, each
   paired with a provenance/license record. Synthetic example data only.
4. **Static-site generator (SSG)** — renders validated resources into an accessible, low-bandwidth,
   **print- and offline-friendly** site with topic navigation, jurisdiction filtering, search, and
   a downloadable pack. SSG choice resolved by an M0/M1 spike, decided **before** the M2 build.
5. **Editorial/compliance tooling** — lint/validate scripts run in CI: schema validation, license-
   field + allow-list checks, **disclaimer-presence** check for regulated topics, a
   **product-neutrality lint** (flags brand/bank/processor terms and URL/affiliate patterns for
   human confirmation), and a **"medium-risk ⇒ jurisdiction + expert reviewer recorded"** rule.

**Tech stack.** TypeScript, ESM, pnpm workspaces. AJV for validation. A lightweight, well-supported
SSG (Astro vs Eleventy vs other) chosen for accessibility (WCAG-AA aim), static + offline output,
small page weight, and low maintenance. **Guides: CC-BY-4.0. Templates: CC0-1.0. Code: MIT.**

**Data model (resource, abridged).**
```
id, slug, title, type: enum("guide"|"template"),
topic: enum("bookkeeping"|"pricing"|"registration"|"formalization"|"record-keeping"|"glossary"),
audience, readingLevel, language,
jurisdiction: { scope: enum("neutral"|"country"|"subnational"), codes[]  // ISO-3166 when not neutral },
riskTier: enum("low"|"medium"|"high"),
notAdvice: { required:boolean, disclaimerId, statement },      // mandatory for regulated topics
productNeutral: boolean,                                       // asserted true; CI + review verify
body: { sections[] }, workedExamples: [{ note, syntheticData:true }],
templateArtifacts: [{ file, format: enum("csv"|"ods"|"odt"|"pdf"|"md"),
                      license: enum("CC0-1.0"|"CC-BY-4.0"), isOriginal:boolean }],
sources: [{ title, url, publisher, license: enum(<allow-list>), accessed, sourceVerified:boolean, note }],
license, version, lastReviewed, reviewers[]
```

`riskTier` is a **closed enum** (`low | medium | high`). The schema **auto-escalates to `medium`**
any resource whose `topic` is `registration` or `formalization`, or whose `jurisdiction.scope` is
not `neutral`; such resources require `notAdvice.required = true` and ≥ 1 recorded jurisdiction-
competent reviewer. Content that would constitute individualized regulated advice **auto-escalates
to `high`** (credentialed expert sign-off) or is reframed to "consult a qualified local adviser."

`sources[].license` is constrained to a **closed allow-list** (see Licensing); any non-PD source
additionally requires `sourceVerified:true` (a recorded human source-URL check).

**Key decisions (locked)**
- **Guides CC-BY-4.0; templates CC0-1.0.** Fill-in artifacts are released CC0 so a microentrepreneur
  can use, fork, and rebrand them with **zero attribution burden**; explanatory guides are CC-BY so
  authorship/provenance is preserved. (Decision D1.)
- **Open, offline-first formats only.** Every template ships CSV + OpenDocument + printable PDF; no
  proprietary-only (.xlsx/.docx-only) artifacts; pages must be usable on low bandwidth and printable.
  (D2.)
- **Principles core + jurisdiction packs.** Default content is jurisdiction-neutral and principles-
  based; anything country/region-specific is an explicitly-labeled, locally expert-reviewed pack.
  (D3.)
- **"Not advice" as data, not styling.** `notAdvice.required` and the disclaimer block are data the
  SSG and CI enforce, so the disclaimer on regulated-topic resources cannot be dropped. (D4.)
- **Product neutrality is a hard gate.** No brand/bank/lender/processor/software names as
  recommendations, no affiliate/sponsor links; enforced by lint + review. (D5.)
- **Synthetic data only.** Worked examples never use real people or real financial records. (D6.)
- **Bounded tasks.** Each guide/template is one task with a fixed template for consistent fan-out.

## Data, licensing & compliance

**This section is a hard gate. Be conservative.**

- **Text content:** 100% original writing for this project. Concepts and any jurisdiction facts are
  verified against **authoritative public sources** — government tax/registration authorities,
  IGO/NGO small-business curricula (e.g. ILO, World Bank/IFC, OECD), and official statistics — which
  are **cited, never copied or paraphrase-laundered.** Government works vary in copyright status by
  country; each source's license/terms are checked and recorded, and only **public-domain or
  open/CC-licensed** material is reused as content (everything else is citation-only).
- **Source allow-list (for reused content/facts):** `public-domain`, `CC0-1.0`, `CC-BY-4.0`,
  `CC-BY-SA-4.0` (only if isolated and attributed), and **official-government-work-with-verified-
  reuse-terms**. Anything off-list (including unclear or "all rights reserved") is **citation-only**,
  never reused as content, and fails the content-reuse check.
- **Template artifacts:** **original** spreadsheets/forms authored for this project, released
  **CC0-1.0**. No templates copied from vendor or government forms unless their terms explicitly
  permit redistribution and modification (recorded).
- **Output license:** **guides CC-BY-4.0, templates CC0-1.0, code MIT.** Each resource states its
  license explicitly; the dataset release records per-artifact license.
- **Attribution:** CC-BY guides carry the canonical attribution string and per-source credits; CC0
  templates carry an optional courtesy credit but impose no attribution requirement.
- **Privacy / PII:** the project handles **no personal data** and stores **no beneficiary financial
  figures**. No user accounts; no PII-collecting analytics in the first phases. Worked examples use
  **synthetic** figures. The beneficiary survey (M4) collects only **aggregate/de-identified**
  responses under informed consent, run **by the partner**, never raw financial records.
- **Provenance model:** a machine-readable `sources[]` block per resource with publisher, URL,
  license, retrieval date, and `sourceVerified` flag; published with the dataset so reuse is auditable.
- **Currency/recency:** jurisdiction facts (thresholds, fees, registration steps) change; each pack
  records `lastReviewed` and an "as-of" date and is on a re-review cadence (M4). Stale facts are a
  flagged risk (see Risks).
- **Refusal compliance:** content that would help evade legal/tax/licensing/labor obligations,
  launder money, disguise a for-profit, or give individualized regulated advice is **refused and
  flagged** per Hee-Lee Oss guardrails — regardless of framing.

## Quality, review & risk gates

**Risk tier.** Project baseline **low** (bookkeeping/pricing/templates are general financial-
literacy content). Individual resources are **medium** when they are **jurisdiction-specific** or
cover **registration/formalization/tax** topics — the `riskTier` enum records this and the schema
**auto-escalates** those resources to `medium`. Anything that would become **individualized legal,
tax, or financial advice**, or that touches a benefits/eligibility determination,
**auto-escalates to `high`** (credentialed expert sign-off before merge) or is reframed to defer to
a qualified local adviser. The written **medium/high rubric is a hard predecessor of the schema
task** (the schema encodes the boundary the rubric defines).

**Per-resource quality floor (beyond schema-validity).** Every resource must additionally clear:
- **Minimum-citation rule:** ≥ 2 authoritative, independent cited sources for any factual claim;
  jurisdiction packs: ≥ 1 must be the **official government authority** for that jurisdiction.
- **Plain-language bar:** written to a defined reading level (target ≈ CEFR B1 / plain-language
  equivalent), with at least one **worked example using synthetic data**; reviewer confirms it.
- **Not-advice + product-neutrality checklist:** reviewer confirms the disclaimer is present (for
  regulated topics) and that no brand/bank/lender/processor/software is recommended and no
  affiliate/sponsor link appears — signed item-by-item, not "looks good."
- **Audit/sampling rate:** the maintainer re-audits a **rolling ≥ 10% sample** of published
  resources each cycle to catch drift across fan-out authors.
These apply to **all authoring tasks** in TASKS.md.

**Required review before "done":**
- **Every resource:** editorial review against the style/plain-language guide and the checklist by
  a maintainer/reviewer other than the author (author ≠ reviewer).
- **Medium-risk (jurisdiction/registration/tax) resources:** **additional review by a domain-
  competent reviewer for that jurisdiction** — competency evidenced by **one of**: a relevant
  professional qualification (accountant/bookkeeper, business adviser/SBDC counselor, or a
  legal-aid/clinic worker for registration topics), documented small-business-advisory experience,
  or a recognized enterprise-agency credential. This review confirms factual accuracy *as of* a
  recorded date, correct "not advice" framing, and that the content does not stray into
  individualized advice. Recorded in `reviewers[]`/`lastReviewed`.
- **High-risk escalations:** a credentialed expert (e.g. a licensed accountant/lawyer for the
  jurisdiction) — expected to be rare because such content is normally reframed out of scope.
- **License/provenance + product-neutrality gate:** automated CI checks (license allow-list,
  disclaimer presence, neutrality lint) plus **mandatory human source-URL verification** of every
  non-PD reused source.

**Definition of Shipped (project).** A published, browsable toolkit with a growing, peer-reviewed
set of guides and templates, **adopted by ≥ 1 support organization**, with downloadable open data
(CC-BY guides + CC0 templates). Per Hee-Lee Oss' "delivered, not merged" bar, a resource is *delivered*
only when: acceptance criteria met + schema-valid + CI green + editorial (and, if medium, local-
expert) review passed + disclaimer/neutrality verified + published on the live toolkit + reachable
by intended beneficiaries (online **or** as an offline/print pack a partner distributes).

## Roadmap & milestones

**M0 — Foundation & cold-start (thin).**
Goal: make it possible to author one correct, neutral, machine-readable resource end-to-end.
Exit criteria: resource JSON Schema published and CI-validated; style/plain-language guide +
"not-advice/jurisdiction/product-neutrality" policy (with medium/high rubric) merged **before** the
schema is finalized; **one** complete reference resource (a low-risk jurisdiction-neutral template +
its guide, e.g. a simple income/expense cash book) authored, reviewed, schema-valid, and exported in
CSV + ODS + PDF; repo scaffolding (TS/ESM/pnpm, lint, validate) green; **named Owner in place.**

**M1 — Seed core & partner outreach.**
Goal: a credible jurisdiction-neutral starter set + a real beneficiary path.
Exit criteria: ≥ 12 jurisdiction-neutral core resources published (bookkeeping basics,
separating personal/business money, simple record-keeping, pricing for profit, break-even,
invoicing/receipts, simple budget/cash-flow, profit calc, glossary, plus templates); glossary +
cross-link graph in place; ≥ 1 partner outreach packet sent and ≥ 1 partner conversation logged.

**Post-M1 go/no-go gate (partner check) — blocks M2 site build.**
- **Go:** ≥ 1 partner at least verbally committed to adopting the toolkit (and the SSG choice
  already decided) → proceed to M2 as written. The committing partner **anchors the first
  jurisdiction** for M3.
- **No-go (no partner committed):** do **not** halt. Switch to the **fallback "delivered"
  definition** — ship the schema-valid core corpus + the versioned **downloadable pack** (CC-BY
  guides + CC0 templates) as the delivered outcome, **defer the hosted site build** until a partner
  lands, and keep outreach (mbt-research-106) as the active critical-path task. Keeps "delivered,
  not merged" honest when adoption — the true outcome — has not yet landed.

**M2 — Static-site explorer & pack release.**
Goal: beneficiaries can browse, print, and reuse it. **Gated on the post-M1 go/no-go** and on the
SSG choice being decided. Exit criteria: SSG renders all resources into an accessible (WCAG-AA aim),
low-bandwidth, **print/offline-friendly** site with topic + jurisdiction filtering and search; first
versioned **pack** published (CC-BY guides + CC0 templates) with provenance; live URL.

**M3 — Jurisdiction packs & regulated-topic hardening (medium-risk track).**
Goal: prove the medium-risk pipeline on the first jurisdiction (anchored by the M1 partner).
Throughput/SLA: the local-expert review gate is the bottleneck — plan on a committed reviewer
clearing **≥ 2 resources/week within a 5-business-day SLA**; if capacity is short, throttle
medium-risk authoring to reviewer throughput rather than queuing unreviewed content. Exit criteria:
jurisdiction-pack authoring + local-expert review process documented; CI enforces "medium-risk ⇒
disclaimer + jurisdiction codes + recorded jurisdiction-competent reviewer"; ≥ 3 medium-risk
resources shipped for the pilot jurisdiction (registration basics, tax-registration basics,
business-structure overview), each disclaimer-carrying and locally expert-reviewed; **no
individualized-advice content shipped.**

**M4 — Breadth, localization & adoption.**
Goal: breadth + translation + confirmed real-world use. Exit criteria: ≥ 8 additional resources
(expanded templates + a second topic/jurisdiction as capacity allows); localization framework + the
core pack translated into ≥ 1 partner-relevant language; ≥ 1 partner adoption confirmed in writing
with a use report; beneficiary survey run (≥ 20 respondents / 90-day window) and results reported; ≥
1 documented external reuse; re-review cadence running (esp. jurisdiction packs vs. law changes).

## Work breakdown

The itemized, schema-mapped backlog lives in **TASKS.md**, organized by the milestones above
(M0–M4): a task table per milestone (ID, title, type, size, risk, deliverable, dependencies,
reviewer), acceptance criteria for the most important tasks, a per-milestone Definition of Done, a
backlog of sized-but-unscheduled work, and a complete example Task JSON for the first M0 task.

## Governance, roles & stakeholders

- **Maintainer (Owner):** TBD — **TO BE SECURED**; owns the schema, style/policy guides, release
  cadence, and Definition of Shipped. **Hard gate: filled before M0 exit; target 2026-07-12.**
- **Editorial reviewers (rotation):** review for clarity, plain-language level, completeness, schema
  validity, citations, product-neutrality, and disclaimer presence. **Author ≠ reviewer.**
- **Domain reviewers (jurisdiction packs) — TO BE SECURED:** for each jurisdiction, a reviewer
  competent in that jurisdiction's small-business registration/tax basics (accountant/bookkeeper,
  SBDC/enterprise-agency adviser, or legal-aid/clinic worker). Mandatory for medium-risk resources;
  high-risk escalations require a credentialed professional. **COI rule: an author may never be the
  editorial or domain reviewer of their own resource**, even where the reviewer is partner staff.
- **Steward (last-mile owner) — TO BE SECURED:** ensures resources actually reach beneficiaries
  (online or print/offline packs) and that partner adoption + beneficiary feedback is collected.
- **Partner / requestor — TO BE SECURED:** MFI / SBDC / entrepreneurship nonprofit / cooperative /
  library program; anchors the first jurisdiction and the beneficiary survey.
- **Expert reviewers (risk tiers):** credentialed accountant/lawyer on call for any high-stakes
  escalation; not expected in normal flow, but the path exists.

## Dependencies & integrations

- **Hee-Lee Oss pieces:** Task JSON schema (`packages/schema`), CLI workspace-prep + PR flow (donated
  lane), governance/review process, the registry.
- **External tooling:** chosen SSG (Astro/Eleventy — TBD via spike), AJV for validation, an
  OpenDocument/CSV/PDF generation toolchain for templates, a plain-language readability checker.
- **Datasets/sources:** authoritative public small-business guidance — government tax/registration
  authorities (per jurisdiction), ILO/World Bank-IFC/OECD SME materials, official statistics — used
  for **verification and citation**, reused as content **only** where PD/open and license-verified.
- **Partner dependency:** the Definition of Shipped's adoption clause and the first jurisdiction
  pack both depend on securing a partner — tracked as a true external dependency.
- **Translation dependency:** localization (M4) depends on translator capacity in the partner's
  beneficiary language(s) and on the schema anticipating localization (Open Q).

## Risks & mitigations

| Risk | Likelihood | Impact | Mitigation | Owner |
| --- | --- | --- | --- | --- |
| Content read as individualized legal/tax/financial advice | Medium | High | Mandatory "not advice" disclaimer as enforced data; principles-core vs jurisdiction-pack split; medium-risk auto-escalation; individualized-advice content reframed/refused; domain-expert review | Maintainer + Domain reviewer |
| Jurisdiction facts go stale (fees/thresholds/steps change) | High | Medium | "as-of" date + `lastReviewed` per pack; re-review cadence (M4); packs point to the official source as the authority; stale packs flagged/withdrawn | Domain reviewer |
| Product-neutrality breach (brand/bank/affiliate creep) | Medium | High | Explicit non-goal; neutrality lint in CI; reviewer checklist item; no sponsorships ever | Maintainer |
| Source reused under an incompatible license (gov work ≠ public domain everywhere) | Medium | High | Source allow-list enforced; non-PD sources need verified terms; off-list = citation-only; provenance recorded | Maintainer |
| No partner secured → Definition of Shipped not met | Medium | High | Outreach from M1; post-M1 go/no-go; fallback "delivered" = corpus + downloadable pack; `verifiedNeed=false` until confirmed | Steward |
| Domain-review throughput bottleneck stalls jurisdiction packs | Medium | Medium | Review SLA (≥ 2/wk, ≤ 5 business days); throttle medium-risk authoring to reviewer capacity; principles core proceeds in parallel | Domain reviewer |
| Content encourages illegal operation / evasion (mis-steered) | Low | High | Guardrail refusal + flag; framing is "formalize when beneficial," never "evade"; documented in policy | All authors/reviewers |
| Beneficiary harm from a pricing/bookkeeping error in a template | Low | Medium | Synthetic worked examples reviewed for correctness; templates compute simply and transparently; disclaimer; reviewer-not-author | Editorial reviewer |
| Accessibility/low-bandwidth shortfall excludes target users | Medium | Medium | WCAG-AA + low-bandwidth + print/offline targets in SSG acceptance; plain-language bar | Maintainer |
| Inconsistent quality across fan-out authors | Medium | Medium | Strict schema + style/policy guides + template; reviewer-not-author rule; CI lint; ≥ 10% audit | Maintainer |
| PII/financial data accidentally collected or committed | Low | High | No accounts/analytics; synthetic examples only; survey is partner-run + de-identified; secrets/PII never committed | Maintainer |
| Maintainer bandwidth / bus factor | Medium | Medium | Document everything; reviewer rotation; small forkable tasks; CC0/CC-BY/MIT forkability | Maintainer |

## Security & privacy

- **Threat surface is small:** a static site + structured data + downloadable documents; no user
  accounts, no server-side state, no PII collection in the first phases.
- **Secrets:** none for content work; any CI/deploy tokens live in CI secrets only and are never
  written into resources, logs, receipts, or commits (per Hee-Lee Oss rules).
- **PII / financial data:** none collected or stored. Worked examples are **synthetic**; the M4
  beneficiary survey is **partner-run, consented, aggregate/de-identified** and never gathers raw
  financial records. Contributors credited by chosen handle only.
- **Abuse/misuse prevention:** the main misuse vector is content being steered toward evasion of
  legal/tax obligations or money-laundering structuring, or toward a product. Mitigated by refusal
  guardrails, the product-neutrality lint, the "not advice" gate, domain review, and explicit
  non-goals — enforced at authoring/review time, not just policy text.
- **Supply chain:** keep the SSG/toolchain dependency set minimal and pinned; static + offline
  output reduces runtime attack surface. Generated PDFs/ODS are checked to embed no tracking or
  external calls.

## Sustainability & maintenance

- **After delivery:** maintainer + reviewer rotation keep resources current; `lastReviewed` and
  per-pack "as-of" dates drive a re-review cadence — **jurisdiction packs are re-checked against the
  official source on a fixed schedule** because law/fees change, and withdrawn if they cannot be
  kept current.
- **Outcome tracking:** the steward collects partner adoption, beneficiary usefulness, and
  **behavior-change** feedback (the real success metrics) and feeds it into the backlog.
- **Low operating cost:** static hosting + downloadable packs keep running costs near zero,
  supporting longevity independent of any single funder; offline/print packs work with no hosting.
- **Forkability:** CC-BY guides + CC0 templates + MIT code + an open schema mean the work — and any
  partner's localized fork — survives even if the original maintainers step away.

## Open questions

1. **Partner & first jurisdiction:** which support org adopts first, and which jurisdiction does it
   anchor for M3? (Blocks Definition of Shipped and the medium-risk track.)
2. **SSG choice:** Astro vs Eleventy vs other — resolved by an M0/M1 spike, **decided before the M2
   build.** Ranked criteria: (a) WCAG-AA + low-bandwidth/offline output, (b) print-friendliness,
   (c) build determinism, (d) dependency/supply-chain footprint, (e) i18n support, (f) maintenance.
3. **Authoring format:** structured JSON vs Markdown-with-front-matter — **decided in M0** before
   seed authoring.
4. **Template licensing edge:** confirm **CC0-1.0 for templates** (zero attribution burden) vs
   CC-BY — D1 locks CC0, but verify it suits the first partner's reuse needs.
5. **Localization scope:** which languages first, and does the schema need to anticipate
   multi-language now (vs. per-language resource files)?
6. **Jurisdiction recency model:** what re-review interval and "as-of" policy keeps packs honest
   without overwhelming reviewers? (e.g. annual + on-law-change.)
7. **Where exactly is the medium/high line** for borderline topics (e.g. "should I register?" vs
   "here is how registration generally works") — needs the written rubric in the policy doc, a hard
   predecessor of the schema task.
8. **Numeracy/literacy floor:** how low can reading/numeracy be assumed, and do we need pictographic
   or audio variants (links to `open-pictograms` / `read-aloud-audio`)?

## References

- `C:\code\hee-lee-oss\CLAUDE.md` — Hee-Lee Oss work rules, lanes, quality bar, refusal guardrails.
- `C:\code\hee-lee-oss\docs\good-deed-definition.md` — the 5 good-deed criteria + risk tiers.
- `C:\code\hee-lee-oss\packages\schema\src\schemas.ts` — Task JSON schema (TASKS.md maps to it).
- `C:\code\hee-lee-oss\planning\ROADMAP.md` — portfolio roadmap (Track 10 entry for this project).
- `governance/proposals/microbusiness-toolkit.md` — **TO BE WRITTEN** (no proposal exists yet).
- ILO / World Bank–IFC / OECD small-business & financial-literacy materials — verification/citation
  sources (reuse only where PD/open and license-verified).
- Creative Commons CC-BY-4.0 (guides) and CC0-1.0 (templates); MIT License (code).
</content>
</invoke>
