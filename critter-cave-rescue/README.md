# The Critter Cave Rescue — Website

A fast, modern, mobile-friendly website for **The Critter Cave Rescue Inc.**, a
Brisbane-based small animal rescue (crittercaverescue.org). Built as a plain
static site — no frameworks, no build step, free to host.

## Pages

| File | Purpose |
|---|---|
| `index.html` | Home — mission, what we do, Crumpet's story, ways to help |
| `adopt.html` | Adoptables, adoption process, adoption application form |
| `sponsor.html` | Sponsorship program |
| `surrender.html` | Surrender process + FAQ |
| `get-involved.html` | Foster, volunteer, donate |
| `contact.html` | Contact form + details |
| `404.html` | Not-found page |

## Before going live — fill in the TODOs

Search the HTML files for `TODO` and replace:

1. **Contact details** — email and phone on `contact.html`.
2. **Social links** — replace the `#` placeholder Facebook/Instagram links (in every footer and on `contact.html`).
3. **ABN** — in every page footer.
4. **Forms** — the adoption and contact forms point at `https://formspree.io/f/YOUR_FORM_ID`. Create a free form at [formspree.io](https://formspree.io) and paste your form ID, or swap the `action` for your existing form provider.
5. **Donation links** — the Donate/Sponsor buttons currently point at the contact page; link them to your PayPal/GiveNow/bank-details page.
6. **Adoptable animals** — add real animal profiles (photo, name, blurb) as cards on `adopt.html`.
7. **Photos** — replace the illustrated placeholder graphics with real photos of your critters (drop them in `img/` and swap the `<svg>` blocks for `<img>` tags).

## Hosting on Vercel (free)

This repo (`sblmetalroofing-oss/claude-critter-cave-rescue-repo-pbzxbt`) holds both Critter Cave sites, so Vercel can deploy this folder directly:

1. In the Vercel dashboard: **Add New → Project → Import** `sblmetalroofing-oss/claude-critter-cave-rescue-repo-pbzxbt`.
2. Set **Root Directory** to `critter-cave-rescue` and **Framework Preset** to "Other" (no build command, output = root).
3. Deploy. The included `vercel.json` enables clean URLs, so `/adopt` serves `adopt.html` (matching the canonical URLs), and `404.html` is used automatically.

### Using your own domain (crittercaverescue.org)

1. Project → **Settings → Domains** → add `www.crittercaverescue.org` (and the apex; set it to redirect to www).
2. At your DNS provider: `CNAME www → cname.vercel-dns.com`, and for the apex an `A` record to `76.76.21.21` (Vercel shows the exact records to copy).
3. Once it's live and verified, disconnect the domain from Wix.

## Improvements over the Wix site

- **Speed** — hand-written HTML/CSS, no page-builder JavaScript; loads in a fraction of the time.
- **Free hosting** — GitHub Pages costs $0/year vs a Wix premium plan.
- **SEO** — proper meta descriptions, Open Graph tags, canonical URLs and Schema.org `NGO` structured data for better Google results.
- **Accessibility** — semantic HTML, skip links, keyboard-friendly nav, ARIA labels, high-contrast colours, reduced-motion support.
- **Mobile-first** — responsive layout with a proper mobile menu.
- **You own it** — plain files under version control; edit anything, host anywhere, no platform lock-in.

## Editing

Everything is plain HTML/CSS. Shared styles live in `css/style.css`; each page
carries its own header/footer, so a nav change means updating each file (a
worthwhile trade for zero build tooling). Colours are defined once as CSS
variables at the top of `style.css`.

## Brand

Matches The Critter Cave's pink identity so the rescue and the boarding business read as
one family: deep rose hero (`#b8306e` → `#8e2354`) with white text, blush section washes,
rounded Fredoka headings. All colours are CSS variables at the top of `css/style.css`.

Photos go in `assets/` (see `assets/README.md`); generated brand images live in `img/`.
