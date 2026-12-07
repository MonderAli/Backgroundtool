# Backgroundtool

An AI-powered photo background editor. Upload a photo, choose a preset or custom background, and export a transformed result.

## Run locally

Open `index.html` directly in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Current status

This first implementation is a polished, responsive browser prototype. It includes photo upload, drag-and-drop, preset backgrounds, solid colors, and custom background uploads.

The AI subject segmentation and true background removal require a production background-removal model/API. For a browser-only implementation, options include MediaPipe Selfie Segmentation or `@imgly/background-removal`.
