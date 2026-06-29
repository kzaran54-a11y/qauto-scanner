# Q-Auto — Deal Scanner

A **single-file, static** web app that scans a Qatar ID + driving licence, auto-fills
a rental-deal form (customer, booking, pricing), and saves deals locally with
JSON/CSV export. No login, no backend, no database — everything runs in the browser.

- **OCR:** Tesseract.js (loaded from CDN on first use, then cached) + an adaptive
  image-threshold step for cleaner reads.
- **Parser:** the Q-Auto trained QID/licence parser, ported to run in the browser.
- **Storage:** the device's `localStorage`; export to JSON/CSV to move data.

## Run locally

- **Upload mode:** just open `index.html` in a browser. Camera is blocked on
  `file://`, so use the **Upload** buttons to pick photos.
- **Camera mode:** serve the folder over `http://localhost` (a secure context):
  ```bash
  python -m http.server 8000
  # then open http://localhost:8000
  ```

> First scan needs internet to fetch the OCR engine; afterwards it works offline.

## Deploy to Vercel

This is a zero-config static site — Vercel serves `index.html` at the root.

**Option A — Vercel CLI (no GitHub needed):**
```bash
npx vercel          # first run: log in + accept the defaults
npx vercel --prod   # promote to production
```

**Option B — GitHub + Vercel dashboard:**
1. Push this folder to a GitHub repo (see below).
2. Go to https://vercel.com/new, import the repo.
3. Framework preset: **Other** (static). Leave build/output empty. **Deploy.**

## Push to GitHub

```bash
# create an empty repo at https://github.com/new (no README), then:
git remote add origin https://github.com/<your-username>/qauto-scanner.git
git push -u origin main
```

## What it does / doesn't

- ✅ Scan QID + licence → name, QID #, **date of birth**, licence expiry; plus plate,
  dates, KM, pricing.
- ✅ Saves deals on the device and exports JSON/CSV.
- ❌ No shared database, login, or contract-PDF generation — those require the full
  FMS backend (NestJS + MongoDB), which can't run on Vercel's static/serverless tier.
