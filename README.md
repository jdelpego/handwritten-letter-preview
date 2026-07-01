# ✍️ Letter Drafter

**See how your handwritten letter will look on real paper — before you pick up a pen.**

Letter Drafter is a single-file, browser-based tool for anyone who writes letters by hand (thank-you notes, handwritten direct mail, personal cards). Type your letter script, choose the paper, ink, and penmanship, and watch a realistic rendering appear on a true-size sheet. Then print it at exact dimensions and use it as a **write-along guide** — the on-screen line breaks and spacing are exactly what you'll replicate by hand.

![Letter Drafter — letter view](docs/screenshot-letter.png)

> **Try it live:** **[jdelpego.github.io/handwritten-letter-preview](https://jdelpego.github.io/handwritten-letter-preview/)** — or just open [`index.html`](index.html) in any browser. No install, no account, works offline.

---

## What it does

- **Live preview** — type on the left, see realistic handwriting appear on paper in real time.
- **Real penmanship** — 10 handwriting fonts (casual, neat, cursive) with seeded per-letter jitter, baseline drift, ink-into-paper blending, and optional pen-tremor texture, so it reads like ink, not type.
- **Paper stock** — A7 card, US Letter, 4×6 & 6×9 postcards, note card, or a custom size — rendered at true aspect ratio with white / ivory / kraft textures.
- **Ink** — black, blue, blue-black, or white (auto-suggested on kraft), across ballpoint / gel / fountain / pencil pen types and fine / medium / broad weights.
- **Ruled write-along guides** — ruled lines, dots, or grid locked to your line spacing, with an optional red margin rule. Print them to write along, or hide them for a clean look.
- **Envelope mode** — address the front: return address, centered recipient block, a perforated stamp, and a dated postmark. The envelope auto-sizes to match your stationery.
- **True-size output** — Print or Save-as-PDF at exact physical dimensions, export a high-res PNG, or copy a share link that reopens the exact letter and settings.
- **Multi-page** — long letters paginate automatically so the guide honestly shows where each page ends.

## Screenshots

| Envelope mode | Kraft + white ink |
|---|---|
| ![Envelope](docs/screenshot-envelope.png) | ![Kraft paper](docs/screenshot-kraft.png) |

## Printing at true size

The whole point is a 1:1 guide, so browsers fight you a little:

1. In the print dialog, set **Scale** to **100% / “Actual size”** (never “Fit to page”).
2. Set **Margins** to **None**.
3. For the most reliable result, **“Save as PDF”** and print that file at 100%.

Turn on the **calibration ruler** (Advanced settings) and hold a physical ruler to a test print to confirm the scale. Note: home printers can't lay down white ink, so *kraft + white* is a screen/design preview — for tracing, print the black-on-white guide instead.

## Keyboard shortcuts

| Key | Action |
|---|---|
| `R` | Shuffle the hand (re-roll the natural variation) |
| `G` | Cycle guide styles (ruled → dots → grid → off) |
| `Tab` | Toggle Letter / Envelope |

## How it works

Everything is one self-contained `index.html` — plain HTML/CSS/JS, no build step, no framework.

- Rendering is **layered DOM + CSS + SVG filters** (not a canvas draw), so text reflows natively — the on-screen line breaks are exactly what prints, which is what makes it a trustworthy guide.
- Realism comes from `mix-blend-mode: multiply` (ink darkens into the paper grain), OpenType contextual alternates, a seeded `mulberry32` PRNG for stable-but-natural per-letter jitter, and an optional `feTurbulence` + `feDisplacementMap` ink-edge filter.
- True-size printing uses real `in`/`mm` units plus a dynamically injected `@page` rule per paper size.
- Your letter and settings autosave to `localStorage` and encode into the URL hash for sharing.

## Fonts & offline use

Handwriting fonts load from Google Fonts (all OFL-licensed): Caveat, Kalam, Covered By Your Grace, Reenie Beanie, Patrick Hand, Shadows Into Light Two, Architects Daughter, Homemade Apple, Dancing Script, Cedarville Cursive. The core preview and printing work offline once the fonts are cached; **PNG/PDF export** lazy-loads two small libraries ([html-to-image](https://github.com/bubkoo/html-to-image), [jsPDF](https://github.com/parallax/jsPDF)) from a CDN, so those two buttons need a connection. To go fully offline, self-host the fonts as `woff2` and swap the Google Fonts `<link>` for a local `@font-face` block.

## Run locally

Just open the file:

```bash
open index.html          # macOS
```

Or serve it (needed only if you want clean share-link URLs):

```bash
python3 -m http.server 8777
# then visit http://localhost:8777
```

## License

Code: [MIT](LICENSE). Bundled font *references* are to OFL-licensed families served by Google Fonts (not redistributed here).
