# Portfolio — Preethi

Single-page portfolio for Preethi, On-Page SEO & Content Writer.
No build step, no dependencies. Open `index.html` in a browser.

## Files

| File | What it is |
|---|---|
| `index.html` | The portfolio: Hero → About Me → What I Do → Tools I Use → Experience → Contact |
| `resume.html` | One-page résumé. Open it and click **Save as PDF** (or Ctrl+P → Save as PDF, A4, margins: none) |
| `assets/preethi.jpg` | Portrait (cropped 3:4) |
| `robots.txt`, `sitemap.xml` | Need the real domain before going live |
| `index-storybook-backup.html` | Old design. **Do not upload** — it would be indexed as a duplicate page |

## Before going live (custom domain)

Replace `YOUR-DOMAIN` / `REPLACE-WITH-YOUR-DOMAIN` in:

1. `index.html` — uncomment the canonical / og:url / og:image / twitter:image block in `<head>`,
   and make the JSON-LD `"image"` an absolute URL.
2. `sitemap.xml` — `<loc>` and `<lastmod>`.
3. `robots.txt` — uncomment the `Sitemap:` line.
4. Add `assets/og-image.jpg` (1200×630) — the preview shown when the link is shared on LinkedIn/WhatsApp.

Then submit the sitemap in Google Search Console.

## Content notes

- Every claim on the page comes from Preethi's own details. No invented numbers.
- When there are client results that can be shared (before/after rankings, Search Console
  screenshots, an AI Overview citation), add a "Work" section between What I Do and Tools.
