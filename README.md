# KING Hardscapes & Paver Supply — Website

Single-page static site for KING Hardscapes & Paver Supply. No build step. Drop it on any host and it works.

## File structure

```
king-hardscapes/
├── index.html       ← the website
├── README.md        ← this file
└── images/
    ├── IMG_1349.jpg
    ├── IMG_1350.jpg
    ├── IMG_1352.jpg   ← used as hero background
    ├── IMG_1354.jpg
    ├── IMG_1355.jpg
    └── IMG_1356.jpg   ← used in "What We Do" feature image
```

All 6 photos you uploaded have already been converted from HEIC and placed in the `images/` folder.

## What's on the site

The site is structured around the trade audience (contractors, developers, landscape pros) and is gallery-forward:

1. **Hero** — wide yard shot, headline, calls to "See the Yard" and "Visit Us"
2. **What We Do** — distributor positioning, B2B focus, three stats
3. **What We Offer** — 9 cards: Pavers, Wall Blocks, Wall Caps, Coping, Paver Sand, Paver Base, Portland Concrete, Pickup & Delivery, Trade Pricing
4. **Brands** — Belgard, Premier Hardscapes, Artistic Paver Supply
5. **Gallery** — asymmetric grid of all 6 photos with click-to-enlarge lightbox
6. **Visit Us** — address, phone, embedded Google map

## Contact info wired in

- **Address:** 25 Missouri Avenue, St. Augustine, FL 32084 (links to Google Maps + embedded map)
- **Phone:** (904) 414-0837 (clickable `tel:` link)

## Deploying to Vercel

Yes, this works perfectly on Vercel. Three options, easiest first:

### Option 1: Drag & drop (60 seconds)
1. Go to https://vercel.com/new
2. Sign in (free).
3. Drag the entire `king-hardscapes` folder onto the page.
4. Vercel auto-detects it as a static site, deploys it, and gives you a `*.vercel.app` URL.

### Option 2: Vercel CLI
```bash
npm i -g vercel
cd king-hardscapes
vercel
```

### Option 3: GitHub + Vercel (best for ongoing edits)
1. Push the `king-hardscapes` folder to a GitHub repo.
2. In Vercel, click **Add New → Project** and import the repo.
3. Accept the defaults (no framework, no build command). Deploy.
4. Every future push redeploys automatically.

### Custom domain
In your Vercel project: **Settings → Domains → Add**. Vercel walks you through DNS and handles HTTPS for free.

## Editing later

It's a single HTML file — open in any text editor, edit, refresh the browser. To swap a photo, overwrite the file in `images/` with the same filename. To add new gallery photos, drop them in `images/` and add a new `<div class="gallery-item ...">` in the gallery section of `index.html`.
