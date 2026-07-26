# The Critter Cave — Website

A fast, modern, mobile-friendly rebuild of **crittercave.com.au** — The Critter
Cave (JC's Critter Cave), Jayde's exotic pet boarding and care service in
Loganholme QLD. Plain static HTML/CSS — no frameworks, no build step, free to
host. Matches the site's pink botanical branding with rounded display type.

## Pages (mirrors the live Wix nav)

| File | Purpose |
|---|---|
| `index.html` | Home — hero, Parrots for Purpose event, services, about Jayde, testimonial |
| `boarding.html` | Full boarding price list — guinea pigs, rodents, reptiles, birds |
| `guinea-pig-services.html` | Grooming combos & individual piggy services |
| `bird-services.html` | Wing clips, nail trims, leg band removal (from A$5) |
| `other-services.html` | Other animals + call out visits |
| `book-online.html` | Services grid with Request to Book |
| `faqs.html` | FAQs built from published policies |
| `meet-our-pets.html` | Resident pets (placeholder for photos) |
| `contact.html` | Form + real address/phone/email |
| `tcs.html` | Terms & conditions (seeded from published policies) |
| `404.html` | Not-found page |

## Real details already included

- Address: Shop 3A, 16-18 Beenleigh Redland Bay Road, Loganholme QLD 4129
- Text: 0417 341 105 · Email: jcscrittercave@gmail.com
- Socials: facebook.com/jcscrittercave · instagram.com/jcscrittercave
- Full boarding price list as published on the live site
- Rescue tie-in: all funds go to The Critter Cave Rescue Inc

## Before going live — search files for `TODO`

1. **Forms** — contact form posts to `https://formspree.io/f/YOUR_FORM_ID`; create a free Formspree form and paste your ID (or keep using your Wix form URL).
2. **Missing prices** — grooming combo, individual guinea pig services and leg band removal were cut off in the reference screenshots ("From A$…"); fill in the numbers.
3. **T&Cs** — `tcs.html` is seeded from your published boarding policies; paste your full T&Cs text from crittercave.com.au/tcs.
4. **Meet Our Pets** — add photos and names of the resident crew.
5. **Photos** — swap the illustrated placeholders for real photos (logo, guinea pigs, birds). Drop images in `img/` and replace the `<svg>` blocks with `<img>` tags.
6. **Online booking** — the Wix booking system (cart/points) doesn't carry over to a static site. "Request to Book" buttons route to the contact form; to restore instant booking, connect Square Appointments/Calendly/Setmore and repoint the buttons. Loyalty points need a separate tool if you want to keep them.
7. **Event banner** — update or remove the Parrots for Purpose (29 Aug) band on `index.html` after the event.

## Hosting on Vercel (free)

This repo (`sblmetalroofing-oss/claude-critter-cave-rescue-repo-pbzxbt`) holds both Critter Cave sites, so Vercel can deploy this folder directly:

1. In the Vercel dashboard: **Add New → Project → Import** `sblmetalroofing-oss/claude-critter-cave-rescue-repo-pbzxbt`.
2. Set **Root Directory** to `jcs-critter-cave` and **Framework Preset** to "Other" (no build command, output = root).
3. Deploy. The included `vercel.json` enables clean URLs, so `/boarding` serves `boarding.html` (matching the canonical URLs), and `404.html` is used automatically.

### Connecting crittercave.com.au

1. Project → **Settings → Domains** → add `www.crittercave.com.au` (and `crittercave.com.au`; set the apex to redirect to www).
2. At your DNS provider: `CNAME www → cname.vercel-dns.com`, and for the apex an `A` record to `76.76.21.21` (Vercel shows the exact records to copy).
3. Once it's live and verified, disconnect the domain from Wix.

## Improvements over the Wix site

- **Speed** — no page-builder JavaScript; loads in a fraction of the time.
- **$0 hosting** — GitHub Pages vs a Wix premium plan.
- **SEO** — meta descriptions, Open Graph, canonical URLs, Schema.org LocalBusiness data (address, phone, hours area) for Google Business results.
- **Accessibility** — semantic HTML, skip links, keyboard-friendly nav, reduced-motion support.
- **Mobile-first** — responsive layout with a proper mobile menu.
- **You own it** — plain files under version control, no platform lock-in.

## Editing

Shared styles live in `css/style.css` (colours are CSS variables at the top).
Pages were generated from a shared header/footer template, so a nav change
means updating each HTML file — a worthwhile trade for zero build tooling.

## Brand

Pink brand family shared with the rescue site: rose `#b8306e`/`#cc3d7b` accents on a
blush background, rounded Fredoka headings with Quicksand body text. All colours are
CSS variables at the top of `css/style.css` — change them once and the whole site follows.

Photos go in `assets/` (see `assets/README.md`); generated brand images (share card,
home-screen icon, favicon) live in `img/`.
