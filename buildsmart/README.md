# Build Smart Hardware Store — Website

A fast, single-file marketing website for **Build Smart Hardware Store** (Police College Road, Kahlobile, Matsapha, Eswatini).

**Live demo link:** *add your Cloudflare Pages URL here after deploying*

## What's inside

```
├── index.html          # the entire site: HTML + CSS + JS, no build step
├── assets/img/         # optimized stock images (~1.8 MB total)
├── robots.txt
├── sitemap.xml
└── README.md
```

No frameworks, no npm install, no build process — just static files that any CDN can serve.

## Deploy to Cloudflare Pages (via GitHub) — ~5 minutes

1. **Push this folder to a GitHub repository** (commit everything as-is, no `.gitignore` needed).
2. Go to **dash.cloudflare.com → Workers & Pages → Create → Pages → Connect to Git**.
3. Select the repository and branch (`main`).
4. Build settings:
   - Framework preset: **None**
   - Build command: **leave empty**
   - Build output directory: **/** (root)
5. **Save and Deploy**. You get a free `*.pages.dev` URL you can share with Build Smart immediately.
6. Optional later: buy/connect the official domain (e.g. `buildsmart.co.sz`) in **Custom domains**.

### Updating content
Edit `index.html` directly — prices, product cards, opening hours, WhatsApp number are all plain text in one file. Push to GitHub and Cloudflare redeploys automatically.

## Demo placeholders to replace at launch

| Item | Current demo value |
|---|---|
| Product prices | Indicative "from" prices (marked demo) |
| Opening hours | Mon–Sat 07:00–17:00, Sun 08:00–13:00 (verify) |
| Email | sales@buildsmart-hw.co.sz (verify) |
| Map embed | Matsapha area overview (add exact store pin) |
| Testimonials | Marked as demo; replace with real reviews |
| Photos | Watermark-free stock images (replace with store photos when available) |

## Notes
- WhatsApp number **+268 7621 7747** is from the store's public Facebook/Instagram pages.
- Images are web-optimized JPEGs; total page weight ≈ 1.9 MB.
- Accessible markup (landmarks, alt text, focus-friendly details/summary FAQ, reduced-motion support).
