# YOLO Vision — Browser Photo Classifier & Object Detector

A single-file, zero-backend web app that runs **YOLOv10n** (via ONNX Runtime Web) directly in the browser to detect and classify objects across 80 COCO categories, with a **COCO-SSD** (TensorFlow.js) backup engine.

## Features
- Drag & drop, upload, or paste (`Ctrl+V`) any photo
- Three built-in sample photos for instant testing
- Live bounding boxes with color-coded supercategories
- Interactive confidence threshold slider (`10%`–`90%`)
- Clickable detection cards with category descriptions, visual features, and COCO class IDs
- One-click PNG download of annotated images and JSON export of detections
- 100% client-side inference — uploaded photos never leave your device

## How to Run Locally
Open `index.html` in any modern web browser, or serve it with a local static server:

```bash
python3 -m http.server 8000
```

## Deploy with GitHub Pages
1. Upload `index.html` and `README.md` to your GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.
