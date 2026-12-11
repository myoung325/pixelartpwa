# Pixel Art PWA

**Pixel Art PWA** is an installable, offline-ready, privacy-first pixel art editor designed for classrooms, students, and staff. Built with vanilla HTML, CSS, and JavaScript with zero external dependencies, it runs 100% locally in the browser—supporting layers, frame-by-frame animation, sprite sheet exports, and automatic local saving.

Developed by Mike Young for the **DeForest Area School District** using **Gemini** and **Claude**.

**Use it now:** [https://myoung325.github.io/pixelartpwa/](https://myoung325.github.io/pixelartpwa/)

---

## Install the App

No download or account is needed. Install it straight from the browser:

1. Visit **[https://myoung325.github.io/pixelartpwa/](https://myoung325.github.io/pixelartpwa/)** in Chrome or Edge (including on Chromebooks).
2. Click **Install App** in the top bar, or the install icon in the browser's address bar.
3. Launch **Pixel Art PWA** from your app launcher, Start menu, or desktop like any other app. Once installed, it works offline.

*On iPhone or iPad, open the link in Safari, tap **Share**, then **Add to Home Screen**.*

---

## Features

### Drawing & Editing Tools
* **Pencil (`B`):** Crisp 1px pixel placement.
* **Circular Paint Brush (`P`):** Adjustable circular pixel brush (1–32px) with live grid preview.
* **Blur Brush (`U`):** Softens colors with adjustable size, strength (10–100%), and optional alpha-blended edges.
* **Eraser (`E`):** Adjustable size from a single 1px pixel up to a 32px round eraser, with live grid preview (also accessible anytime via **Right-Click**).
* **Fill Bucket (`G`):** Contiguous flood fill.
* **Shapes & Lines:** Bresenham Line, Rectangle, and Ellipse tools with **Outline**, **Filled**, and **Filled + Outline** styles plus adjustable thickness (1–6px). Hold **Shift** while dragging for a perfect circle or square, or to snap lines to horizontal, vertical, or 45°.
* **Arrows:** Check **Arrowhead** in the Line tool's options to draw arrows, with adjustable head size (2–16px), head angle (15–60°), and **Lines** (open V) or **Filled** (solid triangle) heads.
* **Pixel Text Tool:** Stamp crisp pixel text using system Sans-Serif, Serif, Monospace, or Display fonts (8–48px) with Bold, Italic, Underline, and Strikethrough toggles.
* **Copy & Paste:** `Ctrl+V` pastes an image from the clipboard (a screenshot, or a picture copied from a web page or another app) as a movable selection, shrinking it to fit if it's bigger than the canvas. `Ctrl+A` selects the whole layer; `Ctrl+C` / `Ctrl+X` copy or cut the selection, or with nothing selected `Ctrl+C` copies the whole picture, ready to paste into Google Docs, Slides, or any other app (enlarged with sharp pixels). Pasting the app's own copy back in restores the exact pixels.
* **Cut & Move Selection:** Drag to cut a rectangular region, drag to reposition it, rotate or flip just that selection, and press **Enter** to place (or **Esc** to cancel).
* **Crop Tool:** Drag a crop box (adjust its edges and corners), then **Apply Crop**. Eight always-available outer edge/corner handles also crop or expand the canvas on the fly.
* **Resize Tool:** Size presets or exact dimensions, with Nearest, Bilinear, or Bicubic resampling. Applies to every layer and frame.
* **Rotate & Flip Tool:** Rotate 90° left/right or 180°, or flip horizontally/vertically, for the whole picture (all layers and frames).
* **Eyedropper (`I`):** Sample any visible color directly from the canvas.

### Colors
* **Basic palette:** A Paint-style 7-column palette: black, 50% gray, white, light and dark gray, brown, and tan; the rainbow (red, orange, yellow, green, blue, indigo, violet); and a lighter version under each rainbow color.
* **Custom colors row:** A fourth row holds up to 7 colors you've used that aren't in the palette (from the Custom picker, eyedropper, or Advanced shades). By default (**Replace**), click a custom slot and the next color you pick replaces it; with no slot selected, new colors fill the next empty slot. Empty **+** slots open the color picker and fill that exact slot. Switch **Custom Row** to **Shift** in Settings to have new colors added on the left with older ones shifting right. Custom colors are remembered in this browser.
* **Advanced mode:** Flip the Colors section to **Advanced** to get rows of darker/lighter and duller/more vivid shades of the selected color, plus a hue slider. Picking a shade keeps the base color, so you can explore without the rows drifting.

### Layers & Animation
* **Multi-Layer Support:** Up to 12 layers per frame with visibility toggles, per-layer opacity (0–100%), inline renaming, drag-and-drop reordering, duplication, and Merge Down.
* **Animation Timeline:** Toggle the **Animation** (film strip) button in the toolbar to show or hide the timeline. Create up to 24 animation frames with Play/Pause preview, adjustable playback speed (1–24 FPS), **Onion Skin** overlay, drag-and-drop frame reordering, one-click horizontal **Sprite Sheet PNG** export, and **Animated PNG** (APNG) export: a lossless, looping animation that keeps full transparency and plays in any modern web browser. (Google Slides and PowerPoint show only its first frame; convert with a tool like ffmpeg if needed.)

### Projects (`.pixart` files)
* **Project name:** The name box at the top (left of Undo) names saved projects (`My Robot.pixart`), downloaded PNGs (`My Robot.png`), and sprite sheets, and shows in the window title. It's saved inside the project and restored when you reopen it.
* **New:** Start a fresh drawing (pick a size and background) with one layer and one frame. The dialog starts from the **New canvas size** and **New canvas background** set in Settings, which the app also uses the very first time it starts. It's undoable, and the dialog offers to save the current drawing first.
* **Save (`Ctrl+S`):** Saves everything, including all layers, animation frames, canvas size, background, and playback speed, to a single `.pixart` file. In Chrome and on Chromebooks, Save remembers the file and updates it in place; **Shift+click** or `Ctrl+Shift+S` saves a copy under a new name.
* **Open (`Ctrl+O`):** Opens `.pixart` projects with everything intact, or a PNG/image as a new single-layer drawing. Opening is undoable too.
* **Double-click to open:** Once Pixel Art PWA is installed, `.pixart` files open straight into the app from the Files app or Google Drive.

### Canvas, Import & Export
* **Flexible Grid Sizes:** New drawings start at `32×32`. Quick presets (`16×16` up to `512×512`) or custom dimensions from `4×4` up to `512×512` are in the Resize tool. Large images opened from a file are scaled to fit 256 px; pasted images shrink to fit the canvas.
* **Canvas Background:** Set from the Colors section: start on **White** (default), **Black**, a **Custom** color, or **Transparent**. The background sits beneath every layer and frame, so onion skinning and the eraser work naturally, and it is included in PNG and sprite sheet exports unless set to Transparent.
* **Resampling Methods:** Resize artwork using **Nearest Neighbor**, **Linear (Bilinear)**, or **Cubic (Bicubic)** interpolation.
* **Viewport & History:** true-size zoom from `0.5×` (half size, for viewing big canvases) and `1×` (actual pixels) up to `64×` (capped so the canvas stays at most 4,096 screen pixels across) in the info bar above the canvas, with a **Fit** button that shows the whole canvas (applied automatically for new canvases, resizes, rotations, and loaded PNGs) and a scrollable stage, plus Undo, Redo, and two-step Clear Canvas buttons in the top bar (up to 40 steps; very large drawings with many layers keep fewer steps so Chromebooks don't run out of memory).
* **Settings:** The gear button in the top bar (or at the end of the toolbar) opens a Settings dialog (grouped into Appearance, Canvas, Colors, and Messages) over a light backdrop, so changes are visible on the canvas behind it as you make them. It holds the Light, Neutral (mid-gray), or Dark theme, **Layout** (**Auto**, **Roomy**, **Compact**, or **Ultra-compact**; Auto picks Compact on windows under 800px tall, such as Chromebooks, and Ultra-compact for half-screen/snapped windows or windows under 600px tall), grid lines, grid line color, hover pixel-target preview, new canvas size and background, canvas **Position** (**Centered** or **Left**, which keeps the canvas in the top-left corner next to the tools), cursor style (**Crosshair**, **Arrow**, Paint-style **Tool icons**, or a precise **Dot**), and notification toggles.
* **Notifications:** Brief messages float at the bottom of the window and fade on their own without moving the canvas. Informational messages can be turned off in Settings; warnings always show.
* **Grid Line Color:** **Auto** (default) picks a dark or light line for every cell edge based on the pixels on either side, so the grid stays visible on black backgrounds and dark artwork. **Light**, **Dark**, or a **Custom** color are also available.
* **Half-screen friendly:** Ultra-compact keeps the tools beside the canvas even in a Chromebook window snapped to half the screen: a one-line icon top bar, a slim sidebar, and an info bar with just zoom (grid size, background, and save status move into the **?** dialog).
* **Fits Chromebook screens:** In Compact layout the whole sidebar fits on a 1366×768 Chromebook, the info bar shrinks to one line (a **?** button lists the keyboard shortcuts), and the canvas gets about 20–45% more height. While zoom is on **Fit**, the canvas re-fits automatically when the timeline opens or closes, the layout changes, or the window is resized.
* **Remembered Layout:** Which panels are open (Settings, Animation, Layers, Basic/Advanced colors) is remembered between visits.
* **PNG Import & Export:** Export crisp upscaled PNGs (**Download PNG**) or open images with **Open**, which automatically detects native grids and integer-upscaled exports. PNGs are flattened; use **Save** to keep layers and frames.
* **Local Autosave:** Work is saved automatically in the browser so drawings survive refreshes and restarts. The drawing itself goes to IndexedDB in a compact form (room for big 512×512 animations); small settings go to `localStorage`. Older saves are upgraded automatically.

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
| `Ctrl/Cmd + S` | Save project (`.pixart`) |
| `Ctrl/Cmd + Shift + S` | Save project as a new file |
| `Ctrl/Cmd + O` | Open a project or image |
| `Shift` + drag | Perfect circle (Ellipse), square (Rectangle), or 45°-snapped line (Line) |
| `Ctrl/Cmd + A` | Select the whole layer |
| `Ctrl/Cmd + C` / `X` | Copy / cut the selection (no selection: copy the whole picture) |
| `Ctrl/Cmd + V` | Paste an image as a movable selection |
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

## The `.pixart` File Format

A `.pixart` file is gzip-compressed JSON, so it stays small (a typical drawing is well under 1 KB):

```json
{
  "format": "pixart", "version": 1,
  "width": 32, "height": 32, "background": "#FFFFFF", "fps": 6, "onionSkin": false, "activeFrame": 0,
  "palette": ["#ED1C24", "#12ABEF80"], "indexBits": 8,
  "frames": [{ "activeLayer": 0, "layers": [{ "name": "Layer 1", "visible": true, "opacity": 100, "data": "<base64>" }] }]
}
```

Each layer's `data` is base64-encoded `width × height` palette indices (`0` = transparent, `n` = `palette[n-1]`), stored as bytes, or as little-endian 16-bit values when `indexBits` is 16. Drawings with more than 65,535 colors (such as pasted photos) use `indexBits: 32`, where `data` is raw RGBA bytes and `palette` is empty. Pixel Art PWA also opens uncompressed JSON in this format.

---

## Running Locally

To run your own copy, note that because **Pixel Art PWA** has zero build steps or external dependencies, you can run it directly from any static web server:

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
4. Optionally click **Install App** in the top bar to install your local copy as a standalone offline app.

*(You can also deploy the files to your own GitHub Pages site or any static HTTPS host.)*

---

## Privacy & Security

**Pixel Art PWA** is built to be 100% local and classroom-safe:
* **Zero uploads or servers:** All drawing, importing, and PNG exporting happen exclusively in browser memory.
* **Zero external requests:** No third-party fonts, CDNs, analytics, cookies, or tracking scripts.
* **Local-only storage:** Only IndexedDB and `localStorage` (for autosave and settings) and Cache Storage (for offline PWA launch) are used, all on your device.

See [PRIVACY.md](./PRIVACY.md) for full details.

---

## License

This project is licensed under the **MIT License**. See [LICENSE](./LICENSE) for details.
