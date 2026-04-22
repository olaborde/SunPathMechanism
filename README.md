# Sun Path Mechanism

**Live demo:** https://olaborde.github.io/SunPathMechanism/

An interactive working model of a hand-cranked gear mechanism that sweeps a sun through a daily arc — morning, noon, evening. Designed as a companion to the physical 3D-printed build.

![Sun Path Mechanism Preview](https://img.shields.io/badge/status-live-success) ![Build](https://img.shields.io/badge/gears-3%3A1%20reduction-orange) ![Print](https://img.shields.io/badge/3D%20print-FDM%20ready-blue)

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

**Built by [Oz Laborde](https://github.com/olaborde) · [Countify](https://countifybio.com)**
