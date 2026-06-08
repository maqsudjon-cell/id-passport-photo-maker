# 📸 ID & Passport Photo Maker

A free, browser-based tool that crops and resizes any photo to the **exact official size**
for passports, visas, and ID cards — and can **replace the background with white using on‑device AI**.

**Everything runs locally in your browser. Your photo is never uploaded anywhere.**

👉 **Live tool:** https://maqsudjon-cell.github.io/id-passport-photo-maker/

---

## Features

- **Exact official sizes** — pick a country + document and the photo is rendered at the precise
  pixel dimensions required (e.g. UAE Visa `43×55 mm → 508×650 px`, US `2×2 in → 600×600 px`,
  Schengen `35×45 mm`, plus pixel presets like UAE Visa online `300×369 px`, Saudi e‑visa `200×200 px`).
- **Custom size** — enter any size in mm, cm, inch, or pixels.
- **No quality loss** — high‑quality resampling (with multi‑step downscaling) and the correct
  **DPI embedded** in the file, so it prints at the right physical size and stays sharp.
- **AI background → white** — optional one‑click background removal (MediaPipe selfie segmentation,
  GPU‑accelerated). Only the background changes; your face is untouched.
- **Easy positioning** — drag, zoom, rotate/straighten, with face‑alignment guide lines.
- **JPEG or PNG** output with adjustable quality.
- **Private & offline‑friendly** — pure client‑side; the only network use is a one‑time AI model
  download (~a few MB) when you first use background removal.

## How to use

1. Open the live link (or download `index.html` and double‑click it).
2. Choose **Country → Document** (or a custom size).
3. **Upload** your photo (click or drag & drop).
4. *(Optional)* Click **✨ Auto‑remove background → white**.
5. Drag/zoom to align the face with the guide lines.
6. Click **⬇ Download photo**.

## Is an AI‑edited photo OK for visa/passport?

Generally **yes for background replacement** — putting your photo on a plain white background is
exactly what a photo studio does and is widely accepted. What authorities *do* reject is editing that
**changes your actual appearance** (beautify filters, reshaping the face, removing features, heavy
retouching). This tool only **crops, resizes, and swaps the background to white** — it never alters
your face. Still, always check the specific requirements of the country/authority you are applying to,
and for strict biometric systems a real plain‑background photo is the safest choice.

## Tech

Single static HTML file — Canvas 2D for rendering, JFIF DPI patching for print accuracy, and
[`@mediapipe/tasks-vision`](https://www.npmjs.com/package/@mediapipe/tasks-vision) for AI background removal.

## License

MIT — free to use and modify.
