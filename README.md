
# CARVIDEOS — Simple Demo Setup

This README exists so you can initialize the repository and get a working demo online **without coding**.

## What this does
Turn dealership images into short videos with music and optional voiceover.

## Quick start (local demo)
1. Install Node.js LTS.
2. In a terminal:
   ```bash
   npm install
   npm run dev
   ```
3. Open the app URL shown by the terminal.

## Folders you need
Create these folders in your project (spelling matters):
```
server/videos
server/assets/music
```
Put at least **one MP3** in `server/assets/music/` (example: `Upbeat.mp3`).

## Test the file route
After you run the app, try opening this in your browser (replace with your URL):
```
https://<your-app-domain>/api/videos/Upbeat.mp3
```
If it plays, your music is accessible to the video renderer.

## Live demo on Render.com (no Replit)
1. Push this repo to GitHub.
2. On Render: **New → Web Service → Connect repo**.
3. Build Command:
   ```
   npm install && npm run build || echo "skip build"
   ```
4. Start Command:
   ```
   npm start
   ```
5. Environment:
   ```
   NODE_ENV=production
   AUTH_SECRET=please-change-me
   BASE_URL=https://<Render URL>  # add this after it deploys once
   ```
6. In Render shell:
   ```bash
   mkdir -p server/videos server/assets/music
   ```
7. Commit an MP3 under `server/assets/music/` (or upload) named `Upbeat.mp3`.

## Make your first video
1. Upload 3–10 car photos (Inventory).
2. New Video → choose **Slideshow** → pick `Upbeat.mp3` → Create.
3. Video Library → open your finished MP4 (play/download).

## Notes
- If your video or audio won’t load, confirm the URL `.../api/videos/<filename>` opens in a browser tab.
- Keep filenames simple (letters, numbers, dashes).

---

If you need a pre-made ZIP with demo images and patches, ask your assistant for **ready_to_run_bundle.zip**.
