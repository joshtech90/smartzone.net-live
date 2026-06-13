# Claude Design Prompt — Xiaomi 17 Ultra Review (Strict 1:1 Layout)

Upload all 48 images **plus the file `source-text-de.md`** from this folder, then paste everything between the dashes below into Claude Design.

---

I'm designing the **smartphone review template** for the new English version of smartzone.de — a 10+ year established German tech review site (formerly chinahandys.net) covering Android imports. We're launching internationally and this template will define the entire review article layout. Once we agree on the design, every UI element becomes a content field in our headless CMS, so be precise and complete.

This is a **1:1 reconstruction** of one specific real review (Xiaomi 17 Ultra). I'm uploading the exact images of the original article. Please use them in the **exact order, exact section, and exact gallery layout** described below. Do not invent your own image arrangement — match the source.

## Languages — important

- **Body text in the article (every section's prose, the verdict, pros/cons, comparison table for China-vs-Global, benchmark labels, etc.):** use the **German original text from the attached file `source-text-de.md`** verbatim, section by section. This file contains the real text from the live German review and is what makes the design feel realistic — correct text lengths, correct section heights, correct bar-chart data, correct word density. Do NOT translate it; do NOT replace it with English placeholder text; do NOT make up new text.
- **UI chrome (everything that is not article body text):** in **English**. This includes: breadcrumb labels, "Reading time", "Updated", "Tested for X weeks" badge, the verdict-card label "Verdict", "Best price at", "See all retailers", "Where to buy", "How we scored it", "How we test phones →", the author-bio role and bio sentence, "Affiliate disclosure", "Related reviews", buttons, tooltips, etc.
- **Specs label-row (Display / Chipset / RAM / Camera / Battery / Weight):** English labels, German values from the source file are fine.

So you'll see a design where the button says "Buy now" and the chrome says "Where to buy", but the actual review prose stays German. That's intentional and correct — we'll translate the body via our LLM pipeline once the design is approved; for now the German text gives us realistic layout.

## How to read the file names

Files use this convention: `{section}_gal{N}-cols{C}_img{I}.jpg`
- `section` = which article section the image belongs to (e.g. `02_design`)
- `gal{N}` = which gallery within that section (`gal1`, `gal2`, `gal3`)
- `cols{C}` = number of columns the gallery should render in (`cols2`, `cols3`, `cols4`, `cols5`)
- `img{I}` = order of the image inside the gallery (`img01` first, then `img02`, …)

Files named `{section}_single.jpg` are full-width single images, NOT in a gallery.

Example: `02_design_gal2-cols2_img03.jpg` = section "Design", gallery #2, render in 2 columns, this is image #3 in that gallery.

## Article structure to replicate exactly

### 1. Above the fold
- Breadcrumb: Home › Reviews › Xiaomi › Xiaomi 17 Ultra
- H1: **Xiaomi 17 Ultra Review**
- Kicker / subtitle: *The camera flagship that finally catches up*
- Author byline (small avatar, "By Joscha · Editor-in-Chief", date "Mar 3, 2026", "Updated Apr 2026", "14 min read", badge "Tested for 4 weeks")
- **Hero image, full-width:** `00_hero_single.jpg`

### 2. Verdict card (immediately below hero)
- Big score ring/circle: **94/100** (green ring; color logic: ≥90 green, 70–89 yellow, <70 red)
- Short verdict text: take the **first 2 sentences from the section "Testergebnis" in `source-text-de.md`** (German prose).
- Pros / Cons in 2 columns with ✓ and ✗ icons. Use the exact German text:
  - **Vorteile:** sehr vielseitiges Kamera-Setup · ausgezeichnete Portrait- und Zoom-Aufnahmen · sehr gute Stereolautsprecher · USB 3.2 mit 10 GBit/s · wasser-, staubdicht und top verarbeitet · schmale Display-Ränder · starke Akkulaufzeit · China-Version: alle Netzfrequenzen für Deutschland
  - **Nachteile:** brachialer Kamerahügel · Bildstabilisator klappert hörbar · kein rückseitiges Display (z.B. Xiaomi 17 Pro Max) · China-Version: keine eSIM · China-Version: Nur Englische Sprache · Global-Version: kleinerer Akku, kein UWB
- Primary CTA button (English UI): **Best price: €898 at TradingShenzhen →**
- Secondary text link (English UI): *See all retailers ↓*

### 3. Sticky deal bar
- Mobile: bottom-fixed bar with retailer logo + price + Buy button
- Desktop: floating pill in right rail or sticky at top-right when scrolling past the verdict card

### 4. Table of contents
- Collapsible on mobile, sticky next to content on desktop, highlights current section
- Items: China vs. Global · Design & Build · Display · Performance · Software · Camera · Connectivity · Battery · Verdict · Where to buy

### 5. Specs at a glance (card grid, 6 items)
- Display: 6.9" AMOLED, 2608×1200, 120 Hz
- Chipset: Snapdragon 8 Elite Gen 5
- Memory: 12/16 GB RAM, 512 GB / 1 TB
- Camera: 50 MP main + 200 MP zoom + 50 MP UW
- Battery: 6800 mAh
- Weight: 224 g
- Below the grid: link "View full specs ↓"

### 6. Body sections — STRICT image layout per section

> **Layout rule for every gallery below:** render images in the named order (`img01` first, then `img02`, …), in a clean grid using exactly the column count given (`cols2` = 2 columns wide, `cols3` = 3, etc.). Galleries fill horizontal space and wrap to the next row when columns are full. Images should be uniform tile size with consistent spacing, lightbox-clickable.

---

#### Section: **Xiaomi 17 Ultra China-Version vs. Globale Version**
- Heading from source.
- Use the comparison **table** from this section in `source-text-de.md` (rows: Akkukapazität, IP-Zertifizierung, Farbvarianten, Software, SIM-Karten, Netzfrequenzen, Kamera-Zubehör, Preis). Render as a 3-column responsive table: "Merkmal | 🌍 Globale Version | 🇨🇳 Chinesische Version" — exactly as in the source. Then the German prose paragraph that follows.
- No images in this section.

#### Section: **Design and build**
- Gallery 1 (3 columns, 3 images, portrait-orientation): `02_design_gal1-cols3_img01..03`
- Body text (from corresponding section in `source-text-de.md`) paragraph(s)
- Gallery 2 (2 columns, 4 images, landscape): `02_design_gal2-cols2_img01..04`
- Body text (from corresponding section in `source-text-de.md`)
- Gallery 3 (3 columns, 6 images, landscape — first 3 are the "black variant", second 3 are color variants): `02_design_gal3-cols3_img01..06`
- Body text (from corresponding section in `source-text-de.md`)
- Single image, full-width: `02_design_single.jpg`
- Sub-heading H3: *Xiaomi 17 Ultra Leica Edition* (text only — no extra image)
- Sub-heading H3: *What's in the box* (with single image right-aligned, max 300px wide): `03_lieferumfang_single.jpg`

#### Section: **Display**
- Single image, full-width: `04_display_single.jpg`
- Body text (from corresponding section in `source-text-de.md`)
- Gallery (4 columns, 4 images, portrait — UI screenshots): `04_display_gal1-cols4_img01..04`

#### Section: **Performance**
- Body text (from corresponding section in `source-text-de.md`)
- Gallery (5 columns, 5 images, portrait — benchmark screenshots): `05_performance_gal1-cols5_img01..05`
- **Below the gallery:** a horizontal benchmark bar chart component (HTML/CSS bars, NOT an image). The Performance section in `source-text-de.md` already contains the actual benchmark data — there are several charts in there: AnTuTu v10, Geekbench v6 (Single-Core, Multi-Core), 3DMark Wild Life Extreme, CPU Throttling. Render at least the **AnTuTu v10 chart** with the real values listed in the source (rows like "Xiaomi 17 Ultra: 2.813.763", "Vivo X300 Pro: 2.7M", etc.), with the Xiaomi 17 Ultra row visually highlighted. If space allows, design 2 of these bar charts side by side (e.g. AnTuTu + Geekbench Multi-Core).

#### Section: **Software**
- Body text (from corresponding section in `source-text-de.md`)
- Gallery (5 columns, 5 images, portrait — system UI screenshots): `06_software_gal1-cols5_img01..05`

#### Section: **Camera** (this is the largest section, with multiple sub-sections)

The camera section in the original review has **8 sub-sections**, each containing its own gallery. I'm uploading only **4 example sample images** (one each for Daylight, Low-light, Portrait, Selfie) so the design isn't bloated. For the other sub-sections, **render the same gallery layout but use placeholder image cards** — so the layout structure is fully visible.

Camera sub-sections in order:

1. **Camera overview** (intro paragraph + 4-column gallery, **8 images** in original — render as 8 placeholder cards in 4-column grid)
2. **Main camera — Daylight** (3-column gallery, **9 images** — use `sample_camera_01_main_day.jpg` as image #1, fill the other 8 slots with placeholder cards in same 3-column grid)
3. **Main camera — Low-light** (3-column gallery, **6 images** — use `sample_camera_02_main_night.jpg` as image #1, 5 placeholders)
4. **Telephoto / Zoom — Daylight** (4-column gallery, **12 images** — all placeholders)
5. **Telephoto / Zoom — Low-light** (4-column gallery, **8 images** — all placeholders)
6. **Portrait** (3-column gallery, **3 images** — use `sample_camera_03_portrait.jpg` as image #1, 2 placeholders)
7. **Ultrawide — Daylight** (3-column gallery, **6 images** — all placeholders)
8. **Ultrawide — Low-light** (3-column gallery, **6 images** — all placeholders)
9. **Selfies** (2-column gallery, **4 images** — use `sample_camera_04_selfie.jpg` as image #1, 3 placeholders)
10. Sub-heading H3: **Video** (text only, no gallery — possibly an embedded YouTube placeholder)
11. Sub-heading H3: **Camera verdict** with single image (right-aligned, max 300px square): `16_camera_verdict_single.jpg`

> Placeholder card style: a soft grey rounded rectangle with a small camera icon and the label "Sample image" — same dimensions as the real images would be in that gallery. This shows the layout intent without requiring all real photos.

#### Section: **Connectivity**
- Single image, full-width: `17_connectivity_single.jpg`
- Body text (from corresponding section in `source-text-de.md`)
- Gallery (5 columns, 5 images, portrait — connectivity test screenshots): `17_connectivity_gal1-cols5_img01..05`

#### Section: **Battery life**
- Body text (from corresponding section in `source-text-de.md`)
- Gallery 1 (2 columns, 2 images, portrait — PCMark battery results): `18_battery_gal1-cols2_img01..02`
- Body text (from corresponding section in `source-text-de.md`) on charging
- Gallery 2 (4 columns, 4 images, portrait — charging test screenshots): `18_battery_gal2-cols4_img01..04`

### 7. Score breakdown (after Battery section)
Heading: "How we scored it"
Horizontal bar chart of sub-scores (0–10 scale):
- Design & Build: 9.5
- Display: 9.5
- Performance: 9.5
- Camera: 10.0
- Software: 9.0
- Connectivity: 9.0
- Battery: 9.5

Below the bars: prominent link "How we test phones →" (links to methodology page — critical for E-E-A-T trust).

### 8. Final verdict block (large, distinguished from body)
- Big "Verdict" label
- Long-form verdict text (3–4 paragraphs):
  > "The Xiaomi 17 Ultra is a rocket. After several Ultra generations where Xiaomi couldn't quite catch the camera giants Oppo and Vivo, they've finally pulled it off. The mechanical lens makes it exceptional for portraits, the main sensor is huge, battery life is brutal, system speed is beyond reproach.
  >
  > Outside of an aging Bluetooth version and a so-so selfie cam, there's almost nothing to fault. The China version's English-only limitation may bother some users — but you save serious money and get a much better battery. The China version is our clear favorite.
  >
  > Personal note to Xiaomi's product team: why didn't the Ultra get the rear-display from the Xiaomi 17 Pro Max? With that, it would also have claimed the title for best selfie and vlogging phone in the world. Maybe in the Xiaomi 18 Ultra?"
- Score repeated next to the verdict
- Optional award badge slot ("Editor's Choice")

### 9. Where to buy block
- Heading: "Where to buy"
- Card grid or table, one row per retailer:
  - TradingShenzhen — China version 12/512 — €898 — [Buy]
  - TradingShenzhen — China version 16/1TB — €1,098 — [Buy]
  - Geekbuying — Global version 12/512 — €1,299 — [Buy]
  - Banggood — Global version 16/1TB — €1,499 — [Buy]
- Footer note "Last checked: today" + "Prices update automatically"

### 10. Affiliate disclosure
Small but visible block (just above or below "Where to buy"):
> "We may earn a commission if you buy through links on our site. This never affects our editorial verdict. Learn more →"

### 11. Author bio box (critical for E-E-A-T)
- Author photo (circle, ~80×80)
- Name + role: **Joscha — Founder & Editor-in-Chief**
- 2–3 line bio: "Reviewing smartphones for over 10 years. Founded smartzone in 2014 with a focus on Android imports from China. Tests every flagship hands-on."
- Social icons: X/Twitter, LinkedIn, YouTube
- Link: "All articles by Joscha →"
- Right side of the box: "How we test phones →" (links to methodology page)

### 12. Related reviews
- 3–4 cards at the very bottom, each with: image, title, small score badge, date
  - "Xiaomi 17 Review · 91"
  - "Oppo Find X9 Pro Review · 91"
  - "Xiaomi 15 Ultra Review · 90"

---

## Style direction
Modern, premium, content-first — think The Verge × Tom's Guide × MKBHD-style clean editorial. Generous whitespace, strong typography, no sidebars (full-width article column with optional sticky right rail for ToC and deal pill on desktop). No pop-ups, no newsletter modals, no banner ads in the article (we monetize via affiliate links only). Mobile-first responsive — most readers are on phones. Light theme primary, but design with dark-mode in mind.

## What NOT to do
- Do NOT change the gallery layouts (column counts and image counts are fixed by the source).
- Do NOT mix images between sections — each image belongs to its named section only.
- Do NOT add a sidebar with related posts, ads, or "most read" widgets in the article body.
- Do NOT add a comments section in v1.

## Deliverables I want to see
1. The full article page in **mobile** breakpoint
2. The full article page in **desktop** breakpoint
3. The author bio box as a standalone component
4. The sticky deal bar in both states (mobile bottom bar, desktop floating pill)
5. The score ring component in 3 variants (90+, 70–89, <70)
6. A retailer row component (logo + storage badge + price + Buy button)
