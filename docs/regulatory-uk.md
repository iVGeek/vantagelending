# UK regulatory analysis

**Status:** internal working analysis. Not legal advice. Sign-off must come from a UK solicitor
regulated by the SRA (or equivalent), and from an FCA-authorised firm if s.21 approval is relied on.

**Prepared:** 13 December 2026
**Business assessed:** a website that lends to UK companies, LLPs, partnerships and property
investors for business/investment purposes, funded by the operator's own capital and by "private
corporate investors" through forward-flow and funding lines. The investor page captures interest
but is stated not to be a live offer. The site states "we do not hold client money".

**Primary sources read for this note** (rule text, not summaries):

| Ref | Source |
|---|---|
| UK-1 | FSMA 2000, s.21 (restriction on financial promotion) — legislation.gov.uk |
| UK-2 | FSMA 2000 (Regulated Activities) Order 2001, Article 36H (operating an electronic system in relation to lending) — legislation.gov.uk, with amendments to 2026 |
| UK-3 | FCA PS19/14, *Loan-based ('peer-to-peer') and investment-based crowdfunding platforms: feedback to CP18/20 and final rules* — in force 9 December 2019 |
| UK-4 | FCA financial promotions guidance (firm-facing) |

---

## 1. The perimeter question comes first

The website describes a single business. Legally it is at least three different things, and each
one has a different permission requirement. Nothing on the site can be reviewed sensibly until the
client says which of these it actually is.

| # | Characterisation | Statutory basis | Regulated? |
|---|---|---|---|
| A | **Own-account lending.** The operator lends its own capital to companies, LLPs, partnerships and property investors | Not a specified activity in the RAO | Generally **not** a regulated activity under FSMA. Consumer credit regulation may bite depending on the borrower and the agreement — see §5 |
| B | **Loan-based P2P platform.** The operator runs an electronic system that brings third-party lenders and borrowers together | **RAO Article 36H** | **Yes** — specified activity; requires Part 4A permission |
| C | **Sale of loan notes / debentures to investors.** The investor "interest" route is an issue of non-readily realisable securities | RAO dealing in investments as principal (Art 14) / arranging deals (Art 25) | Investment is a specified investment; selling or arranging it is regulated absent an exclusion |
| D | **Wholesale funding / forward flow.** The operator on-lends against committed lines from funds, family offices or corporates | Not a specified activity | Largely **unregulated** under FSMA, subject to the lender's own position and to the promotion rules |

The site currently straddles A, B, C and D at once. In particular it claims both "our own capital"
and "private corporate investors", which is A and C operating together — the configuration that
most UK platforms get wrong, because A is unregulated while C is not.

### 1.1 Article 36H is narrower than it looks

Article 36H(1) catches operating an electronic system that enables the operator to facilitate
persons "B" and "C" becoming **the lender and borrower** under an article 36H agreement. But the
conditions in (2), (2A) and (2C) must all be met:

- **36H(2)** — the system must be capable of *determining which agreements should be made available
  to each of B and C*, whether by general instructions or otherwise;
- **36H(2A)** — A (or X acting under arrangement with or at the direction of A) must undertake to
  **receive payments of interest or capital from the borrower and make payments to the lender**;
- **36H(2C)** — A (or X) must undertake to **take steps to procure payment of the debt**, or
  **exercise or enforce rights under the agreement on behalf of the lender**.

Two consequences matter here:

1. **A pure introducer is not caught.** If the platform only introduces lenders to borrowers, does
   not determine allocation and does not undertake the payment flow, Article 36H does not apply.
2. **An own-capital lender is not caught.** Article 36H requires two distinct persons, B and C,
   becoming the lender and borrower. Where the operator is itself the lender, there is no B/C pair
   and no article 36H agreement. The activity is A in the table above.

The FCA acknowledges the boundary in PS19/14 itself: in some cases "the loans facilitated by
platforms may not meet the definition of an 'article 36H agreement' (for example, certain types of
business-to-business loans)" — paragraph 2.x of the wind-down discussion. So a B2B book can sit
outside the P2P regime while still being lent against third-party money.

---

## 2. The website is a financial promotion — under every route

This is true regardless of which of A–D above is chosen, because the trigger is the communication,
not the product.

**FSMA 2000 s.21(1):**

> A person ("A") must not, in the course of business, communicate an invitation or inducement to
> engage in investment activity.

And s.21(8): "engaging in investment activity" means entering or offering to enter into an
agreement the making or performance of which by either party constitutes a **controlled activity**,
or exercising rights conferred by a controlled investment.

### 2.1 Who may communicate it

s.21(2) allows only:

- (a) an **authorised person**; or
- (b) content **approved** for the purposes of s.21 by an authorised person.

s.21(2A), as amended, restricts who can give that approval: it must be permitted under **s.55NA**
(approval with FCA permission) or fall within an exemption under regulations made under **s.55NB**.
In other words, the old "s.21 approver of last resort" market is now regulated — a firm cannot
approve promotions as a sideline without FCA permission to do so.

### 2.2 What "financial promotion" covers on this site

Every page that invites or induces is caught, not just the investor page:

| Site element | Caught? | Why |
|---|---|---|
| Product pages describing business loans and rates | **Yes** | Inducement to enter a credit agreement, where the credit is a controlled activity in context |
| "Apply" / "Get a quote" CTAs | **Yes** | The clearest form of inducement |
| Investor page and interest form | **Yes** | Inducement to acquire a specified investment |
| Case studies and borrower outcomes | **Yes** | Implicit inducement; also engages the fair/clear/not-misleading duty |
| Pricing table with placeholder rates | **Yes** | Rates are the core inducement; unverified rates are a misleading-promotion risk |
| Blog/guide content describing products neutrally | Usually no | But becomes caught if it links to a CTA |

### 2.3 The overseas point

s.21(3): where a communication originates **outside the UK**, s.21(1) applies **only if the
communication is capable of having an effect in the UK**. A .co.uk site, a UK phone number, UK
borrowers and UK property are all capable of having an effect in the UK. So hosting the site from
a UAE entity does not remove it from s.21. This is the single most commonly misunderstood point on
cross-border lending sites.

---

## 3. PS19/14, if the Article 36H route is taken

PS19/14 applies to P2P platforms and came into force on **9 December 2019**. Its stated aims, from
the paper itself:

> Strengthening rules on plans for the wind-down of P2P platforms. Applying marketing restrictions
> to P2P platforms, designed to protect new or less-experienced investors. Introducing a
> requirement that an appropriateness assessment (to assess an investor's knowledge and experience)
> is carried out. Setting out the minimum information that P2P platforms need to provide to
> investors.

| Obligation | Where it lands | Website consequence |
|---|---|---|
| Governance, systems and controls, including the SM&CR extension to P2P firms from 9 Dec 2019 | SYSC | Not a website item, but a precondition to going live |
| **Wind-down plan** — including that arrangements are not biased toward any particular customer or loan type | SYSC 4.1.8A–C | Must exist and be disclosed; the site's "not a live offer" line cannot substitute for it |
| **Marketing restriction** — retail-facing promotion of P2P agreements is restricted | COBS 4 | The investor page as currently designed would not be permissible to the public |
| **Appropriateness assessment** before a client can invest, where no advice is given | COBS 10 | A tick-box is explicitly not sufficient; the FCA says so in the paper |
| **Minimum investor information** | COBS 4 / disclosure | A prescribed content list for the investor journey |
| **Record keeping** | SYSC | 6 years in practice |
| MCOB where home finance is involved | MCOB | Only if any lending is regulated home finance |

Note the timing: the appropriateness assessment must be undertaken **before** the client invests,
per the clarification in the paper. A post-submission check does not comply.

---

## 4. If instead this is A or C — the non-36H UK position

If counsel concludes the model is own-account lending (A), or the sale of loan notes (C), then
PS19/14 does not apply, but a different set of obligations does, and the site has to change
accordingly.

| Issue | A — own-account lending | C — loan notes to investors |
|---|---|---|
| FSMA permission | Not required for the lending itself | Required for issuing/arranging the notes, unless an exclusion applies |
| Financial promotion | s.21 applies | s.21 applies and is the higher risk |
| Investor classification | n/a | Notes are **non-readily realisable securities**; retail distribution restricted |
| Disclosure | CONC-style transparency if consumer credit | Prospectus/COBS disclosure as applicable |
| Compensation | No FSCS protection for the borrower | No FSCS protection; must be stated prominently |
| Wind-down | Not a PS19/14 requirement | Contractual and operational necessity; investors will ask |

---

## 5. Consumer credit, CONC and MCOB

Whether consumer credit regulation applies depends on the borrower and the agreement, not on the
website. Points to put to counsel:

- Lending to **companies** is generally outside the Consumer Credit Act, but the position for
  **LLPs, partnerships and sole traders** is fact-specific and turns on whether the agreement is a
  regulated agreement.
- If any lending is to individuals for property purposes, **MCOB** and the mortgage perimeter may
  apply, including regulated mortgage contracts and consumer buy-to-let.
- CONC contains its own financial promotion rules (CONC 3). If any part of the borrower journey is
  regulated credit, CONC 3 applies to the site copy in addition to COBS 4.
- The FCA's consumer credit regime also requires specific pre-contractual information and
  adequate-explanation requirements, which the current site does not carry.

**The site currently publishes "[to confirm]" on product pages and placeholder rates. Publishing
unverified rates to UK borrowers is a misleading-promotion risk in itself, independent of
authorisation.**

---

## 6. Website content required under UK rules

| Item | Requirement | Current state |
|---|---|---|
| Legal entity name, company number, registered office | Companies Act 2006; E-Commerce Regulations | Placeholder company no. `XXXXXXXX` — **live placeholder** |
| ICO registration number | Data Protection Act / UK GDPR | Placeholder `XXXXXXXX` — **live placeholder** |
| FCA status statement | If authorised: firm reference number and status | `[Regulatory disclosure to be supplied by solicitors.]` — **live placeholder** |
| Risk warning for investments | COBS 4; non-readily realisable securities rules | Generic banner exists, wording unconfirmed |
| "Not FSCS protected" statement | COBS / FCA expectations | Banner says this; needs counsel sign-off per product |
| Complaints procedure and FOS reference | DISP | `[To be supplied by solicitors.]` — **live placeholder** |
| Terms, Privacy, Cookies | Consumer Rights Act, UK GDPR, PECR | `[To be supplied by solicitors.]` — **live placeholder** |
| Rate and fee accuracy | Consumer Protection from Unfair Trading Regulations; COBS 4 | Placeholder rates published — **must not go live as-is** |
| Past performance / projections | COBS 4 | No performance data published; keep it that way until the rules are applied to it |

---

## 7. Findings

1. **The site is a financial promotion.** That is not in doubt on any reading, and it is the
   finding most likely to be right regardless of how the perimeter question is answered.

2. **Article 36H does not automatically apply.** The conditions in 36H(2), (2A) and (2C) are
   cumulative and substantive. A self-funded lender or a pure introducer falls outside. Counsel
   must test the actual money flow, not the marketing language.

3. **The "private corporate investors only" restriction is right in principle but insufficient in
   practice.** s.21 applies to communications *capable of having an effect in the UK* whoever they
   are addressed to. Excluding retail investors reduces the promotion risk but does not remove the
   need for authorisation or approval, because corporate investors can still be retail clients for
   FSMA purposes where the investment is a non-readily realisable security.

4. **The client-side investor gate is not a control.** It is a UX device. Any regulatory position
   that depends on the gate needs server-side enforcement plus a record of the confirmation.

5. **"Not a live offer" is the wrong sentence.** It reads as a disclaimer of regulation. What is
   needed is a positive statement of what the page is, who may act on it, and on whose behalf it is
   communicated — which requires knowing whether s.21 approval is in place.

6. **The live placeholders are themselves a risk.** Company number, ICO number and the regulatory
   disclosure are all still `XXXXXXXX` or `[to be supplied]`. On a public site that is at best
   unprofessional and at worst a misleading omission.

---

## 8. Questions for UK counsel

1. On the actual money flow, is this activity A, B, C or D — and if a combination, where is each
   perimeter line drawn?
2. If Article 36H applies, are the 36H(2A) and 36H(2C) undertakings actually being given? By whom,
   under what contract?
3. If Article 36H does not apply, is any Part 4A permission required for the investor route, and
   under which specified activity?
4. What is the financial promotion route: authorisation, s.21 approval by a permitted approver,
   an exemption in the Financial Services and Markets Act 2000 (Financial Promotion) Order 2005,
   or an exclusion?
5. Are the "private corporate investors" retail clients or elective professional clients for FSMA
   purposes, and does the certification meet COBS 3?
6. Does any part of the borrower book fall within CONC, and any part of the property investor book
   within MCOB?
7. If PS19/14 applies, what wind-down plan is required before launch?
8. Is the site's "we do not hold client money" statement accurate on the actual payment flow? If
   loan repayments pass through an operator account, it is not.
9. What UK establishment, if any, does the operating entity need — and does the s.21(3) "capable of
   having an effect in the UK" test apply on the current hosting and contact details?

---

## 9. Source register

| Ref | Document | URL |
|---|---|---|
| UK-1 | FSMA 2000 s.21 | https://www.legislation.gov.uk/ukpga/2000/8/section/21 |
| UK-2 | RAO 2001 Article 36H | https://www.legislation.gov.uk/uksi/2001/544/article/36H |
| UK-3 | FCA PS19/14 (PDF) | https://www.fca.org.uk/publication/policy/ps19-14.pdf |
| UK-4 | FCA — financial promotions (firm guidance) | https://www.fca.org.uk/firms — navigate to *Financial promotions* (URLs were reorganised in 2026; confirm current landing page before citing in client material) |
| UK-5 | FCA Handbook COBS 4 | https://www.handbook.fca.org.uk/handbook/COBS/4/ |
