# StevenConnell.com

Portfolio site for Steven Connell — fashion designer, rising senior at Savannah College of Art & Design (SCAD).

Built with [Hugo](https://gohugo.io) (extended), [Tailwind CSS v4](https://tailwindcss.com), TypeScript, and [Alpine.js](https://alpinejs.dev). The visual theme is a neutral placeholder; the full design is developed separately and applied later.

## Prerequisites

- [Hugo extended](https://gohugo.io/installation/) v0.157+
- Node.js 22+

## Local development

```bash
npm install       # first time only
npm run dev       # hugo server with drafts at http://localhost:1313
```

Other scripts:

```bash
npm run build      # production build to ./public
npm run typecheck  # tsc --noEmit over assets/js
```

## Project layout

- `content/` — Markdown pages (Home, Work + collections, About, Contact).
- `layouts/` — Hugo templates (flattened v0.146+ system: `baseof.html`, `_partials/`, `home.html`, `list.html`, `page.html`).
- `assets/css/main.css` — Tailwind entry + design tokens (single place to restyle).
- `assets/js/main.ts` — Alpine.js bootstrap.
- `static/CNAME` — custom domain marker for GitHub Pages.
- `.github/workflows/deploy.yml` — CI build + deploy.

## Deployment (GitHub Pages)

Pushes to `main` trigger `.github/workflows/deploy.yml`, which typechecks, builds with Hugo, and publishes to GitHub Pages.

One-time repo setup:

1. **Settings → Pages → Build and deployment → Source:** select **GitHub Actions**.
2. **Settings → Pages → Custom domain:** enter `stevenconnell.com` and save. (The `static/CNAME` file keeps this set across deploys.)

## Custom domain + Cloudflare (proxied, cached)

DNS is hosted at Cloudflare. Target: `stevenconnell.com` proxied through Cloudflare's edge in front of GitHub Pages.

**Recommended order (avoids the TLS redirect loop):**

1. In Cloudflare DNS, add the apex records pointing at GitHub Pages, initially **DNS only** (grey cloud):

   | Type  | Name | Value               |
   | ----- | ---- | ------------------- |
   | A     | @    | 185.199.108.153     |
   | A     | @    | 185.199.109.153     |
   | A     | @    | 185.199.110.153     |
   | A     | @    | 185.199.111.153     |
   | AAAA  | @    | 2606:50c0:8000::153 |
   | AAAA  | @    | 2606:50c0:8001::153 |
   | AAAA  | @    | 2606:50c0:8002::153 |
   | AAAA  | @    | 2606:50c0:8003::153 |
   | CNAME | www  | stevenconnell.com   |

2. Wait until **GitHub → Settings → Pages** shows the certificate issued for `stevenconnell.com`, then enable **Enforce HTTPS** there.
3. Switch the apex records to **Proxied** (orange cloud) in Cloudflare.
4. In Cloudflare **SSL/TLS**, set the encryption mode to **Full** and enable **Always Use HTTPS**.
5. Add a cache rule for fingerprinted assets (`/css/*` and `/js/*`): cache eligible, long edge TTL — safe because Hugo fingerprints filenames.

> **Why this order:** enabling the Cloudflare proxy + Full (strict) before GitHub has issued its certificate causes an HTTPS redirect loop. Let GitHub issue the cert over DNS-only first, then turn on the proxy.

## Roadmap

- Apply the finished Claude Design theme (edit `assets/css/main.css` tokens + `layouts/_partials`).
- Add real content archetypes and metadata definitions for collections.
