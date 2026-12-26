# Honor Choice Pencil Pad

A standalone, multi-page, pressure-gated drawing and note-taking web app built specifically for the **Honor Choice Pencil** (and similar styluses that report non-zero hover pressure such as `~0.16` while hovering and `~0.50+` on nib contact).

## Features

- **Pressure-Threshold Gate (`0.28` default):** Ignores hover input below the threshold and smoothly rescales contact pressure to `0–100%`.
- **Release Hysteresis (`0.04` default):** Prevents broken/dashed strokes when pressure fluctuates near the boundary (can be set to `0.00` for strict single-threshold mode).
- **Pen-Only Palm Rejection:** Filters to `pointerType === 'pen'` by default (toggleable in settings).
- **Multi-Page Notebook:** Add, switch, duplicate, and delete pages via the bottom navigation bar and thumbnail overview; per-page undo/redo (including undoable clear); automatic local browser save; and single-page or all-page PNG export.
- **Live Telemetry & 2-Step Calibration:** Inspect raw vs. normalized pressure in real time or sample your pencil's exact hover and light-touch values to auto-set the threshold.
- **Anti-Glitch Rendering:** Cached paper layer, `requestAnimationFrame` compositing, velocity-adaptive stroke stabilization to reduce diagonal wobble, and teleport-jump rejection.
- **Studio Tools:** Variable-width pen, highlighter, eraser, blank/dot/ruled paper, and light/dark theme support.

## Opening on Your Tablet (GitHub Pages)

Enable **GitHub Pages** in your repository **Settings → Pages** (Source: `Deploy from a branch`, Branch: `main`, Folder: `/ (root)`), then open the live URL in Chrome on your Honor tablet and optionally tap **Add to Home screen**.
