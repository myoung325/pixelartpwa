# Privacy Policy

**Effective Date:** December 10, 2026

## Overview

**Pixel Art PWA** is designed from the ground up as a local-first, client-side utility. Your artwork, layers, animation frames, and imported or exported images belong exclusively to you and never leave your device.

## Data Collection & Processing

- **Zero Remote Uploads:** All pixel art drawings, layers, animation frames, and imported PNG/image files are processed strictly in your browser's local memory (HTML5 `<canvas>` and `URL.createObjectURL`). Exported PNGs and sprite sheets are generated locally (`toDataURL`) and saved directly to your device.
- **No Servers or Databases:** This project has no backend server, cloud storage, user accounts, or external APIs receiving your artwork or files.
- **No External Assets or Tracking:** This application uses zero external fonts, CDNs, cookies, tracking pixels, fingerprinting, or third-party telemetry scripts.

## Browser Storage & File Access

The application does not request camera, microphone, location, or notification permissions. It uses only standard local browser features:

- **Local Autosave (`localStorage`):** Your current canvas (layers, animation frames, and workspace preferences such as theme, zoom, and grid settings) is automatically saved locally in your browser's `localStorage` (`pixel-art-studio-autosave-v1`) so your work persists across page refreshes. You can clear this data at any time via your browser's site data settings.
- **Local File Import (`<input type="file">`):** Accessed solely when you explicitly click **Load PNG** to open an image from your device. The file is decoded locally in browser memory and is never transmitted over the network.

## Offline Storage (PWA)

If installed as a Progressive Web App, the included Service Worker (`sw.js`) caches only the static application files (`index.html`, `manifest.webmanifest`, and `icon.svg`) in your browser's Cache Storage so the app can launch offline. No user artwork or imported images are written to the Service Worker cache.
