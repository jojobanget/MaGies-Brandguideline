# MaGies Brand Guideline

**MaGies** (Madani Strategies) is a consultancy helping corporations align with nature.  
Tagline: *Connecting Growth to Community Impact*

This repository contains the complete brand guideline for MaGies. It is the single source of truth for all visual and communication decisions. Designers and contributors must read and follow every section before producing any brand asset.

---

## Repository Structure

```
magies-brand-guideline/
├── README.md                          ← You are here
├── assets/
│   └── MaGies_Logo_Source.png         ← Source logo file (see note below)
└── guidelines/
    ├── 01-font-system.html            ← Typography: DM Sans + Inter
    ├── 02-color-palette.html          ← Color system extracted from logo
    ├── 03-logo-usage.html             ← Logo variants, clear space, do's & don'ts
    ├── 04-typography-system.html      ← Type scale, weights, pairing rules
    ├── 05-tone-of-voice.html          ← Voice pillars, bilingual rules, before/after
    ├── 06-layout-grid.html            ← Document (A4/Letter) and slide (16:9) grids
    ├── 07-imagery-style.html          ← Photography, illustration, data viz rules
    ├── 08-stationery-applications.html← Letterhead, email signature, presentation
    └── 08b-business-card-final.html   ← Business card final design (front & back)
```

To view any section, download the file and open it in a browser.

---

## Designer Briefing

### What this document gives you
All creative decisions have been made. Your role is to execute them in production-ready files. Do not introduce new colors, fonts, or graphic styles not defined in this guideline.

### Files you must produce

| # | File | Format | Based on |
|---|------|--------|----------|
| 1 | Logo — Color version | SVG + PNG transparent | `03-logo-usage.html` |
| 2 | Logo — Hybrid version (white text) | SVG + PNG transparent | `03-logo-usage.html` |
| 3 | Business card — Print ready | PDF (front + back, 3mm bleed) | `08b-business-card-final.html` |
| 4 | Letterhead | Google Docs template (.gdoc) | `08-stationery-applications.html` |
| 5 | Presentation master | Google Slides (.gslides) | `06-layout-grid.html` + `08-stationery-applications.html` |
| 6 | Email signature | HTML snippet for Gmail | `08-stationery-applications.html` |

### Critical notes on the logo

The source file in `/assets/` is a JPEG saved as PNG. It does **not** have a true transparent background. You must:

1. Obtain the original vector file (AI or SVG) from the logo creator
2. Export two versions: Color (original) and Hybrid (globe color + white wordmark text)
3. Replace the source file in this repo with the correct SVG once obtained

### Key brand decisions (summary)

| Element | Decision |
|---------|----------|
| Primary scheme | **Light** — Off-White and White dominant |
| Heading font | **DM Sans** SemiBold 600 |
| Body font | **Inter** Regular 400 |
| Primary color | Deep Navy `#072245` |
| Accent 1 | Ocean Blue `#488DAE` |
| Accent 2 | Forest Teal `#70B49A` |
| Logo on light bg | Color version (globe + navy text) |
| Logo on dark bg | Hybrid version (globe + white text) |
| Business card graphic | Organic wave lines — Option D |
| Slide format | 16:9 · 1920 × 1080px |
| Document format | A4 primary · Letter for international clients |

---

## Contributing

- **Do not edit** guideline HTML files directly. Raise a discussion first.
- **Do not add** new fonts, colors, or graphic styles without approval from MaGies.
- All production files (PDFs, templates, exports) go in a `/deliverables/` folder once completed.
- Use clear commit messages: `add: business card PDF`, `fix: logo clear space rule`, `update: email signature HTML`.

---

## Contact

For questions about this guideline, contact the MaGies team at **name@magies.id**
