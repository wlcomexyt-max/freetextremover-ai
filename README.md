# FreeTextRemover AI (Android Chrome MVP)

## Run it
1. Extract the ZIP.
2. Host the folder on any static HTTPS host (for example GitHub Pages) or open `index.html` in a browser that permits local scripts. HTTPS hosting is recommended.
3. Open the page in Android Chrome, choose a short video, pause on a frame, paint over text, optionally run OCR, then tap **Remove text & export**.
4. Download the resulting `.webm` file.

## What is actually implemented
- Local video upload and preview.
- Manual brush mask and erase/clear controls.
- OCR-assisted text box detection on the currently displayed frame using Tesseract.js.
- OpenCV.js Telea inpainting applied to every frame.
- Browser-side WebM recording. Audio is not preserved in this MVP.

## Important limitations
- This is a free, browser-only MVP, not a clone of Vmake's temporal AI.
- The OCR mask is detected on one frame only. It is not automatically tracked as text moves. Pause on a frame with visible text and manually paint a mask that covers its full movement path, or process short clips with static text.
- Frame-by-frame inpainting can create flicker/ghosting on moving backgrounds or large text regions.
- Export is WebM, not MP4. Source audio is not preserved in this MVP. Android Chrome's built-in MediaRecorder commonly records WebM. MP4 encoding in-browser requires a much heavier FFmpeg/WASM build and may exceed phone memory.
- OpenCV.js and Tesseract.js are fetched from public CDNs on first use. No API key or paid API is used, but internet is required to load these libraries.
- Processing is memory/CPU intensive. Start with 5–20 second clips at 720p or lower.
- Use only on videos you own or are authorized to edit. This project does not bypass DRM or access controls.

## Architecture
- `index.html`: UI, canvas mask painting, OCR, OpenCV inpainting and MediaRecorder export.
