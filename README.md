# bellairetara.github.io

Source for **bellairetara.com** — The Tara, a historic 1887 riverfront vacation
rental in downtown Bellaire, Michigan. Static HTML/CSS/JS, no build step.

## Live site
- Domain: `bellairetara.com` (see `CNAME`)
- Host: GitHub Pages, repo `FSIExperts/bellairetara.github.io`
- Deploy: push to `main` → GitHub Pages redeploys automatically. There is no
  build step and no CI — what's committed on `main` is what's live.

## Pages
| File | Purpose |
|---|---|
| `index.html` | Main site — hero, house, gallery, amenities, availability, reviews, booking, FAQ |
| `fishing.html` | Guest guide — Lake Bellaire fishing map, 8 spots, depths, species |
| `parks.html` | Guest guide — Parks of Paradise map, 20+ parks/preserves, printable wall art |
| `contest.html` | Giveaway entry form (Formspree `xpqjegkr`) |
| `poster/parks-poster.html` | Standalone wall-art poster build (24×36 print target), in progress |
| `guide-source/` | Source art/maps used to build the parks poster — not served directly |
| `archive/` | Retired/orphaned photo assets kept for reference, not referenced by any page |

## Forms (Formspree)
- Booking inquiry (`index.html` → `#returning`): `https://formspree.io/f/xreadgle` → delivers to `thetara1887@gmail.com`
- Giveaway entry (`contest.html`): `https://formspree.io/f/xpqjegkr` → delivers to `thetara1887@gmail.com`
- Both verified live (200 `ok:true` on test submission) 2026-08-05.

## Brand
Forest green / brass / cream palette, Cormorant Garamond (serif headings) +
Josefin Sans (body/UI), `TaraLogo.jpg`. Every page is print-friendly
(`@media print` rules strip nav/footer/CTAs). Contact: 315 Seneca St,
Bellaire MI 49615 · 231.431.0041 · thetara1887@gmail.com (obfuscated
client-side via `mailto-link` class + runtime JS to resist scraping).

## SEO
`robots.txt` + `sitemap.xml` at root. Per-page favicon (`favicon-16.png`,
`favicon-32.png`, `apple-touch-icon.png`) and Open Graph tags pointing at a
self-hosted `og-image.jpg` (no external CDN dependency). `index.html`
carries `LodgingBusiness` JSON-LD structured data mirroring the on-page
rating/review numbers — update both together if the listing changes.

## Images
Large photography is pre-compressed and resized for web (see git history
2026-08-05 optimization pass) — do not replace a working image with a fresh
full-resolution upload without re-compressing first. `parks_wall_art.jpg`
and `fishing_map.jpg` are intentionally kept near-native resolution since
they're print/reference deliverables, not decorative photos.

## Rules for anyone editing this site
- Real, verifiable local info only — never invent a business, trail, or stat.
- Stay on-brand: logo, palette, fonts, footer, print styles.
- This is a **live, outward-facing production site** — changes should be
  staged/reviewed before an explicit push to `main`.
