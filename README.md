# Ishika Tyagi: portfolio

Single-page portfolio for Ishika Tyagi, CRC-certified medical coder (HCC, RxHCC, ICD-10-CM, chart auditing) at CorroHealth. Same design system as [shaguntyagi.tech](https://shaguntyagi.tech).

Live: https://ishiityagi-medicalcoder.github.io/PORTFOLIO/

## Sections

- **Hero:** her name in Instrument Serif, letter by letter, an ECG trace drawing across chart-paper grid, and her photo as a hanging ID badge.
- **Code ticker:** the ICD-10-CM codes from the sample chart.
- **Work:** a scroll-lit statement and three roles: coder, auditor, clinician.
- **How a chart becomes a risk score:** pinned on phones and desktop. A progress note gets highlighted (Read), codes come out (Code), codes link to HCCs (Map), then an Audited stamp and a supported-diagnoses bar (Audit).
- **Read a chart with me:** pinned like the story on phones and desktop; scrolling steps through each line before the page moves on. An interactive sample assessment and plan with ICD-10-CM codes, CMS-HCC V28 categories (payment year 2026) and MEAT evidence. Illustrative, not patient data.
- **Journey:** alternating timeline with a spine that fills on scroll: M.S. Heritage School (Class 10 2018, Class 12 2020), B.Pharm at MIET (2020 to 2024), CorroHealth (2023 to now).
- **Skills** with a draggable 3D sphere, **Credentials**, **Contact**.

Years of experience and tenure are calculated from Oct 2023 in the browser, so they stay current.

## Files

```
index.html           the page and its small script
css/site.css         design system (same as shaguntyagi.tech)
css/her.css          her layer: clinical palette, serif, ECG, badge, pinned chart
js/motion-fx.js      smooth scroll, reveals, pinned scenes
js/fx3d.js           3D skills globe
fonts/bricolage.woff2
media/               portraits
og.jpg               link preview (1200 x 630)
```

No build step. Without WebGL or with reduced motion, all content still shows; the 3D simply doesn't load.

## Preview

```bash
python -m http.server 8000
# open http://localhost:8000
```

## Deploy (GitHub Pages)

Settings → Pages → Deploy from a branch → `main`, `/ (root)`. Upload everything above, keeping the folders.

## Editing

- Text: `index.html`, sections by `id` (`work`, `story`, `chart`, `journey`, `skills`, `credentials`, `contact`).
- Chart sample: the `DX` array in the script at the bottom of `index.html`.
- Résumé: the Google Drive link in the hero.

Designed and built by [Shagun Tyagi](https://shaguntyagi.tech).

On phones the top menu becomes a bottom dock, as on shaguntyagi.tech.
