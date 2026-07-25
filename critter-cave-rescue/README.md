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

## Hosting for free with GitHub Pages

1. Put these files in their own repository (see below).
2. In the repo: **Settings → Pages → Source: Deploy from a branch → `main` / root**.
3. Your site is live at `https://<username>.github.io/<repo>/` within a minute.

### Using your own domain (crittercaverescue.org)

1. In **Settings → Pages → Custom domain**, enter `www.crittercaverescue.org`.
2. At your domain registrar, point a `CNAME` record for `www` at `<username>.github.io`.
3. Once you're happy with the new site, disconnect the domain from Wix.
4. Tick **Enforce HTTPS** in the Pages settings.

## Moving this folder into its own repository

This site was developed inside another repo. To give it its own home:

```bash
# from anywhere on your machine
git clone --branch claude/critter-cave-rescue-repo-pbzxbt https://github.com/sblmetalroofing-oss/Rprime temp-rprime
mkdir critter-cave-rescue-site && cp -r temp-rprime/critter-cave-rescue/* critter-cave-rescue-site/
cd critter-cave-rescue-site
git init -b main && git add -A && git commit -m "Critter Cave Rescue website"
# create an empty repo named e.g. critter-cave-rescue on github.com, then:
git remote add origin https://github.com/sblmetalroofing-oss/critter-cave-rescue.git
git push -u origin main
rm -rf ../temp-rprime
```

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
