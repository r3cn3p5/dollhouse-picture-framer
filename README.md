# The Miniature Framer

A tiny, self-contained web app for designing **3D-printable picture frames for dolls houses**. Tweak the dimensions, pick a moulding style, and download a ready-to-print STL — all in the browser, nothing uploaded.

👉 Open `index.html` in any modern browser. No build step, no server, no dependencies to install.

## Features

- **Parametric frame** — set the opening size, border width, and depth in millimetres
- **Moulding styles** — Flat, Beveled, or Stepped cross-section profiles
- **Picture rebate** — optional recessed lip on the back so a photo + backing sit flush and won't fall through the front
- **Scale helper** — enter a real-world picture size (inches/cm) and pick a dolls-house scale (1:12, 1:16, 1:24, 1:48); the opening is set for you
- **Live preview** — front view and printed-orientation cross-section, plus outer size, material volume, and estimated filament usage
- **Watertight STL export** — binary STL with mitred corners, verified manifold and correctly oriented, so slicers print it without repair

## How the model is built

The moulding cross-section is swept around a rectangular path using concentric rectangle offsets. This produces proper 45° mitred corners automatically and keeps the solid watertight.

## Printing tips

- Print **flat on the bed, face up**.
- Flat and Stepped profiles need no supports; Beveled has only a mild overhang.
- Glue the picture into the rebate from behind.

## Notes

- Two fonts load from Google Fonts, so the first open needs an internet connection. Everything else — including STL generation — runs fully offline.
