# Website audit against the four regulatory regimes

**Status:** internal working analysis. Not legal advice.

**Prepared:** 13 December 2026
**Site audited:** `https://vantagelending.onrender.com` — 38 public HTML pages, built from
`src/data/client-site.mjs` and rendered by `src/components/ClientPage.astro`
**Method:** live fetch of the deployed site; grep of the built `dist/` output; source inspection of
`src/`. Every finding below is reproducible from the deployed HTML, not from an intention or a
placeholder note.

---

## 1. Verdict

The site is a **good draft and a non-compliant publication**. As an unindexed internal review build
it would be defensible. As a live, crawlable site it fails every one of the four regimes, and it
fails them for the same five reasons — which means the fixes are cheap, while the licence problem
behind them is not.

### Scorecard

Scored against each regime's own website requirements (pass = 1, partial = 0.5, fail = 0).

| Regime | Checks | Pass | Partial | Fail | Coverage | Score | Band |
|---|---|---|---|---|---|---|---|
| **UK** (FSMA s.21, COBS 4, CONC 3, PS19/14, DISP, UK GDPR/PECR) | 13 | 3 | 1 | 9 | 27% | **2.7 / 10** | Red |
| **UAE mainland** (CBUAE C 7/2020 Appendix 3, 18 items + risk warnings) | 22 | 6 | 5 | 11 | 39% | **3.9 / 10** | Red |
| **DIFC** (DFSA GEN 3, GEN 6.4) | 10 | 1 | 3 | 6 | 25% | **2.5 / 10** | Red |
| **ADGM** (FSMR s.18/s.20, COBS 18.3–18.7) | 14 | 2 | 3 | 9 | 25% | **2.5 / 10** | Red |

The UAE mainland figure looks the least bad only because generic UK lending copy happens to
satisfy some Appendix 3 items. That is an accident, not a design: the LCA regime does not authorise
this business model at all (see `regulatory-uae.md` §2.1), so a high score against a checklist that
does not apply is worthless.

---

## 2. Five failures that are true in all four regimes

### 2.1 The site is public, crawlable, unrestricted and unqualified

| Test | Result |
|---|---|
| `robots.txt` | `User-agent: *` / `Allow: /` |
| `<meta name="robots">` | absent on every page |
| `X-Robots-Tag` header | absent |
| `sitemap-index.xml` | published and reachable |
| Pages carrying `noindex` | **0 of 38** |
| Geographic or audience restriction | none — no statement that the site is directed only at UK users |

Every regime asks whether the communication is directed at, or capable of affecting, the relevant
territory. The site does nothing to answer that question, which means it is left open — and open is
the answer a regulator will not accept from a firm that says its audience is UK businesses and
corporate investors only.

### 2.2 Identity is placeholder on all 38 pages

Every page footer carries:

> **SME Lending Platform** is the current working name for a pre-launch lending platform. Legal
> entity, company number and ICO are placeholders (company no. **XXXXXXXX**, ICO **XXXXXXXX**).
> … [Regulatory disclosure to be supplied by solicitors.]

Verified on the live site: `XXXXXXXX` appears twice and the string `solicitor` at least once on
**all 38 pages**.

This fails:

- **UK** — Companies Act 2006 s.1200 / E-Commerce Regulations 2002 reg. 6 (company name, number,
  registered office, email) and FSMA s.21 in the sense that the communicator must be identifiable.
- **DIFC** — GEN 3.5.1 requires the promotion to state the person's **name, address and regulatory
  status**; GEN 6.4.2 requires the exact words "Regulated by the DFSA" on websites.
- **ADGM** — FSMR s.20 prohibits conduct reasonably likely to be understood as indicating
  authorisation; a placeholder that reads as "pending" does not cure an unqualified promotion.
- **UAE mainland** — Appendix 3 requires the operator's identity and licence position to be
  prominent.

The `[Regulatory disclosure to be supplied by solicitors.]` bracket is the worst of these: it is a
visible, public admission that the site is being published without legal sign-off. That sentence
alone is enough for a complainant to build a file.

### 2.3 The investor gate does not exist

This is the finding that matters most operationally, because the whole investor side is marketed as
"gated".

The gate is `<div data-gated-inner hidden>` — a CSS/JS `hidden` attribute toggled by
`initGates()` in `src/scripts/client-app.js` (lines 155–174), with the acceptance stored in
`sessionStorage`.

Verified on the live URL `https://vantagelending.onrender.com/invest/deals/`:

- `data-gated-inner hidden` is present in the served HTML;
- **the target return table is in that HTML** — `up to 8.5% p.a. equivalent`, `up to 11% p.a.`,
  `up to 9.5% p.a.`, `up to 12% p.a.` are all retrievable without confirming anything;
- no server-side check, no cookie, no record of who confirmed what.

Consequences:

- **UK** — PS19/14's appropriateness assessment must actually be carried out, and an FCA paper says
  a tick box is not sufficient. A `hidden` div is not a tick box; it is not even that.
- **DIFC** — GEN 3.4.1(4) professional-client exemption depends on the promotion being **directed
  exclusively at Professional Clients**. A promotion whose figures sit in a public HTML file is not
  directed exclusively at anyone.
- **ADGM** — COBS 18.3.1 requires a **written or electronic acknowledgement** obtained *before*
  access. `sessionStorage` is not an acknowledgement; nothing is retained.
- **UAE** — Appendix 3 and Article 8 require lender classification and suitability documentation.
  None exists.

It also creates a misleading impression in the other direction: a reader who sees a gate reasonably
believes access is controlled. That is a GEN 6.4.1 / FSMR s.20 style representation about the
operator's controls, and it is false.

### 2.4 "Not a live offer" is the site's main regulatory defence, and it is expressly ineffective

The investor pages lean on:

> **Not a live offer.** This investment route is not yet open. We do not hold client money. Capital
> is at risk and returns are illustrative.
> Not a live investment or checkout. The site captures interest only.
> Not authorised to hold client money.

- **DIFC** — GEN 3.2.1 Guidance 4: "A disclaimer stating that a communication is not a Financial
  Promotion would not, on its own, prevent a communication from being a Financial Promotion."
- **ADGM** — FSMR s.18(1) turns on the invitation or inducement. Calling it "not a live offer" does
  not stop it being one; the page still invites capital.
- **UK** — s.21 has no "not a live offer" carve-out. The exemptions are authorisation, approval, or
  an FPO 2005 exclusion, none of which is a disclaimer.
- **UAE** — Appendix 3 disclosures are mandatory on promotional material regardless of live status.

There is a second, subtler problem. "Not authorised to hold client money" is a statement about
client money only. A reader can reasonably infer that the firm is authorised for everything else.
On a site with no positive statement of status, that inference is the misrepresentation.

### 2.5 The site publishes specific prices it cannot stand behind

Published decimals: `0.64%`, `0.69%`, `0.74%`, `0.79%`, `0.89%` per month on bridging;
`1.2%` and `1.5%` per 30 days on unsecured; `8.5%`, `9.5%`, `11%`, `12%` p.a. on the investor side.
Worked examples with monthly interest figures to the pound (`£5,865`, `£10,235`).

The footer calls these placeholders. The **meta description** does not:

> Published rates, live calculators and direct SME lending, funded by private corporate investors.

That is the string that appears in a search result and a social preview — no "placeholder", no
"indicative", no "pre-launch". Under COBS 4 / CONC 3 (fair, clear and not misleading), CPRs 2008
(misleading actions), DFSA GEN 3.5.1 and ADGM COBS 3, precision is a representation of accuracy.
`0.69%` is not a placeholder; it is a number someone will hold you to.

### 2.6 Technical finding: 23 of 38 pages have no `<h1>`

`head()` in `src/data/client-site.mjs` line 108 emits `<h2>` for the page title, so 23 pages render
with zero `<h1>` elements. This is a WCAG 2.2 AA failure (1.3.1, 2.4.6) and an SEO defect. It is
not a regulatory breach in itself, but accessibility is part of the FCA's consumer-understanding
expectation and it is trivially fixable.

---

## 3. Regime by regime

### 3.1 UK — the site is an unauthorised financial promotion

| Check | Result | Evidence |
|---|---|---|
| s.21 authorisation or s.21 approval for the promotion | **Fail** | No authorisation held; no approver named; content is not approved |
| Fair, clear and not misleading | Partial | Placeholder badges exist in-page; meta descriptions omit them |
| Firm name, company number, registered office | **Fail** | `XXXXXXXX`; address is "London, UK (placeholder office address)" |
| FCA status / firm reference | **Fail** | `[Regulatory disclosure to be supplied by solicitors.]` |
| Investment risk warning | Pass | "Capital is at risk", "You can lose all of your capital" |
| "Not FSCS protected" | Pass | Legal page, explicit |
| Complaints procedure and FOS | **Fail** | `[To be supplied by solicitors.]` |
| Privacy notice (UK GDPR Art 13) | **Fail** | `[To be supplied by solicitors]` |
| Cookie / device storage notice (PECR) | **Fail** | `sessionStorage` used; cookies page is a placeholder |
| Rate and fee accuracy | **Fail** | Fabricated decimals, no representative example |
| Appropriateness assessment (if Art 36H) | **Fail** | None; gate is a hidden div |
| Wind-down disclosure (PS19/14) | **Fail** | Absent |
| Balanced projection | Pass | Return calculator includes a capital-loss slider — genuinely good |

**Fatal issue:** an unapproved financial promotion, publicly published, by an unauthorised person.
FSMA s.21(1) is a criminal offence under s.23, carrying up to two years' imprisonment and an
unlimited fine. That the firm intends to become authorised is not a defence; the offence is complete
on communication.

**Aggravating:** the homepage hero carries a "Corporate investors" button, and the homepage investor
card invites capital ("We take capital from private corporate investors only"). The investor
promotion is not tucked away on a sub-page; it is in the first screen.

**What the site gets right, and it matters:** there is **no claim of FCA authorisation anywhere on
the rendered site**. That avoids the separate, more serious false-claims exposure (FSMA s.24 /
s.333). The claim exists only in dead code — `src/data/site.mjs` `footerNote` says the firm "is
authorised and regulated by the Financial Conduct Authority as a consumer credit firm under FCA
reference XXXXXX", and `src/components/EligibilityGate.astro` says "Without FCA authorisation we
cannot promote…". Neither is rendered (only `Footer`, `Header` and `ClientPage` are imported by any
page). **Both must be deleted, not left lying in the tree** — one careless re-import and the site
commits an offence.

### 3.2 UAE mainland — out of scope today, indefensible if in scope

The site has no UAE nexus: no AED pricing, no UAE address, no Arabic, `lang="en-GB"`,
`schema.org areaServed: GB`, a UK phone number and a `.co.uk` email. That is the site's best
defence, and it is accidental rather than designed.

| Check | Result | Evidence |
|---|---|---|
| Scope test satisfied (incorporated/hosted in UAE, UAE address, UAE-resident clients) | Not on the face of the site | But no statement excluding UAE users either |
| Borrower is a UAE-registered company | **Fail** | Site lends to UK companies, LLPs and property investors |
| Operator is a licensed CFP | **Fail** | No CBUAE licence |
| Pricing-platform model only | **Fail** | Site describes own-capital and forward-flow funding |
| Appendix 3 item 1 — how the CFP functions | Partial | Products described; intermediary function not |
| Item 2 — remuneration and fees | Partial | Rates published; no fee schedule |
| Item 3 — conflicts of interest | **Fail** | Absent |
| Item 4 — borrower eligibility | Pass | Eligibility page is strong |
| Item 5 — min/max loan amounts | Pass | Per-product ranges published |
| Item 6 — security and enforcement limits | Partial | "First legal charge" stated; enforcement not |
| Item 7 — lender eligibility | Pass | `invest/eligibility` |
| Item 8 — lender limits incl. 12-month | **Fail** | Absent |
| Item 9 — cooling-off | **Fail** | Absent |
| Item 10 — target not met | **Fail** | Absent |
| Item 11 — material change in borrower circumstances | **Fail** | Absent |
| Item 12 — default handling | **Fail** | Absent |
| Item 13 — governing law | **Fail** | Absent |
| Item 14 — client money safeguards | Partial | "We do not hold client money" asserted |
| Item 15 — loan transfer facility | **Fail** | Absent |
| Item 16 — AML measures | **Fail** | Absent |
| Item 17 — IT and data security | **Fail** | Absent |
| Item 18 — contingency portfolio administration | **Fail** | Absent |
| "Lenders are not depositors / no compensation scheme" | Pass | Legal page risk note covers FSCS |
| "You may lose all your money" | Pass | Present on investor pages |

**Fatal issue if in scope:** the site is not describable as a CFP on any reading, and it lacks 11 of
the 18 mandatory disclosures. The remedy is not editing copy; it is either a Finance Companies
licence (C 3/2023) or a decision not to lend to UAE-resident borrowers.

**Cheapest real mitigation:** add an explicit audience statement — "This site is directed at
businesses and investors in the United Kingdom. It is not directed at persons in the UAE, the DIFC
or ADGM." That single sentence does more for the UAE and DIFC positions than any other edit
available.

### 3.3 DIFC — the site markets an activity the licence does not cover

This is the sharpest regime-specific failure, because the client actually holds a DIFC licence and
the site describes business outside it.

| Check | Result | Evidence |
|---|---|---|
| Promotion made by an Authorised Person (GEN 3.4.1(1)) | **Fail** | The licence is Category 3A; lending and crowdfunding are Categories 2 and 4 |
| Clear, fair and not misleading (GEN 3.5.1) | Partial | Good risk copy; unqualified meta descriptions |
| Name, address and regulatory status in the promotion (GEN 3.5.1) | **Fail** | Placeholder; address is a placeholder |
| Exact wording "Regulated by the DFSA" (GEN 6.4.2) | **Fail** | Absent |
| DFSA logo permission (GEN 6.4.2(4)) | Pass | No logo used |
| Statement that the promotion is for Professional Clients only | **Fail** | Absent |
| Past-performance balance and warning | Partial | "Illustrative projections" used; no prescribed warning |
| Reliance on a disclaimer | **Fail** | Relies on "not a live offer" — expressly ineffective (GEN 3.2.1 G4) |
| No misrepresentation of status (GEN 6.4.1) | **Fail** | "Not authorised to hold client money" implies other authorisation |
| Approval and record of promotions (GEN 3.6) | **Fail** | No approval process, no records |

**Fatal issue:** if the DIFC entity is authorised in Category 3A, then a DIFC-licensed firm is
publishing a promotion for an activity it cannot carry on. That is simultaneously a GEN 3.4.1
financial-promotion breach, a GEN 6.4.1 status misrepresentation, and a breach of the DFSA general
prohibition. A 3A licence makes the DIFC position **worse**, not better, than having no DIFC licence
at all — because the firm now has a regulator to answer to.

### 3.4 ADGM — the best-regulated fit, and the site still fails it

ADGM is the only regime with a permission written for this business, and the site still misses most
of what that permission requires.

| Check | Result | Evidence |
|---|---|---|
| FSMR s.18 authorisation or exemption for the communication | **Fail** | No FSRA authorisation, no approver, no Schedule 2 exemption claimed |
| FSMR s.20 — no holding out as authorised | Pass | No claim made (narrowly) |
| COBS 18.5.1(a) risk statement | Pass | Present and honest |
| COBS 18.5.1(b) statement that the operator does not provide credit or investment advice | Partial | Footer says "Nothing on this site is financial advice"; no operator-level statement |
| COBS 18.5.1(c) remuneration model and fees | Partial | Product pricing; not the platform's own remuneration |
| COBS 18.5.1(d) conflicts of interest | **Fail** | Absent |
| COBS 18.5.1(e) eligible custodian | Partial | Correctly N/A if no client money — but unverified |
| COBS 18.5.1(f) wind-down arrangements | **Fail** | Absent |
| COBS 18.5.1(g)–(i) proposal details, acceptance criteria, due diligence methodology | **Fail** | Absent |
| COBS 18.5.1(j) intermediary body corporate governance | **Fail** | Absent |
| COBS 18.5.1(k) exit facility | **Fail** | Absent |
| COBS 18.3.1 risk acknowledgement before access, retained | **Fail** | Hidden div only |
| COBS 18.3.2(c) proposal qualifies as an Exempt Offer | **Fail** | No proposals live, no exemption analysis |
| COBS 18.7 six-year records | **Fail** | Nothing retained |

**Fatal issue:** FSMR s.21. An agreement entered into in the course of carrying on a Regulated
Activity in contravention of the General Prohibition is **unenforceable**, and the other party may
recover money paid plus compensation. A lender that writes business through an unlicensed ADGM
platform cannot enforce its loan agreements. That is a balance-sheet risk, not a marketing one.

---

## 4. What the site does well

Worth stating plainly, because it is why the remediation is mostly mechanical:

1. **No invented regulatory status.** Nothing claims FCA, DFSA or FSRA authorisation. The site says
   the opposite, repeatedly.
2. **Risk language is unusually good.** "Capital at risk", "you can lose all of your capital",
   "returns are illustrative projections, not commitments", "not FSCS protected" — all present, in
   plain English.
3. **The return calculator has a capital-loss slider.** Most platforms model upside only. This one
   asks "what if loans go wrong" and lets the user set a loss percentage. That is the single most
   defensible feature on the site.
4. **Placeholder badges are visible.** `£500m+ LENT` carries a `PLACEHOLDER` chip; case studies are
   headed "Illustrative placeholder cases while real ones are collected."
5. **The exclusions page is genuinely good.** "What we don't lend on" is the kind of disclosure that
   reduces, not creates, regulatory risk.
6. **No dark patterns.** No countdown timers, no fake scarcity, no pre-ticked consent, no
   "12 people viewing this deal now".
7. **Semantically clean markup**, single-purpose pages, real URLs, working sitemap.

## 5. Ranked remediation

### Tier 1 — do this week, before the site is shown to anyone

| # | Action | Why | Effort |
|---|---|---|---|
| 1 | Add `noindex, nofollow` and remove the site from `robots Allow: /` until counsel signs off | Stops the site being crawled and cached while it is non-compliant | 10 min |
| 2 | Add the audience statement to every page: directed at UK businesses and investors; not directed at persons in the UAE, DIFC or ADGM | Cuts the UAE, DIFC and ADGM exposure more than any other single edit | 15 min |
| 3 | Remove the investor return table from served HTML; put it behind a server-checked route or remove it | Kills the "gated but not gated" finding | 1 hr |
| 4 | Delete the "Corporate investors" CTA from the homepage hero | Removes the investor promotion from the first screen | 5 min |
| 5 | Delete `footerNote` from `src/data/site.mjs` and delete `EligibilityGate.astro` | Removes a latent false-claims-of-authorisation offence from the tree | 10 min |
| 6 | Replace `[Regulatory disclosure to be supplied by solicitors.]` with a positive, accurate statement of what the firm is and is not | A public "awaiting legal sign-off" note is a gift to a complainant | 1 hr, counsel-approved |

### Tier 2 — before any promotion, once the model is fixed

| # | Action | Driven by |
|---|---|---|
| 7 | Entity identity: legal name, company number, registered office, ICO, contact address | UK Companies Act / E-Commerce Regs; DFSA GEN 3.5.1 |
| 8 | Complaints procedure, FOS reference, response times | FCA DISP |
| 9 | Privacy notice and PECR cookie notice covering `sessionStorage` | UK GDPR / PECR |
| 10 | Conflicts of interest disclosure | ADGM COBS 18.5.1(d); C 7/2020 App 3 |
| 11 | Wind-down / contingency arrangements | ADGM COBS 18.5.1(f); PS19/14 |
| 12 | Due diligence methodology and its limits | ADGM COBS 18.5.1(h)–(i) |
| 13 | Statement that the operator does not give credit or investment advice | ADGM COBS 18.5.1(b); C 7/2020 |
| 14 | Remove specific decimals or add representative examples and fee schedules | COBS 4 / CONC 3 / CPRs |
| 15 | Fix the 23 missing `<h1>`s | WCAG 2.2 AA |

### Tier 3 — cannot be fixed by editing the site

1. The funding model (own capital vs corporate investors vs forward-flow) — task 4.12, blocking.
2. The DIFC licence category — task 4.9, blocking.
3. Authorisation or an approved promotion route in whichever regime is chosen — task 4.11.
4. Server-side investor gating with retained evidence — needs a host, not a static build.

---

## 6. One-line answer

**The website is a 2.5–3.9 out of 10 against each of the four regimes, scoring highest where it is
least relevant (UAE mainland, whose regime does not authorise the business) and lowest where it is
most relevant (DIFC, where the licence held does not cover the activity advertised).** The
presentation is genuinely good; the compliance is cosmetic. Nothing on the site is a lie, but
nothing on it is authorised either — and it is published, crawlable and indexed-ready on all 38
pages.

---

---

## 8. Remediation applied — 13 December 2026

The internal, no-permission-needed half of Tier 0 is now in the build. Verified on the built output:
38 of 38 pages carry `noindex`; 38 of 38 pages now have exactly one `<h1>`; zero pages carry a
false FCA claim.

| Change | Where | Effect |
|---|---|---|
| `noindex, nofollow` on every page | `src/layouts/Base.astro` | Site no longer crawlable; Google cannot cache the placeholder rates |
| `Disallow: /` | `public/robots.txt` | Sitemap no longer advertised |
| 23 missing `<h1>`s fixed | `client-site.mjs` — `head()` now emits `<h1>`, new `sect()` emits `<h2>` for homepage section headers | WCAG 2.2 AA 1.3.1 / 2.4.6 |
| Meta descriptions qualified | 10 page files | A search result can no longer read "Published rates… funded by private corporate investors" without the pre-launch caveat |
| Schema `FinancialService` → `Organization` | `Base.astro` | No longer asserts a financial-service entity type to search engines; adds `disambiguatingDescription` |
| Audience statement | `Footer.astro` | Documented exclusion of UAE, DIFC and ADGM persons — the single highest-leverage change for territorial scope |
| 5 files deleted | `data/site.mjs`, `data/faqs.mjs`, `data/products.mjs`, `components/ApplyForm.astro`, `components/EligibilityGate.astro` | Removes the "is authorised and regulated by the FCA under reference XXXXXX" claim, the "under our FCA permissions" claim, and the superseded retail HNW self-certification gate |

**Not applied, because they change the product rather than correct a defect:** removing
`Invest` / `Rates` / `Apply` from the header, and replacing the `/invest/*` pages with a holding
notice. Both are one commit away and both are needed before the site is promoted.

**Second batch — applied on the same day.** The non-promotional cut is now live in the build:

| Change | Where | Verified |
|---|---|---|
| `Invest`, `Rates`, `Apply` removed from header nav; `Contact` added | `components/Header.astro` | nav reads Borrow · Learn · Company · Contact |
| `Invest` footer column and `Rates and fees` link removed | `components/Footer.astro` | footer columns: Borrow · Learn · Company |
| "Corporate investors" hero button removed | `client-site.mjs` — `investorHeroBtn()` | hero has one button: "I need finance" |
| Homepage investor card removed | `client-site.mjs` — `investorCard()` | "Fund a diversified book of business loans" no longer rendered |
| All 7 `/invest/*` routes render a holding notice | `client-site.mjs` — `pages.investHolding()` + `renderPage()` guard | 7 of 7 pages; **0 target-return figures**; **0 gate divs** |
| `PRELAUNCH` flag | `client-site.mjs` | one constant restores the full investor journey |

The gate, the return table, the funding-progress bar and the professional-client self-certification
no longer exist in the served HTML of any page.

**What remains promotional, deliberately:** the borrower product pages and `/rates/` still publish
indicative rates. That is a lower-risk position than the investor side, because own-account
business-to-business lending is not a controlled activity for FSMA s.21 — the investor routes were
the promotions that needed authorisation, and they are gone. The residual exposure is the
**precision** of the published rates (`0.64%`, `0.69%`, `0.89%`), which reads as a quote rather than
an illustration. Softening those to ranges is a separate, optional edit.

**Scorecard unchanged in substance.** `noindex` reduces discoverability, not the legal character of
the communication: the site is still a promotion to anyone with the URL. The scores move only when
the site either stops inviting (Tier 0 remainder) or becomes licensed (Tier 2).

## 9. Related documents

- [`regulatory-uk.md`](./regulatory-uk.md) — UK source analysis
- [`regulatory-uae.md`](./regulatory-uae.md) — UAE, DIFC and ADGM source analysis
- [`regulatory-comparison.md`](./regulatory-comparison.md) — index and three cross-cutting findings
- [`go-live-task-sheet.md`](./go-live-task-sheet.md) — tasks 4.9 and 4.12 are the two blockers
