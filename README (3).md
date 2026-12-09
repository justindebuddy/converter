# AVI to MP4 Converter

A small GitHub Pages website that converts AVI videos to MP4 in the browser.

## Publish with GitHub Pages

1. Create a new **Public** GitHub repository.
2. Extract this ZIP file on your device.
3. Upload `index.html` and `README.md` to the **root** of the repository (not the ZIP file itself).
4. Open the repository's **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then Save.
7. Wait for GitHub Pages to publish the site.

Your site will usually be available at:

`https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`

## Notes

- The video file is processed in your browser and is not uploaded to a conversion server.
- The FFmpeg conversion engine is downloaded from jsDelivr the first time it is needed. This is not a fully offline package.
- Large files may fail on phones or browsers with limited memory.
- Conversion compatibility depends on the AVI file's codecs and the browser/device.
