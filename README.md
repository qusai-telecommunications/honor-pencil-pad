# Honor Notes — Pressure-Gated Pencil Pad

An offline-ready, multi-page notes and drawing web app built specifically for the **Honor Choice Pencil** (and similar styluses that report non-zero hover pressure such as `~0.16–0.28` while hovering and `~0.50+` on nib contact).

## Highlights

- **Notebooks Library & Cover Pages:** Create notebooks with custom cover colors, rename or edit covers anytime, and search instantly across notebook names and page topic headlines (e.g., `"Circuit"`).
- **Bordered Draw & Type Page Area:** Each page has a clearly bordered sheet containing a **Topic Headline**, movable **Text Blocks**, and a pressure-sensitive drawing canvas.
- **Smart White / Black Paper Mode:** Toggle **only** the bordered draw/type page between pure **White Paper (`#ffffff`)** and **Black Paper (`#000000`)** independently of the system UI theme:
  - Adaptive black/white ink and text flip cleanly between `rgb(0, 0, 0)` and `rgb(255, 255, 255)` with crisp vector edges (no anti-aliasing halos).
  - Fixed ink colors — including **pure green `rgb(0, 255, 0)`**, blue, red, amber, and cyan — stay their exact color in both modes.
- **System-Default UI Theme:** Toolbars, library, topics sidebar, modals, and the Pressure Gate drawer follow your tablet's Light/Dark system theme with high-contrast vanilla CSS (zero external CDN dependencies — works 100% offline).
- **Honor Choice Pencil Pressure Gate:** Default `0.32` start threshold (safely above `0.278` hover peaks), release hysteresis, velocity-adaptive stroke stabilization, pen-only palm rejection, and **2-step Hover/Touch Auto-Calibration**.
- **Saved on Your Device:** Automatic **IndexedDB** persistence plus 1-click **Save `<NotebookName>.honornotes.json`**, **Backup All**, **Open File**, and **PNG** export.

## Opening on Your Tablet (GitHub Pages)

Enable **GitHub Pages** in **Settings → Pages** (`Deploy from a branch` → `main` → `/ (root)`), then open `https://qusai-telecommunications.github.io/honor-pencil-pad/` in Chrome on your Honor tablet and tap **Add to Home screen**.
