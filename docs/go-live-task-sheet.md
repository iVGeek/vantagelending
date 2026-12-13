# Go-live task sheet — Vantage Lending website

## Live URL
https://vantagelending.onrender.com/

## Hosting
Static site on Render, connected to GitHub repo `iVGeek/vantagelending`, branch `main`.
Build command: `npm ci && npm run build` | Publish path: `dist` | Node 24.
Auto-deploys on every push to `main`. HTTPS handled by Render.

## Current state (as of Dec 2026)
- 38 pages + sitemap built and live
- Working name “SME Lending Platform” applied across header, footer and titles
- Previous placeholder contact details reused: `hello@smelending.co.uk`, phone `020 7000 0000`
- All rates, stats, case studies, legal wording and company details remain placeholders
- Forms are prototypes: visibly “not connected”, send nothing
- Investor gate is client-side only; needs server-side enforcement

---

## Tasks

### 1. Content & identity (client / solicitor)
| # | Task | Owner | Status | Notes |
|---|------|-------|--------|-------|
| 1.1 | Choose final trading name from shortlist | Client | Open | See `docs/client-update-proposal.md` shortlist |
| 1.2 | Replace legal entity name, company number, ICO, address | Client / solicitor | Open | Currently `[Company name] Ltd`, `XXXXXXXX`, `XXXXXXXX` |
| 1.3 | Confirm real rates, fees and statistics | Client / pricing | Open | All flagged `[PLACEHOLDER]` |
| 1.4 | Replace case-study figures with real or clearly illustrative data | Client | Open | Currently 8 placeholder cases |
| 1.5 | Supply solicitor-approved Terms, Privacy, Complaints, Cookies | Client solicitor | Open | Drafted as `[To be supplied by solicitors.]` |
| 1.6 | Supply product-by-product FCA/regulatory position | Client solicitor | Open | Required before investor promotion goes live |

### 2. Technical connections (developer)
| # | Task | Owner | Status | Notes |
|---|------|-------|--------|-------|
| 2.1 | Connect Apply form to CRM/email endpoint | Developer | Open | Needs client to pick tool |
| 2.2 | Connect Contact form to CRM/email endpoint | Developer | Open | Needs client to pick tool |
| 2.3 | Connect Investor Register form to CRM/email endpoint | Developer | Open | Needs client to pick tool |
| 2.4 | Add analytics tracking (GA4 / Plausible / etc.) | Developer | Open | Needs client to pick tool |
| 2.5 | Implement server-side enforcement of investor gate | Developer | Open | Current gate is client-side only |
| 2.6 | Add solicitor-approved investor-gate wording | Developer + solicitor | Open | Blocks investor promotion compliance |
| 2.7 | Custom domain setup in Render + DNS (if required) | Developer | Open | Only if client wants own domain |

### 3. Pre-launch checks
| # | Task | Owner | Status | Notes |
|---|------|-------|--------|-------|
| 3.1 | Full build passes on Render after each change | Developer | Done | Last build: 38 pages, no errors |
| 3.2 | Verify canonical URLs and sitemap point to correct domain | Developer | Done | `vantagelending.onrender.com` |
| 3.3 | Smoke-test calculators, glossary search, Apply wizard, investor gate | Developer | Done | Last smoke test passed |
| 3.4 | Final content review with client before announcing go-live | Client + developer | Open | After items 1.1–1.6 and 4.1–4.8 are settled |

### 4. Regulatory review (solicitor) — not legal advice
Items below need review by qualified counsel in the relevant jurisdictions. This checklist is administrative only; it does not constitute legal advice or a compliance sign-off.

| # | Task | Owner | Status | Notes |
|---|------|-------|--------|-------|
| 4.1 | UK law review — FCA perimeter, financial promotions, whether authorisation is required for the lending model | UK solicitor | Open | Business plan assumes no FCA authorisation because no client money is held — solicitor to confirm per product |
| 4.2 | UAE law review — onshore financial promotion and lending rules applicable to the site and model | UAE solicitor | Open | Required if the site targets or is accessible from UAE |
| 4.3 | DIFC Category 3a licence review — whether the model falls within or outside the licence, and what the licence requires of the website | DIFC solicitor | Open | Client specifically asked for this to be checked properly |
| 4.4 | Investor promotion rules — whether "private corporate investors only" copy and the investor gate are sufficient for each jurisdiction | Relevant solicitor | Open | Blocks public investor-facing promotion |
| 4.5 | Risk banner wording — current banner says investments are not FSCS-protected; confirm it meets each jurisdiction's requirements | Relevant solicitor | Open | Currently live but unconfirmed |
| 4.6 | Regulatory footer disclosure — currently `[Regulatory disclosure to be supplied by solicitors.]` | Relevant solicitor | Open | Placeholder must be replaced before go-live |
| 4.7 | Terms, Privacy, Complaints, Cookies — all currently `[To be supplied by solicitors.]` | Relevant solicitor | Open | Placeholder must be replaced before go-live |
| 4.8 | Product-by-product regulatory position — FCA/restricted/unregulated status per product | Relevant solicitor | Open | Required for About, Legal and product pages |
| 4.9 | **DIFC licence scope** — confirm what Category 3A actually authorises. DFSA PIB 1.3.3 defines 3A as Dealing in Investments as Agent or Operating an ATS. Lending is Category 2; arranging credit and crowdfunding are Category 4 | DIFC solicitor | Open — **blocking** | See `docs/regulatory-comparison.md` §3.3. If 3A does not cover the model, a licence variation is required before launch |
| 4.10 | **UAE mainland model fit** — CBUAE C 7/2020 only authorises the "pricing platform" model with third-party lenders; it has no provision for own-capital lending or funding lines | UAE solicitor | Open — **blocking** | See §3.2. If a UAE lending arm is planned, Finance Companies Regulation applies, not C 7/2020 |
| 4.11 | **ADGM option** — assess Operating a Private Financing Platform (FSMR s.73E) plus Providing Credit (Sch 1 Ch 7) as an alternative to DIFC | ADGM counsel | Open | See §3.4. Only regime with a permission built for this model |
| 4.12 | **Funding-model decision** — own capital vs third-party investors vs forward-flow. The regulatory answer differs for each, so the disclosure sentence cannot be drafted until this is fixed | Client + counsel | Open — **blocking** | See §3.1 UK table and §7 |
| 4.13 | Prescribed regulator disclosure wording — DFSA GEN 6.4.2 requires the exact phrase "Regulated by the DFSA" on websites; ADGM FSMR s.20 prohibits holding out as authorised | Relevant solicitor | Open | Replaces the footer placeholder |
| 4.14 | Website disclosure schedule — map site pages to ADGM COBS 18.5.1(a)–(l) and CBUAE C 7/2020 Appendix 3 | Relevant solicitor + developer | Open | Full list at `docs/regulatory-comparison.md` §4.2 |

---

## Blockers / open decisions
- **No CRM/email endpoint supplied** — forms cannot be wired until client chooses a tool.
- **No solicitor sign-off yet** — UK, UAE and DIFC regulatory review outstanding; regulatory wording and server-side gate wording outstanding.
- **DIFC licence scope unresolved (task 4.9)** — Category 3A appears not to authorise lending, arranging credit or crowdfunding. Confirm before any regulatory claim goes live.
- **Funding model undecided (task 4.12)** — own capital, third-party investors and wholesale funding lines each produce a different regulatory answer, so the disclosure wording cannot be drafted.
- **Dependency alerts** — 3 GitHub alerts (1 high, 1 moderate, 1 low). Upgrade attempted and reverted due to blocked native binding on local machine. See `docs/internal-dependency-notes.md`.

## Definition of done for go-live
- [ ] Final name applied across site
- [ ] Real company details replace placeholders
- [ ] Real rates and stats confirmed, placeholder labels removed
- [ ] Solicitor-approved legal/regulatory wording live (Terms, Privacy, Complaints, Cookies, footer disclosure)
- [ ] UK, UAE and DIFC regulatory review completed by qualified counsel
- [ ] DIFC licence scope confirmed (Category 3A vs 2 vs 4) and any variation granted
- [ ] Funding model fixed and the corresponding licence determined
- [ ] All forms connected to CRM/email endpoint and tested
- [ ] Analytics connected
- [ ] Investor gate enforced server-side with solicitor-approved wording
- [ ] Custom domain configured (if required)
- [ ] Final smoke test passed on Render
