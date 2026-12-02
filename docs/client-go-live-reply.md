# Client reply — how the website will go live

Hi [Client name],

Thanks for asking — here’s where things stand and how the site will go live.

## Where it is now

The new design and content are already live at **https://vantagelending.onrender.com/**. It’s built as a static site with 38 pages plus a sitemap, and all your original URLs are preserved. The working name “SME Lending Platform” is now in place across the site instead of the previous placeholder.

## How it goes live

The site is hosted as a **static site on Render**, connected to your GitHub repository (`iVGeek/vantagelending`, `main` branch). Every time we push changes to `main`, Render automatically rebuilds and republishes the site — nothing needs to be uploaded manually, and HTTPS is handled automatically.

## What we still need from you before a confident launch

The design and page structure are done. The remaining items are content and connections:

1. **Final trading name** — the site currently uses the working name. We have a shortlist of 10 names ready if you’d like to choose one.
2. **Real company details** — legal entity name, company number, ICO number and office address replace the `[placeholder]` values in the footer and About page.
3. **Real rates and figures** — all rates, stats and case-study numbers are still labelled as placeholders. They must be confirmed by pricing before they’re treated as committed quotes.
4. **Solicitor-approved wording** — Terms, Privacy, Complaints, Cookies and the product-by-product regulatory position are drafted as `[To be supplied by solicitors.]`.
5. **CRM / email endpoint** — the Apply, Contact and Investor Register forms visibly say “not connected” and send nothing. We need to know where submissions should go.
6. **Analytics** — not yet connected, so you can’t track lead volume during demand testing.
7. **Server-side investor gate** — the investor entity confirmation works in the browser only; for compliance it needs server-side enforcement plus solicitor-approved wording.

If you’d like a custom domain (e.g. yourname.co.uk) instead of the onrender.com URL, that also needs to be set up in Render and pointed via DNS.

## Suggested next step

Pick one item above to start with — usually the name or the form endpoint — and I can get it wired in. The remaining work is content replacement and connections, not a rebuild.

Happy to jump on a call if that’s easier.

Best regards,
[Your name]
