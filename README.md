# Sun / Shade Mechanism

**Live demo:** https://olaborde.github.io/SunPathMechanism/

An interactive working model of a hand-cranked gear mechanism that sweeps a sun through a daily arc — morning, noon, evening. Designed as a companion to the physical 3D-printed build.

![Sun / Shade Mechanism Preview](https://img.shields.io/badge/status-live-success) ![Build](https://img.shields.io/badge/gears-3%3A1%20reduction-orange) ![Print](https://img.shields.io/badge/3D%20print-FDM%20ready-blue)

## The Sun / Shade project

![Sun and Shadow](assets/logo.png)

**Sun / Shade** is an interactive public art installation designed for [Lincoln Road Mall](https://en.wikipedia.org/wiki/Lincoln_Road), Miami Beach. It responds to the main things visitors need in the field: **thermal comfort** (shade), **infrastructure** (seating), and **experience** (playful, hands-on art).

The build turns a **40ft × 20ft** area into a shaded, colorful place where sun passes through translucent red, yellow, and blue acrylic so light patterns move on the ground. Interactive pieces include a **rotating sun sculpture** with a hand-crank **3:1 gear train** and shadow projection, LED-lit **sun benches**, a **stained-glass style tree** canopy, and **ground treatments** (pavers, lighting). The idea is to draw people during the hottest part of the day (roughly 11am–5pm) when foot traffic can drop off.

| Metric | Value |
|--------|--------|
| Footprint | 40ft × 20ft (~12m × 6m) |
| Max height | ~13ft (~4m) |
| Shade coverage | ~600 sq ft |
| Seating | 16–20 people |
| Interactive focus | Sun sculpture, shadow disc, gear mechanism (aligned with the model in this repo) |
| Design life | 10+ years (galvanized / powder-coated steel, outdoor-rated materials) |

*Complete build document (materials, cost breakdown, sequence, suppliers, maintenance):* **SunShade_Build** — full specification prepared April 2026. This repository’s web demo is a **digital working model** of the sun sculpture’s day-arc **gear behavior** (3:1 reduction, 16T pinion / 48T main gear), not the full site installation.

## What it does

Drag the rust-colored knob to turn the crank. The 16-tooth pinion rotates at 1:1 with your hand, meshed with the 48-tooth main gear at a 3:1 reduction. The arm extending from the main gear sweeps a smiling sun across an arc — rising in the east, peaking at noon, setting in the west, and disappearing below the horizon at night.

The digital clock display tracks the position: one full day = three crank rotations.

## The physical build

This web model maps directly onto a physical design printable on a Bambu Lab A1:

| Part | Method | Specs |
|------|--------|-------|
| Base plate | OpenSCAD | 200 × 130 × 4 mm, 64mm axle spacing |
| Main gear + arm | OpenSCAD | 48T · Module 2 · 90mm arm |
| Pinion + crank | OpenSCAD | 16T · Module 2 · 12mm knob |
| Axle pins | OpenSCAD | Ø5 × 20 mm press-fit |
| Sun disc | Tripo3D (AI) | Ø40 mm with rays + face |
| Backdrop | Tripo3D (AI) | 240 × 130 mm horizon silhouette |
| Foreground | Tripo3D (AI) | 240 × 80 mm tropical cutout |

Total print time: ~6 hours on an A1 with 0.2mm layer height.

## Tech

- **React 18** (UMD build via CDN)
- **Babel Standalone** for in-browser JSX compilation
- **Tailwind Play CDN** for utility classes
- **SVG** for the mechanism rendering
- **Pointer Events API** for unified mouse/touch drag

Single-file deployment — no build step. The entire app lives in `index.html`.

## Running locally

```bash
git clone https://github.com/olaborde/SunPathMechanism.git
cd SunPathMechanism
python3 -m http.server 8000
# open http://localhost:8000
```

Or just open `index.html` directly in a browser.

## Deployment

This repo is deployed via GitHub Pages from the `main` branch root. Any push to `main` updates the live site.

## License

MIT — do whatever. If you print one, send me a photo.

---

**Built by [Oz Laborde](https://github.com/olaborde) **
