# AVI2MP4

A responsive AVI-to-MP4 converter for GitHub Pages, powered by FFmpeg WebAssembly.

## Publish on GitHub Pages

1. Create a **Public** GitHub repository named `avi2mp4`.
2. Upload `index.html` to the repository root (the same level as this README).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select branch `main` and folder `/(root)`, then click **Save**.
6. Wait for the Pages deployment to finish. Your site will be:
   `https://YOUR-USERNAME.github.io/avi2mp4/`

## How it works

- Video conversion runs in the browser using FFmpeg WebAssembly.
- Video files are not sent to an application server.
- Internet access is required to load FFmpeg from jsDelivr on first use.
- Large videos can require significant memory and processing time.
- For best compatibility, use an up-to-date Chrome, Edge, or Firefox browser.

## Troubleshooting

If the page loads but conversion fails, check that the browser can access `cdn.jsdelivr.net`, refresh the page, and try again. Some mobile browsers may have memory limits for large videos.
