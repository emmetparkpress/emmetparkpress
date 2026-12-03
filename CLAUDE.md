# Emmet Park Press: project notes

Static website for **emmetparkpress.com**, the business ("doing business as") identity of a small
independent press publishing fiction and nonfiction. The goal is a simple site with a contact form
and an identity kept separate from the owner's other projects.

## PRIVACY RULES (this repo is PUBLIC)

- Never commit personal names, personal email addresses, phone numbers, street addresses, or secrets.
- Do not write the owner's personal details into any file, commit message, or code comment.
- Use only the role address `hello@emmetparkpress.com` anywhere public or in the repo.
- The Formspree endpoint in `contact.html` is public by design. The destination address lives in the
  Formspree dashboard, never in this repo.
- Commit author is a generic identity. Check `git config user.email` before pushing from a new machine.

## Stack and hosting

- Plain HTML + CSS, no build step, system fonts only, no third-party scripts or cookies.
- A `<meta>` Content-Security-Policy and referrer policy are set in every page head (GitHub Pages cannot send
  custom headers). The only script is `js/year.js`, so there are no inline scripts. If the form or redirect
  breaks, check `form-action` first.
- Hosted on **GitHub Pages** from branch `main`, root folder. Custom domain via the `CNAME` file.
- Repo: `emmetparkpress/emmetparkpress` (GitHub organization).
- DNS and domain registration at **Porkbun**: four GitHub Pages `A` records on the root, `www` CNAME to
  `emmetparkpress.github.io`. The old Porkbun parking wildcard was deleted.
- Email: **Proton Mail** on the custom domain (replaced Porkbun forwarding MX records). Public address is
  `hello@`. Contact form submissions go through **Formspree** to that address.

## Site structure

- `index.html` Home, `about.html`, `books.html`, `contact.html`, `thanks.html` (form redirect, noindex),
  `privacy.html`, `terms.html`, `404.html`, `css/style.css`.
- Style: classic literary. Serif system fonts, sage green palette (`--accent: #4a6350`), all text colors
  checked for WCAG AA contrast.
- Copy voice: warm, impersonal "we", no personal details.

## Current state (December 2026)

- Live with real copy for Home, About, Privacy. Contact form tested and working.
- Books page says "first titles on the way", with a commented template in `books.html` for real titles.

## Open decisions / next steps

1. Confirm wording of the claims about "attention" to each book, and "we" vs. "I".
2. Decide whether to state a manuscript submissions policy.
3. Add real titles: title, author, blurb, retailer link, compressed cover (strip metadata) in `images/`.
4. Decide whether the catalog's author line links to the owner's other public author page (this publicly
   links the two identities, so it is a deliberate choice).
5. Possible extras: favicon, `og:` social tags, `sitemap.xml`, legal review of the privacy page.
6. Enforce HTTPS in GitHub Pages settings if not already on.

## Working agreements

- The owner prefers bullet and numbered lists, direct honest feedback, and clarifying questions up front.
- Highlight any personal information that appears in a prompt and pause before using it.
- A stop hook asks that uncommitted changes be committed and pushed, so pushes go to `main` and the live
  site updates within a minute or two.
