# AquaLayer™ V1 — Frontend Architecture Design
*Date: 2026-06-19 | Status: Approved | Source: AquaLayer_Master_Spec.md + gemini-code-1781870636636.txt*

---

## 0. Decisions Locked

| Decision | Choice | Rationale |
|---|---|---|
| CSS methodology | Vanilla CSS + `tokens.css` design-token layer | Portable, self-contained, no build step, full token control |
| Form backend | Formspree | Free tier, clean dashboard, simple embed, no backend |
| Responsive strategy | Mobile-first (`min-width` breakpoints) | Primary acquisition via Instagram = mobile-dominant audience |
| JS organization | Shared `core.js` + page-specific inline `<script>` | One shared cache hit for global behaviors; page-specific JS stays isolated |
| Component sharing | JS-injected nav + footer from `core.js` | One edit propagates to all 15 pages; works on any HTTP host |

---

## 1. File & Folder Structure

```
AL WEB/
├── index.html
├── about.html
├── services.html
├── gallery.html
├── faq.html
├── contact.html
│
├── services/
│   ├── marine-ceramic-coating.html
│   ├── marine-ppf.html
│   ├── gelcoat-correction.html
│   ├── yacht-detailing.html
│   ├── marine-tint.html
│   └── teak-and-interior-care.html
│
├── css/
│   ├── tokens.css          ← all design variables (color, type, spacing, motion, components)
│   ├── global.css          ← reset, base typography, nav, footer, buttons, cards, waterline
│   ├── home.css
│   ├── about.css
│   ├── services.css
│   ├── service-page.css    ← shared template for all 6 service pages
│   ├── gallery.css
│   ├── faq.css
│   └── contact.css
│
├── js/
│   └── core.js             ← nav/footer injection, gloss pass, scroll reveals,
│                              reduced-motion detection, accordion, active nav state,
│                              waterline draw, before/after drag reveal, settled nav
│
├── assets/
│   ├── fonts/              ← self-hosted WOFF2: Manier, Google Sans, Onest
│   │                          Source: /Desktop/NORD/PROJECTS/AQUALAYER/RC/Fonts/
│   │                          Convert TTF/OTF → WOFF2 before deployment
│   └── og/                 ← Open Graph images 1200×630 (one per page)
│
├── favicon.ico             ← horizon mark from the logo
├── robots.txt
└── sitemap.xml
```

**Rules:**
- Every page `<head>`: `tokens.css` → `global.css` → `[page].css` → `core.js` (defer)
- `service-page.css` shared by all 6 service pages — no per-service CSS file
- No `dist/` folder — source directory is the deployable artifact
- Requires local HTTP server for dev (`npx serve .` or VS Code Live Server)
- **All internal links and asset paths are root-relative** (`/contact.html`, `/css/tokens.css`, `/js/core.js`). This ensures service pages in `services/` resolve correctly without `../` fragility. Root-relative paths work on any HTTP host and with `npx serve .` locally.

---

## 2. Design Token System (`tokens.css`)

```css
:root {
  /* ── Color (confirmed 2026-06-19) ───────────────────── */
  --abyss-navy:          #021523;   /* dominant ground (70%) */
  --abyss-deep:          #010D18;   /* depth / threat moments */
  --abyss-panel:         #071C2E;   /* cards, raised panels */
  --pearl-gelcoat:       #F5F1E9;   /* text + contact page bg (20%) */
  --liquid-silver:       #B7BEC5;   /* accent only (10%) */
  --liquid-silver-dim:   rgba(183, 190, 197, 0.08);  /* card border, hairlines */
  --liquid-silver-gloss: linear-gradient(90deg, #CBD2D8, #98A3AB); /* gloss pass */

  /* ── Typography (confirmed 2026-06-19) ──────────────── */
  --font-serif:    'Manier', Georgia, serif;           /* display — Manier Trial OTF */
  --font-sans:     'Google Sans', system-ui, sans-serif; /* UI / body — OFL variable TTF */
  --font-accent:   'Onest', system-ui, sans-serif;    /* eyebrows, labels — OFL variable TTF */

  /* ── Type Scale ─────────────────────────────────────── */
  --text-eyebrow:  0.6875rem;
  --text-body:     1rem;
  --text-body-lg:  1.125rem;
  --text-section:  clamp(2rem, 4vw, 4rem);
  --text-hero:     clamp(3.5rem, 8vw, 6.875rem);

  /* ── Line Heights ───────────────────────────────────── */
  --leading-tight: 1.1;
  --leading-body:  1.65;

  /* ── Spacing (8px base) ─────────────────────────────── */
  --sp-1: 0.25rem;  --sp-2: 0.5rem;   --sp-3: 1rem;
  --sp-4: 1.5rem;   --sp-5: 2.5rem;   --sp-6: 4rem;
  --sp-7: 6rem;     --sp-8: 8rem;     --sp-9: 10rem;

  /* ── Section Padding ────────────────────────────────── */
  --section-pad-mobile:  4rem 1.5rem;
  --section-pad-desktop: 9rem 2rem;

  /* ── Grid ───────────────────────────────────────────── */
  --max-width: 80rem;
  --gutter:    2rem;

  /* ── Motion ─────────────────────────────────────────── */
  --ease-out:      cubic-bezier(0.16, 1, 0.3, 1);
  --duration-slow: 900ms;
  --duration-mid:  600ms;
  --duration-fast: 300ms;

  /* ── Components ─────────────────────────────────────── */
  --card-radius: 4px;
  --card-border: 1px solid var(--liquid-silver-dim);
  --waterline:   1px solid rgba(183, 190, 197, 0.35);
}

@media (prefers-reduced-motion: reduce) {
  :root {
    --duration-slow: 1ms;
    --duration-mid:  1ms;
    --duration-fast: 1ms;
  }
}
```

**Font source:** `/Desktop/NORD/PROJECTS/AQUALAYER/RC/Fonts/`
- **Manier** — Trial OTF files. Use Regular, RegularItalic, Medium, MediumItalic. **LICENSING NOTE:** Trial fonts are typically restricted to mockups/design use only. A commercial web license is required before production launch.
- **Google Sans** — `GoogleSans-VariableFont_GRAD,opsz,wght.ttf` + italic variant. OFL licensed — fully self-hostable.
- **Onest** — `Onest-VariableFont_wght.ttf`. OFL licensed — fully self-hostable.

All font files must be converted TTF/OTF → WOFF2 (use `fonttools` or Cloudconvert) and placed in `assets/fonts/` before deployment.

---

## 3. Global Components

### Nav (injected by `core.js` into `<div id="nav-mount">`)

```
[AquaLayer™]    Services · Gallery · About · FAQ    [Book an inspection →]
```

- **Mobile:** wordmark left, hamburger right → full-screen Abyss Navy overlay, stacked links + CTA
- **Desktop (`min-width: 768px`):** single row, space-between, max-width container
- **Scroll:** transparent → `rgba(2,21,35,0.92)` + `backdrop-filter: blur(12px)` after 80px scroll
- **Active state:** current page link gets 1px `--liquid-silver` underline
- **CTA:** hairline `--liquid-silver` border, pearl text, Onest uppercase, gloss pass on hover → `/contact.html`
- **Pearl page (`contact.html`):** nav text flips to `--abyss-navy`, starts on `--pearl-gelcoat` background

### Footer (injected by `core.js` into `<div id="footer-mount">`)

```
Row 1: [AquaLayer™]    Services · Gallery · About · FAQ    [WhatsApp] [Instagram]
Row 2: hello@aqualayereg.com · +20 1055 9900 55
       © AquaLayer™. Built for Saltwater Luxury.
```

Mobile: stacked, centered. `--waterline` hairline above.

**PENDING:** Confirm contact email — spec flags `hello@` (brand deck) vs `book@` (social posts). NAP must be consistent across site + schema + Google Business Profile. Default: `hello@aqualayereg.com`.

### Waterline Divider

```css
.waterline {
  border: none;
  border-top: var(--waterline);
  margin: 0;
  animation: waterline-draw var(--duration-slow) var(--ease-out) both;
}
@keyframes waterline-draw {
  from { transform: scaleX(0); transform-origin: left; }
  to   { transform: scaleX(1); }
}
```

### Ghost Link / Ghost CTA

A secondary navigation prompt — plain text with a `--liquid-silver` underline, no button border or fill. Used for non-primary routing: "Explore Our Services →", "View Gallery →", "Learn more →", "View full gallery →". Smaller than body text, Onest uppercase or Google Sans regular. Distinguished from the primary `.btn-primary` by having no border box.

### Primary Button

- Hairline `--liquid-silver` border, transparent background, `--pearl-gelcoat` text, Onest uppercase
- Gloss pass via `::after` pseudo-element on hover (`opacity: 0 → 0.12`)
- `active`: `translateY(1px)` slight press
- All instances: text "Book an inspection", `href="/contact.html"` (root-relative, works from any page depth)

### Contact Page Button (`.btn-request`)

- Full-width, `--abyss-navy` fill, `--pearl-gelcoat` text, no border
- Text: "Request Inspection"
- Gloss pass on hover, same mechanism

### Cards

- Background: `--abyss-panel` (`#071C2E`), border: `--card-border`, radius: `--card-radius` (4px)
- Hover: `translateY(-3px)` + brighter border + deep shadow
- All transitions on `transform`, `border-color`, `box-shadow` — no layout properties

### `core.js` Responsibilities

1. Inject nav HTML string into `#nav-mount`
2. Inject footer HTML string into `#footer-mount`
3. Set active nav link from `window.location.pathname` — "Services" activates for any path starting with `/services` (covers all 6 sub-pages)
4. Scroll listener → settled nav class after 80px (`{ passive: true }`)
5. Mobile hamburger toggle
6. IntersectionObserver → `.js-reveal` elements (fade + 18px rise, once, `threshold: 0.15`)
7. Gloss pass on section headings and card surfaces (IntersectionObserver, `threshold: 0.3`)
8. Waterline draw trigger on scroll-into-view
9. Accordion open/close (FAQ + service page snippets)
10. Before/after drag reveal (mouse + touch via `pointermove`)
11. Reduced-motion detection → `data-motion="reduced"` on `<html>`
12. `sessionStorage` flag to skip The Settle on repeat visits

---

## 4. Page-by-Page Layout

### `index.html` — Home

**Schema:** Organization + WebSite + LocalBusiness (service-area) + BreadcrumbList
**Title:** `AquaLayer™ — Marine Protection Systems | Egypt`

| Section | Layout | Key details |
|---|---|---|
| The Settle (Hero) | Full-viewport, centered | Waterline draws → gloss pass → wordmark rises. H1: "The Invisible Layer." Subhead: "The protective layer between luxury and the sea." CTA → `contact.html` |
| Reframe | Single centered column | Eyebrow: PROTECTION AUTHORITY. Statement: "Not detailing. Protection." Waterline above + below. |
| Layer Stack | 3-col / stacked mobile | Cards: CLEAN · CORRECT · PROTECT. Silver numeral, title, one-line desc. Ghost CTA: "Explore Our Services →" → `services.html` |
| Transformation Teaser | Full-width drag reveal | Before: oxidized gradient. After: gloss gradient. Waterline = drag handle. Ghost CTA: "View Gallery →" → `gallery.html` |
| Why AquaLayer | 3-col / stacked mobile | Preservation · Performance · Precision. Text blocks, silver numeral prefix. No cards. |
| Closing Invitation | Centered | "Keep every vessel looking newer, longer." CTA → `contact.html` |
| Footer | Injected | Waterline above |

### `about.html`

**Schema:** AboutPage + Organization + BreadcrumbList
**Title:** `About AquaLayer™ — Egypt's Marine Protection Specialist`

| Section | Layout | Key details |
|---|---|---|
| Big Idea Hero | Full-viewport, centered | H1: "A Protection Authority, Not a Cleaner." Polished-into-view sheen effect (once). |
| Mission · Vision · Purpose | 3-col card grid | Abyss panel cards (`--abyss-panel`), Onest eyebrow labels. |
| Five Pillars | Numbered vertical list | 01–05. Silver numeral, section-weight title, 2–3 line body. |
| Egypt's Marine Conditions | 2-col desktop | Left: prose. Right: 3-bullet spec block (environment, differentiator, coverage). |
| Closing Invitation | Centered | CTA → `contact.html` |

### `services.html`

**Schema:** Service list + BreadcrumbList
**Title:** `Yacht Protection & Detailing Services | AquaLayer™`

| Section | Layout | Key details |
|---|---|---|
| Hero | Full-viewport | H1: "THE CLEAN · CORRECT · PROTECT SYSTEM." Hull cross-section gradient placeholder. |
| 6 Disciplines Grid | 3×2 / stacked mobile | Cards link to each service page. Silver numeral, title, one-line benefit, ghost "Learn more →". |
| Oxidation Diagnostic | Full-width dark panel | "Which level is your hull?" L1/L2/L3 → yacht-detailing.html anchors. |
| Packages | 3-col cards | Wash & Wax · Polish & Protect · AquaLayer Package. Oxidation tag, scope bullets, no price. |
| Protection Timeline | Full-width scrubber | Drag: Wax [3–9mo] → Ceramic [12–24mo] → PPF [36–60mo]. Exact figures only. |
| Closing Invitation | Centered | CTA → `contact.html` |

### Service page template (×6)

**Files:** `services/marine-ceramic-coating.html`, `marine-ppf.html`, `gelcoat-correction.html`, `yacht-detailing.html`, `marine-tint.html`, `teak-and-interior-care.html`
**Schema:** Service + Offer + FAQPage + BreadcrumbList
**Title formula:** `[Service] in Egypt | AquaLayer™`
**Shared stylesheet:** `service-page.css`

| Section | Layout | Key details |
|---|---|---|
| Hero | Full-viewport | H1 = service name. Subhead = technical benefit. Breadcrumb: Home › Services › [Name] |
| What It Is / How It Works | 2-col / stacked mobile | Left: descriptive prose. Right: spec block — Target Zone, Exact Lifespan, Primary Defense. |
| What's Included | Single column, numbered | Step-by-step application process. Silver step numerals. |
| Condition Fit | 2-col or single | Oxidation level mapping, vessel types. |
| Mini-Gallery | 2-col before/after | Drag reveal. Ghost CTA: "View full gallery →" → `/gallery.html` |
| FAQ Snippet | Accordion (2–3 Qs) | FAQPage schema. Smooth expand/collapse via `core.js`. |
| Closing Invitation | Centered | CTA → `../contact.html` |

**`yacht-detailing.html` extra:** Three package cards with `id="package-1"`, `id="package-2"`, `id="package-3"` anchors — targeted by the Oxidation Diagnostic on `services.html`.

### `gallery.html`

**Schema:** ImageObject per case study + BreadcrumbList
**Title:** `Yacht Protection Results — Before & After | AquaLayer™`

| Section | Layout | Key details |
|---|---|---|
| Hero | Compact | H1: "Yacht Protection Results." |
| Filter Bar | Sticky below nav | Service filter + Oxidation Level filter. JS filters by `data-service` + `data-level` attrs. |
| Case Study Grid | 2-col / 1-col mobile | Each: vessel label, drag reveal, spec line, caption. |
| Closing Invitation | Centered | CTA → `contact.html` |

### `faq.html`

**Schema:** FAQPage (all Q&As) + BreadcrumbList
**Title:** `Marine Protection FAQ | AquaLayer™`

| Section | Layout | Key details |
|---|---|---|
| Hero | Compact | H1: "Technical Responses." Subhead: "Honest claims. Clear data. No overpromises." |
| Group 1 | Full-width accordion | PROTECTION TYPES & LIFESPAN — 4–5 Qs. |
| Group 2 | Full-width accordion | THE INSPECTION & PROCESS — 3–4 Qs. Waterline above. |
| Group 3 | Full-width accordion | MATERIALS, MAINTENANCE & PRICING — 3–4 Qs. Waterline above. |
| Closing Invitation | Centered | CTA → `contact.html` |

### `contact.html` — Pearl page

**Schema:** ContactPage + LocalBusiness + BreadcrumbList
**Title:** `Book a Yacht Inspection | AquaLayer™`
**Body class:** `page-pearl` (background: `--pearl-gelcoat`, text: `--abyss-navy`)

| Column | Content |
|---|---|
| Left — Concierge Panel | Eyebrow: BOOK AN INSPECTION (Onest, `--abyss-navy`). H1: "Keep every vessel looking *newer*, longer." (*newer* set in Manier italic). Email · Phone · Service Regions. WhatsApp link · Instagram link. |
| Right — Form | Name · Phone · Email · Vessel Type (select: Yacht / Motor boat / Sailboat / Jet ski / Other) · Marina/Location (select: El Gouna / Hurghada/Red Sea / North Coast / Ain Sokhna / Alexandria / Berthed elsewhere) · Message textarea. Submit: `.btn-request` full-width `--abyss-navy` button "Request Inspection". Formspree `action`. On success: form replaced by "Inspection requested." in Manier italic. |

Nav: `--abyss-navy` text on `--pearl-gelcoat` background. Footer: pearl-ground variant.

---

## 5. Signature Interactions

### The Settle (Home hero, fires once per session)

3-beat sequence, ~1.6s total:
1. `t=100ms` — Waterline draws left→right (`scaleX(0→1)`, 900ms)
2. `t=300ms` — Gloss pass sweeps hull gradient (`translateX(-100%→100%)`, 800ms, opacity flicker)
3. `t=600ms` — Wordmark + headline rise 18px and fade in (700ms) → subhead (500ms) → CTA (400ms)

`sessionStorage` flag skips sequence on revisit.

### The Gloss Pass (all dark pages)

`::before` pseudo-element, linear-gradient mask, `translateX` sweep. IntersectionObserver at `threshold: 0.3`, fires once per element. Duration: `var(--duration-slow)`.

### Scroll Reveals (all pages, `.js-reveal`)

IntersectionObserver at `threshold: 0.15`. Initial: `opacity: 0; transform: translateY(18px)`. Resolved: `opacity: 1; transform: translateY(0)` over `var(--duration-mid)`. Child stagger: 80ms `transition-delay` increments.

### Before/After Drag Reveal

CSS `--split` custom property drives `clip-path` on `.reveal-after`. `pointermove` (unified mouse + touch) updates the property. Waterline is the drag handle (1px silver vertical). Container has explicit `aspect-ratio: 16/9` (CLS-safe). ~30 lines vanilla JS in `core.js`.

### Protection Timeline Scrubber (`services.html`)

CSS `--progress` var drives silver-gloss bar width. Drag or tap-to-snap. Three threshold labels (Wax / Ceramic / PPF) activate at 0% / 38% / 75%. ~40 lines in page-specific inline `<script>`.

### Accordion (FAQ + service pages)

`aria-expanded` toggle, `hidden` attribute, `max-height` CSS transition. `+` icon rotates to `×`. Managed by `core.js`.

### Settled Nav

`scroll` event (`passive: true`) adds `.nav--settled` class after 80px. CSS transitions from transparent → `rgba(2,21,35,0.92)` + `backdrop-filter: blur(12px)`.

---

## 6. SEO, Schema & Performance

### Schema per page

| Page | Types |
|---|---|
| `index.html` | Organization, WebSite, LocalBusiness (service-area), BreadcrumbList |
| `about.html` | AboutPage, Organization, BreadcrumbList |
| `services.html` | Service (list), BreadcrumbList |
| Service pages | Service, Offer, FAQPage, BreadcrumbList |
| `gallery.html` | ImageObject (per case), BreadcrumbList |
| `faq.html` | FAQPage, BreadcrumbList |
| `contact.html` | ContactPage, LocalBusiness (NAP), BreadcrumbList |

`LocalBusiness` NAP: `hello@aqualayereg.com` · `+20-1055-9900-55` · service-area: El Gouna, Hurghada, Ain Sokhna, North Coast, Alexandria, Red Sea marinas.

### Every page `<head>` includes

- `<link rel="canonical">`
- `og:type`, `og:title`, `og:description`, `og:image`, `og:url`
- `twitter:card` (summary_large_image)
- `<meta name="robots" content="index, follow">`

### Performance targets: LCP < 2.5s · INP < 200ms · CLS < 0.1

| Target | Strategy |
|---|---|
| LCP | Fonts self-hosted WOFF2, preloaded in `<head>`. Hero LCP element = H1 text (no image dependency). `font-display: swap`. |
| CLS | Explicit `width`/`height` on all `<img>`. `aspect-ratio` on slider containers. Fixed nav height (72px). Fonts preloaded (no FOUT reflow). |
| INP | `core.js` loaded with `defer`. Scroll listener `passive: true`. IntersectionObserver replaces polling. `pointermove` for drag. No heavy libraries. Target: < 12KB JS minified. |

### `robots.txt`
```
User-agent: *
Allow: /
Sitemap: https://aqualayereg.com/sitemap.xml
```

### `sitemap.xml`
All 15 V1 URLs. Priority: `1.0` home/contact · `0.8` service pages · `0.7` services hub/about · `0.6` gallery/faq.

---

## 7. PENDING Items (flagged before launch)

| Item | Status | Action needed |
|---|---|---|
| Palette hex values | ✅ Confirmed 2026-06-19 | `--abyss-navy: #021523` · `--pearl-gelcoat: #F5F1E9` · `--liquid-silver: #B7BEC5` |
| Fonts | ✅ Confirmed 2026-06-19 | Manier (Trial) + Google Sans (OFL) + Onest (OFL). Source: `/Desktop/NORD/PROJECTS/AQUALAYER/RC/Fonts/`. Convert to WOFF2. |
| Manier web license | ⚠️ Requires action before launch | Trial OTF files cannot be used in production web deployment without a commercial license. Purchase web license from the Manier foundry before going live. |
| Contact email | ⚠️ Pending | Confirm `hello@` vs `book@`. Currently set to `hello@aqualayereg.com` everywhere. Must match Google Business Profile NAP exactly. |
| Imagery | ⚠️ Pending | Supply clean, text-free, high-res photography (export from `.ai` source); confirm web-use licensing. All image slots currently use Abyss gradient + gloss placeholders. |
| Formspree account | ⚠️ Pending | Create account at formspree.io, get form endpoint URL, paste into `contact.html` form `action` attribute. |

---

## 8. What Is NOT in V1 Scope

Per master spec `[V2]` and `[V3]` tags — explicitly excluded:
- Location pages (`/locations/*`)
- Resources/articles hub (`/resources/*`)
- Oxidation Self-Check tool (`/tools/oxidation-check`)
- Protection Lifespan Estimator (`/tools/protection-lifespan`)
- Arabic (ar-EG) mirror
- Vessel Protection Passport (backend, V3)
- Service × location combo pages

---

*End of design spec. Approved 2026-06-19. Proceed to implementation planning via writing-plans.*
