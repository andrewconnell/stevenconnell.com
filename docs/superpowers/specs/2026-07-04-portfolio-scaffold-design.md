# Steven Connell Portfolio — Core Scaffold Design

Date: 2026-07-04
Status: Approved

## Context

This repository holds the codebase for Steven Connell's portfolio site. Steven is a fashion design major at Savannah College of Art & Design (SCAD), a rising senior. The site must be equally usable on desktop and mobile.

This spec covers the **core scaffold with a basic placeholder theme only**. The full visual design is being developed separately in Claude Design and is not yet ready to apply. Content archetypes and metadata definitions will also be added later. The goal here is a clean, correct, deployable foundation that the real design can drop into with minimal friction.

## Goals

- Deployable Hugo site with a neutral, responsive placeholder theme.
- Layouts and design tokens structured so the eventual Claude Design output replaces the placeholder cleanly.
- Automated deploy to GitHub Pages on push to `main`.
- Custom domain `stevenconnell.com` served through Cloudflare with edge caching.

## Non-Goals

- Final visual design, typography, or color system (comes from Claude Design later).
- Content models / archetypes / metadata schemas beyond minimal placeholders.
- Real portfolio content (placeholder collections only).
- React or any client-side UI framework (deferred; not needed for a portfolio).

## Stack

- **Hugo v0.157+ extended** — static site generator (installed locally; pinned in CI).
- **Tailwind CSS v4** — styling, via Hugo's native `css.TailwindCSS` asset pipeline. CSS-first configuration using Tailwind v4's `@theme` block in `assets/css/main.css`. Requires `tailwindcss` + `@tailwindcss/cli` (v4) as npm dependencies; Hugo invokes the CLI during the asset pipeline.
- **TypeScript** — client-side interactivity authored in `.ts`. Hugo's `js.Build` (esbuild) transpiles TypeScript natively (type-stripping only, no type checking). Type safety is enforced by a separate `tsc --noEmit` step.
- **Alpine.js** — minimal client-side interactivity (mobile nav toggle now; lightbox/filtering later). Vendored via npm, bundled through Hugo's `js.Build`, fingerprinted. No CDN dependency — builds are fully self-contained.
- **No external Hugo theme** — layouts live directly in the project's `layouts/` for clean restyling later.

## Repository Structure

```
hugo.yaml                      # site config (YAML), menus, params
package.json                   # tailwindcss@4, @tailwindcss/cli, alpinejs, typescript
tsconfig.json                  # TS config for typecheck (noEmit)
assets/
  css/main.css                 # @import "tailwindcss" + @theme design tokens
  js/main.ts                   # Alpine init + interactivity
content/
  _index.md                    # Home
  work/_index.md               # Work / collections list
  work/collection-one.md       # placeholder collection
  work/collection-two.md       # placeholder collection
  about.md
  contact.md
layouts/
  _default/baseof.html
  _default/list.html
  _default/single.html
  index.html                   # Home template
  partials/head.html           # <head>, CSS pipeline, JS pipeline
  partials/header.html         # nav (responsive, Alpine mobile toggle)
  partials/footer.html
archetypes/default.md
static/CNAME                   # stevenconnell.com (persists across deploys)
.github/workflows/deploy.yml
.gitignore
README.md
```

## Layout & Theme Behavior

- **Responsive-first.** Every layout uses mobile-first Tailwind utilities; the site is equally desktop- and mobile-friendly from the first commit. Header collapses to an Alpine-toggled menu on small viewports.
- **Placeholder theme.** Neutral palette, a sensible type scale and spacing, defined as `@theme` tokens in `main.css` so they are the single point of change when the real design lands.
- **baseof.html** provides the shared shell (head, header, main, footer). `index.html` renders the home hero + intro; `list.html` renders the Work collection index; `single.html` renders an individual collection / About / Contact page.
- **Pages:** Home (`/`), Work (`/work/` + two placeholder collections), About (`/about/`), Contact (`/contact/`, email + socials). Nav and footer wired across all pages via `hugo.yaml` menu config.

## Asset Pipeline

- **CSS:** `resources.Get "css/main.css" | css.TailwindCSS | minify | fingerprint`, linked from `head.html`. Tailwind scans templates/content for used classes per v4 defaults.
- **JS:** `resources.Get "js/main.ts" | js.Build (minify) | fingerprint`, loaded from `head.html` (deferred). esbuild handles TS transpilation and bundles the imported Alpine.js.
- Fingerprinted output enables long-lived immutable caching at the Cloudflare edge.

## Deployment (GitHub Pages via Actions)

Workflow `.github/workflows/deploy.yml`, triggered on push to `main` and manual dispatch:

1. Checkout (with submodules false; no theme module).
2. `actions/setup-node` + `npm ci`.
3. **`npm run typecheck`** (`tsc --noEmit`) — a type error fails the deploy.
4. `peaceiris/setup-hugo` (or official Hugo setup) pinned to extended v0.157+.
5. `hugo --minify` (with `--baseURL https://stevenconnell.com/`).
6. `actions/upload-pages-artifact` → `actions/deploy-pages`.

Uses the official GitHub Pages artifact flow (no `gh-pages` branch). Pages source set to "GitHub Actions" in repo settings.

`package.json` scripts:
- `dev` — `hugo server -D`
- `build` — `hugo --minify`
- `typecheck` — `tsc --noEmit`

## Custom Domain & Cloudflare (Proxied + Caching)

- **Domain:** `stevenconnell.com` (apex). `static/CNAME` contains `stevenconnell.com` so it persists across every deploy.
- **DNS (Cloudflare, proxied / orange cloud):** apex `A`/`AAAA` records pointing at GitHub Pages IPs, or a proxied `CNAME` (flattened at apex) to `<user>.github.io`. `www` optionally CNAME'd to the apex.
- **Cloudflare SSL/TLS = Full**, **Always Use HTTPS = on**. Cache rule for fingerprinted assets (long TTL, immutable).
- **Ordering caveat (documented in README):** enable GitHub Pages "Enforce HTTPS" only after GitHub has issued the domain's certificate; setting Cloudflare to Full-strict before the cert exists causes a redirect loop. Recommended: point DNS DNS-only first, let GitHub issue the cert, then flip Cloudflare to proxied + Full.

## README Documentation

README will cover: local dev (`npm install`, `npm run dev`), the build/typecheck commands, the deploy flow, and step-by-step GitHub Pages + Cloudflare DNS/SSL setup including the cert-ordering caveat.

## Success Criteria

- `npm ci && npm run typecheck && hugo --minify` succeeds locally with zero errors.
- `hugo server` renders Home, Work (with two collections), About, Contact, all responsive.
- Pushing to `main` deploys to GitHub Pages via the workflow.
- Design tokens and layouts are isolated enough that applying the Claude Design later is primarily a `main.css` + partials edit, not a restructure.
