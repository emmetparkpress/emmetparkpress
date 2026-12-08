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

- Plain HTML + CSS, no build step, no third-party scripts, requests or cookies. Fonts are self-hosted in `fonts/`
  (SIL Open Font License; license files included).
- A `<meta>` Content-Security-Policy and referrer policy are set in every page head (GitHub Pages cannot send
  custom headers). The only script is `js/year.js`, so there are no inline scripts. If the form or redirect
  breaks, check `form-action` first.
- Hosted on **GitHub Pages**, deployed by our own workflow `.github/workflows/pages.yml` (Pages Source is set to
  "GitHub Actions"). It runs on every push to `main` and can be started by hand (Actions tab, Run workflow).
  Do not re-run a failed run of it (that uploads a duplicate artifact and fails); start a new run instead.
  Custom domain via the `CNAME` file. Only site files are published (not notes or the README).
- Repo: `emmetparkpress/emmetparkpress` (GitHub organization).
- DNS and domain registration at **Porkbun**: four GitHub Pages `A` records on the root, `www` CNAME to
  `emmetparkpress.github.io`. The old Porkbun parking wildcard was deleted.
- Email: **Proton Mail** on the custom domain (replaced Porkbun forwarding MX records). Public address is
  `hello@`. Contact form submissions go through **Formspree** to that address.

## Site structure

- `index.html` Home, `about.html`, `books.html`, `contact.html`, `thanks.html` (form redirect, noindex),
  `privacy.html`, `terms.html`, `404.html`, `css/style.css`.
- Style and brand rules: see "Brand rules" below.
- Copy voice: warm, impersonal "we", no personal details (owner's decision, December 2026). Keep it modest:
  this is a brand-new press, so avoid promises about service levels or track record.
- Submissions: say nothing about manuscript submissions anywhere on the site for now (owner's decision).
- Final logo: the round badge SVGs in `images/` (updated December 8, 2026: now has a place name above the cross and
  "Savannah" below; no moss arch) are the current version. Replace them only with the owner's supplied files.

## Brand rules (follow on every change)

Colors (use only these; defined as `--epp-*` variables in `css/style.css`):
- Emmet Green `#22402F`: headings, nav, buttons, footer background
- Cream `#F4EFE4`: page background. Paper `#FBF8F1`: cards, panels, inputs
- Ink `#1C2420`: body text
- Gold line `#A8874E`: thin rules and dividers only, never text
- Gold text `#846530` on cream/paper, `#D9BF86` on green: small gold text only
- Book-specific accent colors (e.g. a title's own teal) appear only on that book's page.

Fonts (self-hosted only; never load from Google or any other third party; no other fonts):
- Wordmark/big titles: Cormorant SC 600, letter-spacing 0.1em
- Headings: Cormorant Garamond 600 (italic 500 for subtitles)
- Body: EB Garamond 400, about 19px, line-height 1.6. Never set paragraphs in Cormorant.
- Labels, buttons, nav: Josefin Sans 600, uppercase, letter-spacing 0.2em, 13-15px

Logo:
- Use only the supplied files: green badge (default, on cream), cream badge (on green), cross alone (favicon,
  anything under 60px). Min width 80px, clear space at least 25% of the badge width.
- Never stretch, recolor, rotate, add effects, or retype the lettering.
- Files are in `images/`: `EmmetParkPress_round_green.svg` (header, 170px) and `EmmetParkPress_round_cream.svg`
  (footer, 96px). Embedded C2PA metadata was stripped; the artwork is unchanged. The cross-alone file is not
  supplied yet, so there is no favicon.

Style:
- Warm, gracious, uncluttered: cream backgrounds, generous white space, green bands, thin gold rules.
- No gradients, bright colors, emoji, heavy shadows or busy patterns. Text contrast must meet WCAG AA (4.5:1).
- Photos: only ones the owner has rights and consent for, black-and-white or warm tones, no stock photos of
  modern people. Strip EXIF metadata, write alt text, and do not name living people.
- Footer: "(c) [current year] Emmet Park Press. All rights reserved." Use the TM symbol only after a trademark
  search, never the registered symbol unless the mark is registered.
- Voice: impersonal "we". Do not use the owner's legal name or family details anywhere in the repo or site.
  The owner's brand guide files contain a full legal name, so they must never be committed.

## Current state (December 2026)

- Live with real copy for Home, About, Privacy. Contact form tested and working.
- Books page says "first titles on the way", with a commented template in `books.html` for real titles.

## Open decisions / next steps

1. Get the cross-alone logo file and add a favicon from it.
2. Add real titles: title, author, blurb, retailer link, compressed cover (strip metadata) in `images/`.
3. ON HOLD: whether the catalog's author line links to the owner's other public author page (this publicly
   links the two identities, so it is a deliberate choice).
4. Waiting on the owner: book details, covers and rights, legal review items, account checks.
5. Possible extras: `og:` social tags, `sitemap.xml`, legal review of the privacy page.
6. Enforce HTTPS in GitHub Pages settings if not already on.

## Working agreements

- The owner prefers bullet and numbered lists, direct honest feedback, and clarifying questions up front.
- Highlight any personal information that appears in a prompt and pause before using it.
- **NEVER push or merge directly to `main`** (owner's standing rule, December 2026). Always: create a branch,
  commit, push the branch, open a pull request, and wait for the owner's explicit approval before anything is
  merged to `main`. `main` is the live site (GitHub Pages deploys it within a minute or two).
- A stop hook asks that uncommitted changes be committed and pushed. Satisfy it by pushing the feature branch,
  never `main`.
- Branch deletion and tag pushes are blocked from the cloud session. The owner deletes finished branches on GitHub.
