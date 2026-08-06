# LeafScan — Cassava & Maize Leaf Disease Detector

LeafScan is a client-side web app for quick leaf image analysis focused on cassava and maize. It performs pixel-level color/histogram analysis and simple lesion-pattern detection entirely in the browser—no server upload required. This repository contains the UI and assets for the detector along with a disease library and supporting documents.

## Features
- Client-side image analysis (no server uploads).
- Crop selector for Cassava or Maize.
- Drag & drop or file browse upload (JPG, PNG, WebP; ~10MB max).
- Pixel feature extraction, color histograms, lesion pattern matching, and a concise diagnosis report UI.
- Built as a single-page static app (HTML/CSS/JS) that runs in any modern browser.

## Important files
- `Code.txt` — Primary web app source (HTML/CSS/JS). Save as `index.html` to run locally.
- `Preferences.txt` — Alternate copy of the web app markup/styles.
- `Cassava and Maize Leaf Disease Detector.zip` — Archive (may contain assets or packaged build).
- `DOCTYPE html.pdf`, `With the fast.docx` — Included documentation / export files.
- `README.md` — (this file)

## Quickstart — run locally
1. Clone the repo:

```bash
git clone https://github.com/muhd-58/Cassava_and_Maize_Leaf_Disease_Detector.git
cd Cassava_and_Maize_Leaf_Disease_Detector
```

2. Run the app in one of two ways:

- Option A — Open in the browser (simple):
  - Copy `Code.txt` to `index.html` (or rename it) and open it with your browser.

```bash
cp Code.txt index.html
# then double-click index.html or open it in your browser
```

- Option B — Serve a local static server (recommended for relative assets/CORS):

```bash
# From the repo root
cp Code.txt index.html
python3 -m http.server 8000
# Open http://localhost:8000/index.html
```

3. Upload a leaf photo, choose crop (Cassava or Maize), and click Analyze.

## Development notes
- The UI uses Google Fonts and Font Awesome from CDNs; no build step required.
- Editing: open `Code.txt` (or `Preferences.txt`) in an editor, make changes, and save as `.html` to preview in-browser.
- The analysis runs client-side (JavaScript). Search for functions like `analyzeImage` or `selectCrop` in the markup to locate behavior hooks.

## Limitations & Safety
- The detector implements heuristic pixel and pattern matching (client-side); it is not a substitute for laboratory diagnosis or expert agronomy advice.
- Accuracy varies with image quality, lighting, and leaf orientation.

## Suggestions / Next steps
- Add a proper `index.html` and move CSS/JS into dedicated files for maintainability.
- Add automated tests or sample images and a demo GIF.
- If a model is desired, integrate a lightweight TensorFlow.js model and include model weights in a separate `models/` folder.

## Contributing
PRs and issues welcome. If you open a PR that changes the UI, include screenshots and a short description of behavioral changes.

## License
No license file is included. Add a `LICENSE` file (e.g., MIT) if you intend to make this project open source.
