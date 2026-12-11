# Privacy Policy

**Effective Date:** December 11, 2026

## Overview

**Pixel Art PWA** is designed from the ground up as a local-first, client-side utility. Your artwork, layers, animation frames, and imported or exported images belong exclusively to you and never leave your device.

## Data Collection & Processing

- **Zero Remote Uploads:** All pixel art drawings, layers, animation frames, and imported or pasted images are processed strictly in your browser's local memory (HTML5 `<canvas>` and `URL.createObjectURL`). Exported PNGs, sprite sheets, Animated PNGs, and `.pixart` project files are generated locally and saved directly to your device.
- **No Servers or Remote Databases:** This project has no backend server, cloud storage, user accounts, or external APIs receiving your artwork or files. The only database it uses is your browser's own on-device storage (described below).
- **No External Assets or Tracking:** This application uses zero external fonts, CDNs, cookies, tracking pixels, fingerprinting, or third-party telemetry scripts.

## Browser Storage & File Access

The application does not request camera, microphone, location, or notification permissions. It uses only standard local browser features:

- **Local Autosave (IndexedDB):** Your current drawing (canvas size, layers, and animation frames) is automatically saved in your browser's IndexedDB database (`pixel-art-pwa`), stored in a compact format, so your work persists across page refreshes and restarts. If IndexedDB is unavailable, the drawing is saved to `localStorage` instead.
- **Settings (`localStorage`):** Workspace settings (such as theme, layout, zoom, grid options, project name, custom palette colors, and new-canvas defaults) are saved in your browser's `localStorage` (`pixel-art-studio-autosave-v1` and `pixel-art-studio-ui-v1`).
- **Clearing Saved Data:** Autosaved drawings and settings stay on your device until you remove them. You can clear them at any time through your browser's site data settings.
- **Opening Files:** Files are read only when you choose them with **Open** (a `.pixart` project or an image), or when you open a `.pixart` file with the installed app from your device's file manager. Files are decoded locally in browser memory and are never transmitted over the network.
- **Saving Files:** **Save** writes a `.pixart` project to the location you choose. In browsers that support it, the app remembers which file you saved to (for the current session only) so later saves can update it in place. In other browsers, projects and images are delivered as ordinary downloads.
- **Clipboard:** The clipboard is read only when you paste (`Ctrl+V`), and only the pasted image is used. When you copy or cut (`Ctrl+C` / `Ctrl+X`), the app places a PNG image of your selection or picture on the clipboard. The app never reads the clipboard on its own.

## Offline Storage (PWA)

If installed as a Progressive Web App, the included Service Worker (`sw.js`) caches only the static application files (`index.html`, `manifest.webmanifest`, and `icon.svg`) in your browser's Cache Storage so the app can launch offline. No user artwork or imported images are written to the Service Worker cache.
