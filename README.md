# Pixel Art PWA

**Pixel Art PWA** is an installable, offline-ready, privacy-first pixel art editor designed for classrooms, students, and staff. Built with vanilla HTML, CSS, and JavaScript with zero external dependencies, it runs 100% locally in the browser—supporting layers, frame-by-frame animation, sprite sheet exports, and automatic local saving.

Developed by Mike Young for the **DeForest Area School District** using **Gemini** and **Claude**.

---

## Features

### Drawing & Editing Tools
* **Pencil (`B`):** Crisp 1px pixel placement.
* **Circular Paint Brush (`P`):** Adjustable circular pixel brush (1–12px) with live grid preview.
* **Blur Brush (`U`):** Softens colors with adjustable size, strength (10–100%), and optional alpha-blended edges.
* **Eraser (`E`):** Transparent pixel erasing (also accessible anytime via **Right-Click**).
* **Fill Bucket (`G`):** Contiguous flood fill.
* **Shapes & Lines:** Bresenham Line, Rectangle, and Ellipse tools with **Outline**, **Filled**, and **Filled + Outline** styles plus adjustable thickness (1–6px).
* **Pixel Text Tool:** Stamp crisp pixel text using system Sans-Serif, Serif, Monospace, or Display fonts (8–48px) with Bold, Italic, Underline, and Strikethrough toggles.
* **Cut & Move Selection:** Drag to cut a rectangular region, drag to reposition it, and press **Enter** to place (or **Esc** to cancel).
* **Crop & Live Canvas Handles:** Dedicated Crop tool plus 8 always-available outer edge/corner handles to crop or expand the canvas on the fly.
* **Eyedropper (`I`):** Sample any visible color directly from the canvas.

### Layers & Animation
* **Multi-Layer Support:** Up to 12 layers per frame with visibility toggles, per-layer opacity (0–100%), inline renaming, drag-and-drop reordering, duplication, and Merge Down.
* **Animation Timeline:** Create up to 24 animation frames with Play/Pause preview, adjustable playback speed (1–24 FPS), **Onion Skin** overlay, drag-and-drop frame reordering, and one-click horizontal **Sprite Sheet PNG** export.

### Canvas, Import & Export
* **Flexible Grid Sizes:** Quick presets (`16×16`, `24×24`, `32×32`, `48×48`, `64×64`) or custom dimensions from `4×4` up to `128×128`.
* **Resampling Methods:** Resize artwork using **Nearest Neighbor**, **Linear (Bilinear)**, or **Cubic (Bicubic)** interpolation.
* **Viewport & Themes:** `1×` to `8×` zoom with scrollable stage, toggleable grid lines, hover pixel-target preview, Light/Dark themes, and 40-step Undo/Redo history.
* **PNG Import & Export:** Export crisp upscaled PNGs (**Download PNG**) or reload saved artwork (**Load PNG**)—automatically detecting native grids and integer-upscaled exports.
* **Local Autosave:** Work and preferences are automatically saved to `localStorage` so drawings survive accidental refreshes.

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `B` | Pencil (1px) |
| `P` | Circular Paint Brush |
| `U` | Blur Brush |
| `E` | Eraser |
| `G` | Fill Bucket |
| `I` | Eyedropper |
| `Ctrl/Cmd + Z` | Undo |
| `Ctrl/Cmd + Shift + Z` or `Ctrl/Cmd + Y` | Redo |
| `Enter` | Commit active Cut & Move selection or Crop box |
| `Esc` | Cancel active Cut & Move, Crop, resize handle drag, or close About modal |

---

## Project Structure

```text
pixelartpwa/
├── index.html            # Complete self-contained application (HTML, CSS, JS)
├── manifest.webmanifest  # Progressive Web App manifest
├── sw.js                 # Offline-first Service Worker (app shell caching)
├── icon.svg              # Vector & maskable PWA icon
├── PRIVACY.md            # Local-first privacy policy
├── README.md             # Project documentation
└── LICENSE               # MIT License
```

---

## Running Locally & Installing as a PWA

Because **Pixel Art PWA** has zero build steps or external dependencies, you can run it directly from any static web server:

1. Clone or download this repository:
   ```bash
   git clone https://github.com/myoung325/pixelartpwa.git
   cd pixelartpwa
   ```
2. Serve the directory over `localhost` (required for Service Worker registration and PWA installation):
   ```bash
   # Using Python 3
   python3 -m http.server 8000

   # Or using Node.js
   npx serve .
   ```
3. Open `http://localhost:8000` in your browser.
4. Click **Install App** in the top bar (or use your browser's address bar install icon) to install it as a standalone offline app.

*(You can also deploy the files directly to GitHub Pages or any static HTTPS host.)*

---

## Privacy & Security

**Pixel Art PWA** is built to be 100% local and classroom-safe:
* **Zero uploads or servers:** All drawing, importing, and PNG exporting happen exclusively in browser memory.
* **Zero external requests:** No third-party fonts, CDNs, analytics, cookies, or tracking scripts.
* **Local-only storage:** Only `localStorage` (for autosave) and Cache Storage (for offline PWA launch) are used on your device.

See [PRIVACY.md](./PRIVACY.md) for full details.

---

## License

This project is licensed under the **MIT License**. See [LICENSE](./LICENSE) for details.
