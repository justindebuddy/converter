# AVI2MP4 — GitHub Pages

A responsive AVI-to-MP4 converter using FFmpeg WebAssembly.

## Deploy / update

1. Upload `index.html` to the root of your GitHub repository.
2. If GitHub asks, choose **Replace** for the existing `index.html`.
3. Commit the change.
4. Keep GitHub Pages set to `main` and `/(root)`.
5. Open the published page and refresh it.

## Important implementation detail

The page explicitly configures `classWorkerURL` to load the FFmpeg 0.12.15 worker from jsDelivr. This is needed for this unbundled, static GitHub Pages setup; otherwise FFmpeg may look for a local `worker.js` that is not present.

The video is processed in the browser. FFmpeg assets are downloaded from jsDelivr, so the first conversion requires an internet connection. Large files may exceed mobile-browser memory limits.
