# Viona & Kusino Engagement Photobooth

Photobooth web app for GitHub Pages. The app uses the supplied floral/ribbon frame artwork as transparent PNG overlays.

## Contents
- `index.html` — application.
- `assets/frame-3-vertical.png` — 3 vertical photos.
- `assets/frame-3-horizontal.png` — 3 horizontal photos.
- `assets/frame-4.png` — 4 photos (2 × 2).
- `assets/frame-8.png` — 8 photos (2 × 4).

## Run locally
For camera access, use HTTPS or localhost. Open this folder using a local development server (for example VS Code Live Server), not by double-clicking the HTML file.

## Publish with GitHub Pages
1. Create a GitHub repository.
2. Upload `index.html` and the entire `assets` folder to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Open the published HTTPS URL on the smartphone and allow camera permission.

## Notes
- Photos are processed locally in the browser; this project does not upload photos to a server.
- PNG download is generated on-device.
- Camera access requires a secure context (HTTPS) and browser permission.
- Keep the `assets` folder next to `index.html`; do not rename the PNG files unless the paths in `index.html` are updated.
