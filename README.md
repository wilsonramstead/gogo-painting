# GOGO Painting — demo site

**Live:** https://wilsoninnovations.net/gogo-painting/
**Repo:** wilsonramstead/gogo-painting (public, Pages main/root)
**Built:** 2026-08-28 · Wave 82 (south file), lead index 2
**Status:** DEMO — `<meta name="robots" content="noindex, nofollow">` is in the head. Remove it when the site goes live.

## The business

| | |
|---|---|
| Name | GOGO Painting (legal name on Google: GOGO PAINTING LLC) |
| Category | Painter — house painting and garage-floor epoxy |
| Owner | Russell Opp |
| Locality | North Port, Florida |
| Phone | (941) 322-7745 |
| Rating | 4.9 from 76 Google reviews |
| Existing website | **None** (Places API returned no `websiteUri` at build time) |

Place ID `ChIJMXHCQaur3IgRxdbSYBjtj9Q`. Name, phone, address, rating, review count, hours, reviews and
photos were all re-pulled from the Places API at build time and match the manifest exactly.

**Phone verified twice.** The manifest phone `(941) 322-7745` matches the Places API record *and* the
number painted on the side of the company van in their own Google photo (`941-322-7745`). Same number on
every `tel:` / `sms:` link, in the display text, and in the JSON-LD.

**Owner name is evidenced, not guessed.** Mark L.'s review says "The owner operator **Russell Opp** is a
very conscientious painting professional." That is the only source used for the name, and it is why the
page can say "GOGO Painting is Russell Opp."

### Address privacy

`2203 Carpenter Ln` is a **residential** address. Per the wave mandate the site shows **locality only**
("North Port, Florida"), has **no map or embed**, and the JSON-LD `PostalAddress` carries
`addressLocality` / `addressRegion` / `addressCountry` and **no `streetAddress`**. Their own exterior
photo showed the house number `2203` on the garage wall — that photo is used, but **cropped to the right
of the house number** so the number does not appear anywhere on the page.

### Hours

Google has GOGO Painting posted as **"Open 24 hours" seven days a week** — an artifact of a one-man
service business, not real hours. Rather than repeat it or invent a schedule, **the site publishes no
hours at all**; the estimate cards say "call or text" instead. See call items below.

## Design — T2 LIGHT GLOW #28 ("painter's daylight")

The twenty-eighth light-canvas build of the Aesthetic Glow system. All four glow signatures present on a
bright ground:

1. **Aurora blobs** — four giant blurred radial blobs (morning gold, van turquoise, cream, cool
   daylight gray) drifting on `mix-blend-mode: multiply` over the fresh-white canvas; motion disabled
   under `prefers-reduced-motion`.
2. **Film grain** — fixed SVG fractal-noise overlay, `mix-blend-mode: multiply`, opacity .30.
3. **AA-contrast gradient text** — gold → deep gold → deep turquoise fills on the key headline words.
   Every stop along the interpolated gradient was contrast-checked against **both** the canvas and the
   tinted section bands; the worst stop anywhere on the ramp is **4.97 : 1**, so the gradient text is AA
   for *normal* text, not just large text.
4. **Translucent white glass cards + glow CTAs** — `backdrop-filter` glass panels with hairline borders
   and inset top highlights; gradient gold primary CTA with an animated shine sweep over a gold glow
   shadow.

### Palette — fresh white / morning gold / graphite, with a turquoise note

| Token | Hex | Contrast on canvas / band |
|---|---|---|
| Canvas | `#F6F9FA` | — |
| Canvas band | `#ECF1F3` | — |
| Ink (graphite) | `#21272D` | 14.25 / 13.24 |
| Ink 2 | `#4B545E` | 7.27 / 6.76 |
| Ink 3 | `#5E6870` | 5.38 / 5.00 |
| Morning gold (kickers, numerals) | `#8A5F07` | 5.33 / 4.96 |
| Gold deep (CTA gradient end) | `#6E4B05` | 7.43 / 6.90 · white on it 7.86 |
| Gold mid / gold lift / gold pale | `#B07F12` / `#F2CE72` / `#FCEFD0` | decorative |
| Turquoise (links, icons) | `#0E6F7E` | 5.52 / 5.13 · white on it 5.84 |
| Turquoise deep / lift / pale | `#0A5C69` / `#7FCBD6` / `#E3F2F5` | 7.22 / 6.71 |

The manifest called for "fresh white + morning-gold glow with graphite accent." That is exactly what
this is — a **cool-neutral daylight white**, not a cream, with gold used as a pale sunrise *wash* across
the aurora rather than as an accent chip, and cool graphite (not brown) as the ink.

The **turquoise** is the one addition, and it is grounded in the client's own brand: their van wrap is
turquoise, and the interior accent wall in their own Google photo is the same turquoise. It carries the
links, the tick marks and the service icons, and it gives the gradient text somewhere cool to land.

Deliberately distinct from the light-glow siblings it could collide with:

- **kc-cabinet-refinishing** — creamy beige + morning gold + **espresso**, explicitly "no cool tone
  anywhere." This build is the opposite: cool-neutral white canvas, graphite ink, turquoise second
  signal. No hex is shared.
- **joys-of-grooming** (honey gold on daylight cream), **dixie-clippers** ("vintage morning"),
  **dominican-glow-beauty** ("golden hour"), **custom-by-alvarez** (marble white + gold),
  **hair-angels-salon** (angel white + halo gold + rose) — all warm-canvas golds. This one is the first
  light glow to run gold on a *cool* white with a turquoise partner.

Distinct from the painting siblings too: **new-edge** (edge blue / lime), **protech-painting** (navy +
terracotta), **sunrise-quality-painting** (plum + sunrise orange), **tno-painting-handyman** (aubergine +
goldenrod), **bennett-home-painting** (green + cornflower). The manifest specifically flagged the
handyman-gold cohort — GOGO's gold is a pale sunrise wash across the whole canvas rather than a
goldenrod accent, and it is paired with turquoise rather than purple.

### Type

**Galindo** (display — brand mark, stat keys, big numerals) + **Nunito** (body and headings).
Galindo was live-verified on `fonts.googleapis.com/css2` at build time and does not appear anywhere else
in the portfolio (name, URL or `font-family` form, manifests included). Nunito is a reused-by-design
body face per the current font doctrine.

## Content — what is on the page and where it came from

Every factual claim traces to the Places API record or to a verbatim Google review. Nothing was invented:
no license numbers, no founding year, no pricing, no hours, no email, no employee count.

| Section | Source |
|---|---|
| "Prepped right. Painted right." | Mark L.: "very thorough & diligent from prepping the house till the end of the job" |
| Services: exteriors, interiors, soffits, pressure washing, epoxy, doors/furniture | Mark L. (exterior repaint), Linda C. (front door, master closet, epoxy garage floor), Leslie P. (pressure wash, soffits, entire home), Angela R. (bedroom set) |
| Garage-floor epoxy section | Linda C.: "He painted/epoxy my garage floor… No more unsightly oil stains, beautiful coating and a gorgeous shine." |
| "The prep is most of the job" | Mark L.: honest estimate, always there when he said he would be, explained the process, answered questions |
| "Clean Quality Affordable House Painting" | The company's **own** claim, painted on their van in their own Google photo |
| "professional van with high end equipment" | Angela R., quoted verbatim |
| 4.9 · 76 reviews | Places API `rating` / `userRatingCount` |

Reviews are **verbatim**, attributed first name + last initial (Mark L., Linda C., Leslie P., Angela R.,
Casey C.), with **no dates**. The 4.9 / 76 aggregate is presented as a stat block, never quote-styled.
No owner-personality section, no contact form, no bottom call bar — the header call button is the
persistent contact affordance. Reviews sit in a **2-column** masonry grid on desktop, 1 column on mobile.

## Images

Six files under `img/`. **Four are the business's own Google Business Profile photos or crops of them**
(all three owner-posted photos on the profile were used); two are Unsplash gap-fill. The seven remaining
profile photos are **customer**-attributed and were deliberately not used.

Every shipped photo was opened and inspected for GPS / location / timestamp watermark overlays per the
wave-82 rule — none carried any. The one location tell (the `2203` house number) was cropped out.

| File | Source | Shown as |
|---|---|---|
| `exterior-repaint-north-port.jpg` | **Own GBP photo**, cropped 4:3 to the right of the house number | Hero — freshly painted stucco, trim and soffits |
| `gogo-painting-van.jpg` | **Own GBP photo** | "The rig" band — the wrapped van, brand and painted phone number |
| `og-gogo-painting.jpg` | **Own GBP photo**, cropped to 1200×630 | og:image / twitter:image (the DM link preview) |
| `interior-accent-wall.jpg` | **Own GBP photo** | Interior section — white wall over a turquoise accent band |
| `exterior-prep-masking.jpg` | Unsplash `photo-1786295866839-d17f879c65cd` | Prep section — a painter masking a window before an exterior coat |
| `floor-coating-gloss.jpg` | Unsplash `photo-1772298783095-be38fa901232`, cropped | Epoxy section — bare concrete meeting a mirror-gloss floor coating |

Both Unsplash IDs were grepped against `websites/*/index.html`, `websites/*/README.md` and
`templates/*/index.html` immediately before download **and again immediately before commit** — zero
collisions across the portfolio. Neither is a `premium_` asset. All files re-encoded with PIL to
≤ 350 KB. Every `alt` describes what is actually in the frame; the two stock images are described
generically and are never presented as GOGO Painting's own work.

## Technical

- Self-contained single `index.html` (inline CSS + JS), `.nojekyll`, no build step, no external JS.
- Base image rule includes **`height:auto`** so the `width`/`height` attributes cannot override
  `aspect-ratio` and stretch the media.
- Mobile-first: H1 renders on **2 lines at 390 px**, zero horizontal overflow at 390 / 1366 / 1440,
  all tap targets ≥ 44 px, call CTA flush right in the header (icon-only ≤ 600 px).
- Full hero stack — eyebrow, headline, lede, CTA pair, glass rating chip, facts strip — is visible with
  **no scroll at both 1440×900 and 1366×768**.
- Scroll reveals are JS-gated (`.no-js` → `.js` swap) with an IntersectionObserver at
  `rootMargin: 0px 0px 12% 0px`, staggered delays, and a momentum-scroll safety sweep. With JavaScript
  off, every section renders fully. All motion is disabled under `prefers-reduced-motion`.
- `HousePainter` JSON-LD with telephone, locality-only address, `areaServed`, and the 4.9 / 76
  aggregate rating.
- Exactly one footer credit: "Website by Wilson Innovations" → https://wilsoninnovations.net.

## Call items for Wilson

1. **Open with the name.** "Is this Russell? Russell Opp?" — his full name is in a customer review, so
   using it is a legitimate warm opener rather than a cold-list read.
2. **Hours.** Google has him posted as open 24 hours, 7 days. The site deliberately publishes no hours.
   Ask what he actually wants shown ("Mon–Sat, estimates by appointment" was the working guess) before
   the site goes live.
3. **Service area.** The site says North Port and lists Port Charlotte, Venice and Sarasota as nearby
   towns to ask about. Confirm how far out he really travels and tighten or widen the list.
4. **License / insurance.** Nothing is claimed on the page because nothing was verifiable. If he is
   licensed and insured, that is a strong trust strip to add.
5. **Photos.** Two images are stock (the masking shot and the floor-coating shot). He almost certainly
   has phone photos of his own epoxy garage floors — Linda C.'s job in particular. Swapping those two
   for his own work is the single biggest upgrade to the page.
6. **Epoxy is the hook.** The garage-floor line is the thing most painters in his market do not offer
   and it already has its own section. Lead the pitch with it.
7. **Website status.** Verified as none at build time. Re-check before the call.
