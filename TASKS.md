# TASKS.md — microbusiness-toolkit

> Status: Draft · Version: 0.1.0 · Last updated: 2026-06-28 · Owner: TBD (maintainer — TO BE SECURED; must be named before M0 exit, target 2026-07-12) · Lane: donated

## How these tasks map to Hee-Lee Oss

Each row below becomes one **Task JSON** validated against `packages/schema/src/schemas.ts`. Field
mapping:

- **id** → stable `mbt-<area>-NNN` (the table's ID column).
- **title** → the task title.
- **project** → `"microbusiness-toolkit"`.
- **type** → one of `code | research | writing | data | design-spec | maintenance` (guide/template
  authoring = `writing`; schema/policy/style guide = `design-spec`; SSG/CI/scaffold = `code`; pack/
  glossary dataset = `data`; partner outreach/source verification = `research`; re-review =
  `maintenance`).
- **lane** → `donated` (no funded tasks; a funded task would require `fundedBudgetUsd`).
- **priority** → `high | medium | low` (set per task in the JSON; the table's **Size** column is the
  *token estimate*, not priority).
- **domain** → array, e.g. `["economic-empowerment","financial-literacy","small-business","open-education","poverty-alleviation"]`.
- **riskTier** → `low` by default; **`medium`** for jurisdiction-specific or registration/tax/
  formalization resources (Risk column); individualized-advice content auto-escalates to `high` and
  is reframed/refused.
- **urgent** → boolean (default `false`).
- **deliverable** → `pr | dataset | document | translation` (Deliverable column).
- **tokenEstimate** → `small | medium | large` (Size column).
- **status** → `open` for all (new backlog).
- **context / objective / acceptanceCriteria[] / output** → from the task detail.
- **resources[]** → links to schema, style/policy guides, source list, PLAN.md.
- **requestor** → partner org (TO BE SECURED) — omitted/empty until confirmed.
- **verifiedNeed** → **`false`** on all tasks until an adopting partner is secured (honest).
- **outputLicense** → **`CC-BY-4.0`** for guides, **`CC0-1.0`** for templates, **`MIT`** for code.

Reviewer column: **Ed** = editorial reviewer (author ≠ reviewer); **Dom** = jurisdiction-competent
domain reviewer (mandatory for medium-risk; never the resource's own author); **Maint** =
maintainer; **Steward** = last-mile owner.

**Per-resource quality floor (applies to every `writing`/`data` authoring task).** Beyond schema-
validity, each resource must clear: (a) **≥ 2 authoritative independent citations** (jurisdiction
packs: ≥ 1 official government authority); (b) **plain-language bar** (≈ CEFR B1) with ≥ 1
**synthetic** worked example; (c) **not-advice + product-neutrality checklist** signed off; (d)
inclusion in the maintainer's **rolling ≥ 10% audit sample**. See PLAN.md → Quality gates.

---

## Milestone M0 — Foundation & cold-start

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| mbt-decide-000 | Decide authoring + template formats and write the project framing (proposal stub) | design-spec | small | low | document | — | Maint |
| mbt-policy-003 | Write "not-advice / jurisdiction / product-neutrality" policy + medium/high risk rubric | design-spec | medium | medium | document | — | Dom, Maint |
| mbt-schema-001 | Define resource JSON Schema (+ AJV CI validation) | design-spec | medium | low | pr | decide-000, policy-003 | Maint |
| mbt-guide-002 | Write editorial + plain-language style guide + reviewer checklist | design-spec | small | low | document | schema-001 | Maint |
| mbt-repo-004 | Scaffold repo (TS/ESM/pnpm, lint, validate, CI) | code | small | low | pr | — | Maint |
| mbt-template-005 | Reference resource: simple income/expense cash book (CSV+ODS+PDF) + its guide | writing | small | low | document | schema-001, guide-002 | Ed |

**Acceptance criteria — key tasks**

- **mbt-decide-000** (predecessor of schema-001)
  - Authoring format (structured JSON vs Markdown+front-matter) chosen and recorded with rationale,
    before schema/tooling/seed authoring; the schema/tooling target that format.
  - Template artifact formats locked to **CSV + OpenDocument + printable PDF** (no proprietary-only).
  - A short proposal stub is written to `governance/proposals/microbusiness-toolkit.md` capturing
    scope, lane, license split (CC-BY guides / CC0 templates), and the "not advice" stance.
- **mbt-policy-003** (predecessor of schema-001 — the schema encodes this rubric)
  - Defines the **medium/high line**: registration/tax/formalization or any jurisdiction-specific
    resource is `medium` and requires the disclaimer + a jurisdiction-competent reviewer;
    individualized regulated *advice* auto-escalates to `high` or is reframed to "consult a
    qualified local adviser."
  - Specifies the standard **"not professional advice" disclaimer** text and where it must appear.
  - States **product-neutrality** rules (no brand/bank/lender/processor/software recommendations, no
    affiliate/sponsor links) and **refusal** rules (no evasion of legal/tax obligations, no
    laundering/disguise guidance).
  - Merged before schema-001 is finalized; reviewed and signed off by a domain reviewer (≠ author).
- **mbt-schema-001** (depends on decide-000 + policy-003)
  - Schema covers title, slug, type(guide|template), topic, audience, readingLevel, language,
    jurisdiction{scope,codes}, riskTier, notAdvice{required,disclaimerId,statement}, productNeutral,
    body.sections, workedExamples[{syntheticData}], templateArtifacts[{file,format,license,isOriginal}],
    sources[{title,url,publisher,license,accessed,sourceVerified,note}], license, version,
    lastReviewed, reviewers.
  - `riskTier` is a **closed enum (low|medium|high)**; schema **auto-escalates to `medium`** any
    resource with `topic ∈ {registration,formalization}` or `jurisdiction.scope ≠ neutral`, and
    requires `notAdvice.required=true` + ≥ 1 recorded reviewer for those.
  - `templateArtifacts[].license` ∈ {CC0-1.0, CC-BY-4.0}; `sources[].license` constrained to the
    closed allow-list; non-PD sources require `sourceVerified:true`.
  - AJV validation runs in CI and fails on any invalid resource.
  - `pnpm build && pnpm test && pnpm lint` pass.
- **mbt-template-005**
  - Original template; the cash book computes simple totals transparently; worked example uses
    **synthetic** figures verified for arithmetic correctness.
  - Exported in **CSV + ODS + PDF**; CC0-1.0 on the template, CC-BY-4.0 on the accompanying guide.
  - Schema-valid; passes editorial review by someone other than the author; no brand/product content.

**Definition of Done (M0):** **named Maintainer/Owner in place** (hard gate; target 2026-07-12);
authoring + template formats decided; "not-advice/jurisdiction/neutrality" policy + rubric merged
**before** the schema; schema + style guide + policy merged and CI-enforced; repo scaffolding green;
one schema-valid, editorially reviewed low-risk reference resource published with CSV/ODS/PDF
exports. End-to-end authoring of a correct, neutral, machine-readable resource is proven.

---

## Milestone M1 — Seed core & partner outreach

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| mbt-guide-101 | Bookkeeping basics + separating personal/business money (jurisdiction-neutral) | writing | medium | low | document | schema-001, guide-002 | Ed |
| mbt-guide-102 | Pricing for profit: cost-based pricing + break-even (with worked examples) | writing | medium | low | document | schema-001, guide-002 | Ed |
| mbt-template-103 | Invoice + receipt templates (CSV+ODS+PDF) | writing | small | low | document | schema-001 | Ed |
| mbt-template-104 | Simple budget / cash-flow forecast + profit-calc template | writing | medium | low | document | guide-002 | Ed |
| mbt-guide-105 | Glossary + cross-link graph (terms ↔ guides ↔ templates) | data | medium | low | dataset | guide-101..104 | Maint |
| mbt-research-106 | Partner outreach packet + log first conversations (anchors first jurisdiction) | research | small | low | document | template-005 | Steward |

**Acceptance criteria — key tasks**

- **mbt-guide-101 (bookkeeping basics)**
  - Plain-language; teaches recording income/expenses and keeping personal vs business money
    separate, with a synthetic worked example tied to template-005/104.
  - Product-neutral (no bank/app recommendation); ≥ 2 authoritative citations; schema-valid.
- **mbt-guide-102 (pricing for profit)**
  - Explains cost-based pricing and break-even with a clear synthetic worked calculation; warns
    against under-pricing; no brand/marketplace content.
  - Numerically correct (reviewer re-checks the arithmetic); ≥ 2 authoritative citations.
- **mbt-research-106 (partner outreach — the real outcome path)**
  - A reusable outreach packet describing the toolkit, license split, "not advice" stance, and the
    adoption ask, plus the **first-jurisdiction** ask for M3.
  - ≥ 1 packet sent; ≥ 1 partner conversation logged with outcome/next step and candidate jurisdiction.
  - Honest status recorded; `verifiedNeed` flips to `true` only on written partner confirmation.

**Definition of Done (M1):** ≥ 12 jurisdiction-neutral core resources published and schema-valid
(guides + templates, all CSV/ODS/PDF where applicable); glossary + cross-link graph merged; partner
outreach started with ≥ 1 logged conversation and a candidate first jurisdiction identified.

---

## Gate G1 — Post-M1 go/no-go (partner check, blocks M2 site build)

Before any M2 site-build task (mbt-site-201+) starts, evaluate:

- **Go:** **≥ 1 partner is at least verbally committed** to adopting the toolkit → proceed to M2 as
  written; the SSG choice (mbt-spike-006) must already be decided, and the partner's jurisdiction is
  recorded as the M3 anchor.
- **No-go (no partner committed):** do **not** halt. Switch to the **fallback "delivered"
  definition** — ship the schema-valid core corpus + the versioned **downloadable pack** (data-203)
  as the delivered outcome, **defer the hosted site build** (site-201/202/204) until a partner
  lands, and keep mbt-research-106 (outreach) as the active critical-path task.

This keeps "delivered, not merged" honest when partner adoption — the true outcome — has not yet
landed.

---

## Milestone M2 — Static-site explorer & pack release

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| mbt-spike-006 | SSG selection spike (Astro/Eleventy/other): WCAG-AA, low-bandwidth/offline, print, determinism, deps — decide **before** site-201 | design-spec | small | low | document | — | Maint |
| mbt-site-201 | Static-site generator: render resources (accessible, low-bandwidth, print/offline) | code | large | low | pr | guide-101..105, spike-006, **Gate G1: Go** | Maint |
| mbt-site-202 | Browse: topic + jurisdiction filter + search + download/print UI | code | medium | low | pr | site-201, guide-105 | Maint |
| mbt-data-203 | Publish versioned pack (CC-BY guides + CC0 templates) + provenance manifest | data | small | low | dataset | site-201 | Maint |
| mbt-site-204 | Deploy live toolkit (static hosting) + canonical attribution + offline pack | code | small | low | pr | site-202 | Maint |

**Acceptance criteria — key tasks**

- **mbt-site-201**
  - Renders every schema-valid resource; build fails if any resource is invalid or missing a
    required disclaimer for a regulated topic.
  - Pages are low-bandwidth and **print/offline-friendly**; accessibility checks pass (keyboard nav,
    alt text, contrast — WCAG-AA target).
- **mbt-data-203**
  - Full corpus exported as a single versioned pack; **guides labeled CC-BY-4.0, templates CC0-1.0.**
  - Per-resource/source provenance + license included; attribution string published for the CC-BY part.

**Definition of Done (M2):** live, accessible, low-bandwidth, print/offline toolkit at a public URL;
topic + jurisdiction filtering and search work; first versioned pack published with provenance and
correct per-artifact licensing.

---

## Milestone M3 — Jurisdiction packs & regulated-topic hardening (medium-risk)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| mbt-guide-301 | Jurisdiction-pack authoring + local-expert review process doc | design-spec | small | medium | document | policy-003 | Dom, Maint |
| mbt-code-302 | CI rule: medium-risk ⇒ disclaimer + jurisdiction codes + recorded domain reviewer | code | small | medium | pr | schema-001, guide-301 | Maint |
| mbt-guide-303 | Registration basics — pilot jurisdiction pack (not advice) | writing | medium | medium | document | guide-301 | Dom, Ed |
| mbt-guide-304 | Tax-registration & record-keeping-for-tax basics — pilot jurisdiction (not advice) | writing | medium | medium | document | guide-301 | Dom, Ed |
| mbt-guide-305 | Business-structure overview (sole trader vs registered) — neutral core + pilot pack | writing | medium | medium | document | guide-301 | Dom, Ed |

**Acceptance criteria — key tasks**

- **mbt-code-302**
  - CI fails any `riskTier:"medium"` resource lacking the **not-advice disclaimer**, a non-empty
    `jurisdiction.codes`, or a recorded jurisdiction-competent reviewer.
  - CI fails any resource whose neutrality lint flags an unresolved brand/bank/processor/affiliate hit.
- **mbt-guide-303 (registration basics, medium-risk)**
  - Explains *generally* how registration works in the pilot jurisdiction, with an **"as-of" date**,
    a link to the **official government authority**, and the standard **"not professional advice"**
    disclaimer.
  - Does **not** tell an individual whether/how *they specifically* must register (no individualized
    advice); reviewed and signed off by a jurisdiction-competent domain reviewer (≠ author), recorded
    in `reviewers[]`.
  - Framing is "formalize when beneficial," never evasion; ≥ 1 official-authority citation.
- **mbt-guide-304 (tax-registration basics, medium-risk)**
  - Plain-language overview of tax-registration basics and what records to keep, with "as-of" date,
    official-authority link, and disclaimer; no tax-minimization/evasion content; domain-reviewed.

**Throughput / SLA assumption (M3).** Local-expert (domain) review is the bottleneck. Plan on a
committed reviewer clearing **≥ 2 resources/week within a 5-business-day SLA**; if capacity is short,
**throttle medium-risk authoring to reviewer throughput** rather than queuing unreviewed content.
Reviewer must be independent of the author and competent in the pilot jurisdiction.

**Definition of Done (M3):** jurisdiction-pack process + CI rule in place and enforced; ≥ 3
medium-risk resources shipped for the pilot jurisdiction (registration, tax-registration,
business-structure), each disclaimer-carrying, dated, official-source-linked, and locally
expert-reviewed; **no individualized-advice content shipped.**

---

## Milestone M4 — Breadth, localization & adoption

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| mbt-template-401 | Expansion batch: simple P&L, inventory log, savings/reinvestment planner (≥ 3) | writing | large | low | document | guide-002 | Ed |
| mbt-i18n-402 | Localization framework + translate the core pack into ≥ 1 partner language | code | large | low | translation | site-201, data-203 | Ed, Dom |
| mbt-research-403 | Confirm partner adoption + run beneficiary survey + collect use report | research | small | low | document | site-204, research-106 | Steward |
| mbt-maint-404 | Re-review cadence: refresh resources past lastReviewed (esp. jurisdiction packs vs law change) | maintenance | small | medium | document | guide-301..305 | Dom, Ed |

**Acceptance criteria — key tasks**

- **mbt-research-403 (adoption + outcomes — the real outcome)**
  - ≥ 1 support org confirms adoption in writing; a use report is collected (how used, beneficiary
    usefulness + behavior-change feedback).
  - Beneficiary survey run by the partner: ≥ 20 respondents over a rolling 90-day window,
    de-identified; ≥ 80% usefulness and ≥ 40% behavior-change targets reported honestly (met or not).
  - `verifiedNeed` updated to `true` on written confirmation; ≥ 1 external reuse documented.
- **mbt-i18n-402 (localization)**
  - Localization framework added; the jurisdiction-neutral core pack translated into ≥ 1
    partner-relevant language with reviewer sign-off; translated regulated content still carries the
    disclaimer and (for packs) domain review in-language where possible.
- **mbt-maint-404 (recency)**
  - Every jurisdiction pack re-checked against its official source; "as-of" dates refreshed or the
    pack flagged/withdrawn; cadence documented (e.g. annual + on-law-change).

**Definition of Done (M4):** ≥ 8 additional resources published; core pack translated into ≥ 1
language; ≥ 1 partner adoption confirmed with a use report; beneficiary survey run and results
reported; ≥ 1 documented external reuse; re-review cadence running.

---

## Backlog / future

| ID | Title | Type | Size | Risk | Deliverable | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| mbt-guide-501 | Additional jurisdiction packs (2nd, 3rd countries) | writing | large | medium | document | One expert-reviewed pilot at a time; needs a domain reviewer per jurisdiction |
| mbt-research-506 | Beneficiary survey instrument + outcome dashboard | research | small | low | document | **Prerequisite for the usefulness/behavior metrics**; designed for ≥ 20 respondents / 90-day window; literacy-appropriate + translated. Promote ahead of research-403 |
| mbt-a11y-502 | Pictographic / low-literacy variants of core guides | design-spec | medium | low | document | Links to `open-pictograms`; for very low literacy beneficiaries |
| mbt-audio-503 | Read-aloud audio for core guides | data | medium | low | dataset | Links to `read-aloud-audio`; offline playback |
| mbt-contrib-504 | External contribution + review-scaling model | design-spec | medium | low | document | Opens UGC review burden; keep author≠reviewer + domain gate |
| mbt-data-505 | Structured export / API over the resource corpus | code | medium | low | dataset | Only if downstream demand emerges |
| mbt-guide-507 | "When (and why) to formalize" decision-orientation guide (neutral, not advice) | writing | medium | medium | document | Must orient, not advise; pairs with M3 packs |

---

## Example task JSON

```json
{
  "id": "mbt-decide-000",
  "title": "Decide authoring + template formats and write the project framing (proposal stub)",
  "project": "microbusiness-toolkit",
  "type": "design-spec",
  "lane": "donated",
  "priority": "high",
  "domain": ["economic-empowerment", "financial-literacy", "small-business", "open-education", "poverty-alleviation"],
  "riskTier": "low",
  "urgent": false,
  "deliverable": "document",
  "tokenEstimate": "small",
  "status": "open",
  "context": "microbusiness-toolkit is an open library of plain-language guides (CC-BY-4.0) and fill-in templates (CC0-1.0) for informal and micro-scale entrepreneurs, covering bookkeeping, pricing, and registration/formalization basics. No proposal file exists yet, and the schema, validation tooling, and authoring workflow all depend on choices that must be made before any seed authoring: the authoring format and the template artifact formats. Content is product-neutral and explicitly 'not professional advice'; regulated, jurisdiction-specific topics are medium risk and need a separate jurisdiction-pack track.",
  "objective": "Lock the authoring format (structured JSON vs Markdown-with-front-matter) and the template artifact formats (CSV + OpenDocument + printable PDF), and write a short proposal stub recording scope, lane, the CC-BY-guides / CC0-templates license split, and the 'not advice' + product-neutrality stance, so schema and tooling work can begin against fixed decisions.",
  "acceptanceCriteria": [
    "Authoring format chosen and recorded with rationale; the schema/validation tooling will target that format.",
    "Template artifact formats locked to CSV + OpenDocument + printable PDF (no proprietary-only formats).",
    "License split recorded: guides CC-BY-4.0, templates CC0-1.0, code MIT.",
    "A proposal stub is written to governance/proposals/microbusiness-toolkit.md capturing scope, beneficiaries, lane, license split, the 'not professional advice' stance, product-neutrality, and the principles-core vs jurisdiction-pack split.",
    "Decisions D1-D6 from PLAN.md are reflected; this task blocks mbt-schema-001 and mbt-policy-003 finalization."
  ],
  "resources": [
    "C:\\code\\hee-lee-oss\\planning\\projects\\microbusiness-toolkit\\PLAN.md",
    "C:\\code\\hee-lee-oss\\packages\\schema\\src\\schemas.ts",
    "C:\\code\\hee-lee-oss\\docs\\good-deed-definition.md",
    "C:\\code\\hee-lee-oss\\CLAUDE.md"
  ],
  "output": "A merged document recording the authoring/template-format decisions and license split, plus a proposal stub at governance/proposals/microbusiness-toolkit.md, that unblocks the schema and policy tasks.",
  "requestor": "",
  "verifiedNeed": false,
  "outputLicense": "CC-BY-4.0"
}
```

---

## Appendix A — Improvements applied

The following 25 specific improvements were identified against the first draft and have been
**applied** in the PLAN.md and TASKS.md above (not merely proposed).

1. **Split the output license** into **CC-BY-4.0 guides / CC0-1.0 templates** (D1) so
   microentrepreneurs reuse fill-in templates with zero attribution burden — applied across PLAN
   Licensing, the schema's `templateArtifacts[].license` enum, and every task's `outputLicense`.
2. **Reclassified regulated topics as medium-risk** instead of accepting the ROADMAP's flat "low":
   the schema **auto-escalates** `registration`/`formalization`/non-neutral-jurisdiction resources
   to `medium`, with individualized advice escalating to `high` or being reframed.
3. **Made "not professional advice" enforceable data** (`notAdvice.required` + disclaimer block +
   CI presence check), not a footer — so it cannot be dropped on a regulated resource.
4. **Introduced the principles-core vs jurisdiction-pack split** (D3) to keep regulated content
   honest about where it applies, instead of pretending one guide fits every country.
5. **Added a product-neutrality gate** (D5): explicit non-goal, a CI neutrality lint flagging
   brand/bank/processor/affiliate terms, and a reviewer checklist item — directly serving "product-
   neutral" and the no-for-profit-benefit guardrail.
6. **Added a closed source-license allow-list** plus "non-PD source ⇒ `sourceVerified:true`,"
   recognizing that **government works are not public domain everywhere** — a real licensing trap.
7. **Mandated synthetic worked-example data** (D6) and a no-real-financial-data stance, closing a
   PII/privacy hole that bookkeeping content invites.
8. **Specified open, offline-first formats** (CSV + OpenDocument + printable PDF; D2) and low-
   bandwidth/print SSG targets, matching beneficiaries who are mobile-only or offline.
9. **Added jurisdiction-recency handling** ("as-of" dates + `lastReviewed` + a re-review cadence in
   M4/mbt-maint-404), since fees/thresholds/steps go stale — a high-likelihood risk now in the table.
10. **Added a behavior-change outcome metric** (started records / re-priced / began formalizing),
    not just "usefulness," tying success to real beneficiary action.
11. **Made the domain-reviewer role jurisdiction-specific** with a concrete competency standard
    (accountant/SBDC adviser/legal-aid worker) and a COI rule (author ≠ reviewer, even partner staff).
12. **Sequenced the policy/rubric as a hard predecessor of the schema** (mbt-policy-003 →
    mbt-schema-001), mirroring the exemplar's safety-guide-before-schema discipline.
13. **Added a partner go/no-go gate (G1)** with a concrete **fallback "delivered" definition**
    (corpus + downloadable pack) so no-partner does not block delivery — keeping "delivered, not
    merged" honest.
14. **Anchored the first jurisdiction to the first partner**, so M3's medium-risk track is grounded
    in a real beneficiary rather than an arbitrary country pick.
15. **Set `verifiedNeed=false` everywhere** and flagged Owner/Steward/Partner/Domain-reviewer as
    **TO BE SECURED**, with the Owner as a hard M0 exit gate and a target date.
16. **Added an explicit refusal stance** against evasion/laundering/disguise and reframed the tone to
    "formalize when beneficial," avoiding both harm-steering and stigmatizing informal operators.
17. **Added a domain-review SLA + throttle** for M3 (≥ 2/wk, ≤ 5 business days) so medium-risk work
    cannot queue unreviewed — the realistic bottleneck.
18. **Added a beneficiary-survey backlog item (mbt-research-506)** as an explicit prerequisite for
    the usefulness/behavior metrics, with sample size, window, and literacy/translation constraints.
19. **Added localization (mbt-i18n-402) and low-literacy/audio variants** (mbt-a11y-502/audio-503)
    to the plan, since target beneficiaries are multilingual and often low-literacy.
20. **Wrote a complete, schema-valid Example Task JSON** for the true first M0 task (mbt-decide-000),
    using the new domain array, license, honest `verifiedNeed:false`, and Windows-escaped paths.
21. **Tightened the data model** with `jurisdiction{scope,codes}`, `readingLevel`, `language`, and a
    `productNeutral` flag — fields the SSG/CI actually enforce.
22. **Added a no-financial-app / no-stored-ledger non-goal**, separating this from a SaaS bookkeeping
    product (which would change the risk/privacy posture entirely).
23. **Bounded it away from `benefits-navigator` territory** (no eligibility screening / loan-grant
    matchmaking), citing the high-risk sibling so scope creep is explicitly refused.
24. **Specified the proposal stub as a deliverable** of mbt-decide-000, acknowledging that no
    proposal file exists yet and giving the project a governance home.
25. **Added an arithmetic-correctness review** for templates/pricing (reviewer re-checks the math) —
    a small but real harm path if a pricing/budget template miscomputes.

---

## Review sign-off

**Reviewer:** senior staff engineer + TPM (drafting agent), self-review pass · **Date:** 2026-06-28

**Completeness check.** PLAN.md contains all 17 required H2 sections in order; TASKS.md contains the
mapping, five milestone sections (M0–M4) matching the roadmap, Gate G1, per-milestone task tables,
acceptance criteria for the key tasks, per-milestone Definitions of Done, a backlog, and a
schema-valid example Task JSON. Counts: **22 scheduled tasks** across M0–M4 (6+6+5+5, with the SSG
spike under M2) plus **7 backlog items**.

**Schema-correctness check (against `packages/schema/src/schemas.ts`).** The example Task JSON
includes every `required` field (id, title, project, type, lane, priority, domain, riskTier, urgent,
deliverable, tokenEstimate, status, context, objective, acceptanceCriteria, output, verifiedNeed);
all enum-constrained fields use valid values (`type:"design-spec"`, `lane:"donated"`,
`priority:"high"`, `riskTier:"low"`, `deliverable:"document"`, `tokenEstimate:"small"`,
`status:"open"`); `acceptanceCriteria` has ≥ 1 item; `output` is non-empty; lane is donated so no
`fundedBudgetUsd` is required; `outputLicense` is a real license. **Note:** the schema's
`deliverable` enum has no `guide`/`template` value, so authoring tasks use **`document`** (and
templates ship as documents); dataset/pack tasks use **`dataset`**; code/CI tasks use **`pr`**;
localization uses **`translation`** — all valid.

**Fixes applied during review.**
- Confirmed every authoring task maps to a valid `deliverable` enum value (`document`, not an
  invented `guide`/`template`).
- Ensured `verifiedNeed=false` is stated as the default for all tasks (no partner secured) and the
  example JSON reflects it.
- Aligned the example task's `outputLicense` (CC-BY-4.0, since mbt-decide-000 ships a document) with
  the per-type license rule, while keeping the CC0-1.0 rule explicit for template tasks.
- Verified Gate G1's fallback path is reflected in both the PLAN roadmap and the TASKS gate so the
  "no partner" case is handled identically in both docs.

**Open items requiring a human decision.** (1) Name the Owner/Maintainer before M0 exit (hard gate).
(2) Secure a partner and its anchor jurisdiction. (3) Confirm CC0-1.0 for templates suits the first
partner. (4) Recruit a jurisdiction-competent domain reviewer for the M3 pilot. None of these block
M0 authoring, but all gate later milestones and the Definition of Shipped.

**Verdict:** Plan is internally consistent, schema-valid, and honest about unsecured dependencies.
Ready for maintainer review.

---

## Generated task index

Auto-generated by the Hee-Lee Oss task-decomposition agent on 2026-06-29. All files are schema-valid
(validated against `packages/schema/dist/index.js`). Seed task `mbt-decide-000` was already present;
32 new task files were generated.

| File | ID | Title | Type | Deliverable | Risk | Priority |
| --- | --- | --- | --- | --- | --- | --- |
| mbt-decide-000.json | mbt-decide-000 | Decide authoring + template formats and write the project framing (proposal stub) | design-spec | document | low | high |
| mbt-schema-001.json | mbt-schema-001 | Define resource JSON Schema (+ AJV CI validation) | design-spec | pr | low | high |
| mbt-guide-002.json | mbt-guide-002 | Write editorial + plain-language style guide + reviewer checklist | design-spec | document | low | high |
| mbt-policy-003.json | mbt-policy-003 | Write "not-advice / jurisdiction / product-neutrality" policy + medium/high risk rubric | design-spec | document | medium | high |
| mbt-repo-004.json | mbt-repo-004 | Scaffold repo (TS/ESM/pnpm, lint, validate, CI) | code | pr | low | high |
| mbt-template-005.json | mbt-template-005 | Reference resource: simple income/expense cash book (CSV+ODS+PDF) + its guide | writing | document | low | high |
| mbt-spike-006.json | mbt-spike-006 | SSG selection spike (Astro/Eleventy/other): WCAG-AA, low-bandwidth/offline, print, determinism, deps | design-spec | document | low | medium |
| mbt-guide-101.json | mbt-guide-101 | Bookkeeping basics + separating personal/business money (jurisdiction-neutral) | writing | document | low | medium |
| mbt-guide-102.json | mbt-guide-102 | Pricing for profit: cost-based pricing + break-even (with worked examples) | writing | document | low | medium |
| mbt-template-103.json | mbt-template-103 | Invoice + receipt templates (CSV+ODS+PDF) | writing | document | low | medium |
| mbt-template-104.json | mbt-template-104 | Simple budget / cash-flow forecast + profit-calc template | writing | document | low | medium |
| mbt-guide-105.json | mbt-guide-105 | Glossary + cross-link graph (terms <-> guides <-> templates) | data | dataset | low | medium |
| mbt-research-106.json | mbt-research-106 | Partner outreach packet + log first conversations (anchors first jurisdiction) | research | document | low | medium |
| mbt-site-201.json | mbt-site-201 | Static-site generator: render resources (accessible, low-bandwidth, print/offline) | code | pr | low | medium |
| mbt-site-202.json | mbt-site-202 | Browse: topic + jurisdiction filter + search + download/print UI | code | pr | low | medium |
| mbt-data-203.json | mbt-data-203 | Publish versioned pack (CC-BY guides + CC0 templates) + provenance manifest | data | dataset | low | medium |
| mbt-site-204.json | mbt-site-204 | Deploy live toolkit (static hosting) + canonical attribution + offline pack | code | pr | low | medium |
| mbt-guide-301.json | mbt-guide-301 | Jurisdiction-pack authoring + local-expert review process doc | design-spec | document | medium | medium |
| mbt-code-302.json | mbt-code-302 | CI rule: medium-risk => disclaimer + jurisdiction codes + recorded domain reviewer | code | pr | medium | medium |
| mbt-guide-303.json | mbt-guide-303 | Registration basics — pilot jurisdiction pack (not advice) | writing | document | medium | medium |
| mbt-guide-304.json | mbt-guide-304 | Tax-registration & record-keeping-for-tax basics — pilot jurisdiction (not advice) | writing | document | medium | medium |
| mbt-guide-305.json | mbt-guide-305 | Business-structure overview (sole trader vs registered) — neutral core + pilot pack | writing | document | medium | medium |
| mbt-template-401.json | mbt-template-401 | Expansion batch: simple P&L, inventory log, savings/reinvestment planner (>= 3) | writing | document | low | low |
| mbt-i18n-402.json | mbt-i18n-402 | Localization framework + translate the core pack into >= 1 partner language | writing | translation | low | low |
| mbt-research-403.json | mbt-research-403 | Confirm partner adoption + run beneficiary survey + collect use report | research | document | low | medium |
| mbt-maint-404.json | mbt-maint-404 | Re-review cadence: refresh resources past lastReviewed (esp. jurisdiction packs vs law change) | maintenance | document | medium | low |
| mbt-guide-501.json | mbt-guide-501 | Additional jurisdiction packs (2nd, 3rd countries) | writing | document | medium | low |
| mbt-a11y-502.json | mbt-a11y-502 | Pictographic / low-literacy variants of core guides | design-spec | document | low | low |
| mbt-audio-503.json | mbt-audio-503 | Read-aloud audio for core guides | data | dataset | low | low |
| mbt-contrib-504.json | mbt-contrib-504 | External contribution + review-scaling model | design-spec | document | low | low |
| mbt-data-505.json | mbt-data-505 | Structured export / API over the resource corpus | code | dataset | low | low |
| mbt-research-506.json | mbt-research-506 | Beneficiary survey instrument + outcome dashboard | research | document | low | low |
| mbt-guide-507.json | mbt-guide-507 | "When (and why) to formalize" decision-orientation guide (neutral, not advice) | writing | document | medium | low |

**Totals:** 33 task files (1 seed + 32 generated). No fan-out dimensions applied (none explicitly
enumerated in TASKS.md). All tasks: lane=donated, status=open, verifiedNeed=false (no partner
secured). Fan-out note: mbt-guide-501 covers the concept of 2nd/3rd jurisdiction packs as a
single backlog item per TASKS.md; individual packs will be created as separate tasks when
jurisdictions are anchored by partner demand.
</content>
