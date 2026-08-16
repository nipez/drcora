# Wright Family Spine & Sports Medicine

Chiropractic practice site for Dr. Cora Wright in Bloomingdale, IL — adjustments, sports rehab, prenatal care, and animal chiropractic.

This is a **static site**, recovered from the live Cloudflare Pages direct-upload deployment (`drcora`, production domain [drcora.pages.dev](https://drcora.pages.dev)). It was not previously on Git, so the published files are the source of truth.

The homepage is a single large HTML file (~1.1MB) with inlined CSS and base64 images. Client-side routing covers `/about`, `/services`, `/conditions`, `/animal-chiropractic`, `/first-visit`, and `/faq`. Booking links go to [wrightfamilyspine.janeapp.com](https://wrightfamilyspine.janeapp.com/).

## Run locally

```bash
npx serve .
```

Then open the URL `serve` prints (usually http://localhost:3000).

## Layout

- `index.html` — entire site (inlined CSS, base64 photos, client-side page slugs)

The original Pages upload also included a `__MACOSX/._index.html` AppleDouble sidecar; that junk file was not recovered.

## Cloudflare Pages

- **Project name:** `drcora`
- **Pages.dev:** https://drcora.pages.dev

Direct Upload originally (not Git-connected). Re-deploy from this repo after connecting the project to GitHub if you want Git-based deploys.
