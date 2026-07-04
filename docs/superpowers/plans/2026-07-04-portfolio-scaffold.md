# Steven Connell Portfolio — Core Scaffold Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a deployable Hugo static site for Steven Connell's portfolio with a neutral, responsive placeholder theme, ready for the real Claude Design to drop in later.

**Architecture:** Hugo (extended) renders static HTML using the modern flattened template system (`layouts/baseof.html`, `layouts/_partials/`, `layouts/home.html`, etc.). Tailwind CSS v4 compiles through Hugo's native `css.TailwindCSS` pipeline (with `buildStats` + `hugo_stats.json` class detection, wrapped in `templates.Defer`). Client interactivity is authored in TypeScript, transpiled/bundled by Hugo's `js.Build` (esbuild), with Alpine.js providing the mobile nav toggle. Deploy is a GitHub Actions workflow to GitHub Pages, custom domain `stevenconnell.com` served through Cloudflare (proxied, cached).

**Tech Stack:** Hugo v0.157 extended, Tailwind CSS v4 (`@tailwindcss/cli`, `@tailwindcss/typography`), TypeScript 5, Alpine.js 3, GitHub Actions, GitHub Pages, Cloudflare DNS.

**Verification model:** A static-site scaffold has no unit tests. Each task's "test" is a **build-and-inspect loop**: run the Hugo build (or `tsc`), then assert on the generated `public/` output or on command exit status. Treat a failed assertion exactly like a failing unit test — fix before moving on.

---

## File Structure

Files created by this plan and their single responsibility:

- `package.json` — npm dependencies + `dev`/`build`/`typecheck` scripts.
- `package-lock.json` — generated lockfile (required by CI `npm ci`).
- `tsconfig.json` — TypeScript config for the `tsc --noEmit` typecheck.
- `.gitignore` — ignore build output, `node_modules`, generated stats file.
- `hugo.yaml` — site config: baseURL, params, menu, Tailwind build wiring.
- `assets/css/main.css` — Tailwind entry + design tokens + `x-cloak` rule.
- `assets/js/main.ts` — Alpine.js bootstrap.
- `layouts/baseof.html` — shared HTML shell (head/header/main/footer).
- `layouts/_partials/head.html` — `<head>` meta + title.
- `layouts/_partials/css.html` — Tailwind compile + link (deferred).
- `layouts/_partials/js.html` — TypeScript build + script tag.
- `layouts/_partials/header.html` — responsive nav with Alpine mobile toggle.
- `layouts/_partials/footer.html` — site footer.
- `layouts/home.html` — home page template.
- `layouts/list.html` — section list template (Work index).
- `layouts/page.html` — single-page template (collection / About / Contact).
- `content/_index.md` — home content.
- `content/work/_index.md` — Work section content.
- `content/work/collection-one.md`, `content/work/collection-two.md` — placeholder collections.
- `content/about.md`, `content/contact.md` — About / Contact pages.
- `archetypes/default.md` — new-content template.
- `static/CNAME` — custom domain marker.
- `.github/workflows/deploy.yml` — GitHub Pages deploy workflow.
- `README.md` — dev + deploy + Cloudflare/DNS docs.

---

## Task 1: Node project + tooling config

**Files:**
- Create: `package.json`
- Create: `tsconfig.json`
- Create: `.gitignore`
- Generated: `package-lock.json`

- [ ] **Step 1: Create `package.json`**

```json
{
  "name": "stevenconnell-com",
  "version": "0.1.0",
  "private": true,
  "description": "Portfolio site for Steven Connell",
  "scripts": {
    "dev": "hugo server -D",
    "build": "hugo --gc --minify",
    "typecheck": "tsc --noEmit"
  },
  "devDependencies": {
    "@tailwindcss/cli": "^4.0.0",
    "@tailwindcss/typography": "^0.5.16",
    "@types/alpinejs": "^3.13.11",
    "tailwindcss": "^4.0.0",
    "typescript": "^5.7.0"
  },
  "dependencies": {
    "alpinejs": "^3.14.9"
  }
}
```

- [ ] **Step 2: Create `tsconfig.json`**

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "noEmit": true,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "types": []
  },
  "include": ["assets/js/**/*.ts"]
}
```

- [ ] **Step 3: Create `.gitignore`**

```gitignore
# Hugo build output
/public/
/resources/_gen/
.hugo_build.lock
hugo_stats.json

# Node
/node_modules/

# Editor / OS
.DS_Store
*.log

# Env
.env
.env.local
```

- [ ] **Step 4: Install dependencies (generates lockfile)**

Run: `npm install`
Expected: completes without error; creates `node_modules/` and `package-lock.json`.

- [ ] **Step 5: Verify TypeScript is available**

Run: `npx tsc --version`
Expected: prints `Version 5.x.x`.

- [ ] **Step 6: Commit**

```bash
git add package.json package-lock.json tsconfig.json .gitignore
git commit -m "chore: 🔧 add node tooling, typescript, and gitignore"
```

---

## Task 2: Hugo site configuration

**Files:**
- Create: `hugo.yaml`

- [ ] **Step 1: Create `hugo.yaml`**

```yaml
baseURL: "https://stevenconnell.com/"
languageCode: "en-us"
title: "Steven Connell"

params:
  description: "Portfolio of Steven Connell, fashion designer and SCAD senior."
  tagline: "Fashion designer. Rising senior at Savannah College of Art & Design."

menu:
  main:
    - name: Work
      pageRef: /work
      weight: 10
    - name: About
      pageRef: /about
      weight: 20
    - name: Contact
      pageRef: /contact
      weight: 30

build:
  buildStats:
    enable: true
  cachebusters:
    - source: 'assets/notwatching/hugo_stats\.json'
      target: css
    - source: '(postcss|tailwind)\.config\.js'
      target: css

module:
  mounts:
    - source: assets
      target: assets
    - disableWatch: true
      source: hugo_stats.json
      target: assets/notwatching/hugo_stats.json
```

- [ ] **Step 2: Verify config parses**

Run: `hugo config | grep -i "title"`
Expected: output contains `title = 'Steven Connell'` (Hugo prints resolved config as TOML).

- [ ] **Step 3: Commit**

```bash
git add hugo.yaml
git commit -m "chore: 🔧 add hugo site config with tailwind build wiring"
```

---

## Task 3: Base layout + Tailwind CSS pipeline

**Files:**
- Create: `assets/css/main.css`
- Create: `layouts/baseof.html`
- Create: `layouts/_partials/head.html`
- Create: `layouts/_partials/css.html`
- Create: `layouts/_partials/header.html`
- Create: `layouts/_partials/footer.html`
- Create: `layouts/home.html`
- Create: `content/_index.md`

- [ ] **Step 1: Create `assets/css/main.css`**

```css
@import "tailwindcss";
@plugin "@tailwindcss/typography";
@source "hugo_stats.json";

@theme {
  --font-sans: ui-sans-serif, system-ui, sans-serif;
}

[x-cloak] {
  display: none !important;
}
```

- [ ] **Step 2: Create `layouts/_partials/css.html`** (official Hugo + Tailwind v4 recipe)

```go-html-template
{{ with resources.Get "css/main.css" }}
  {{ $opts := dict "minify" (not hugo.IsDevelopment) }}
  {{ with . | css.TailwindCSS $opts }}
    {{ if hugo.IsDevelopment }}
      <link rel="stylesheet" href="{{ .RelPermalink }}">
    {{ else }}
      {{ with . | fingerprint }}
        <link rel="stylesheet" href="{{ .RelPermalink }}" integrity="{{ .Data.Integrity }}" crossorigin="anonymous">
      {{ end }}
    {{ end }}
  {{ end }}
{{ end }}
```

- [ ] **Step 3: Create `layouts/_partials/head.html`**

```go-html-template
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>{{ if .IsHome }}{{ site.Title }}{{ else }}{{ .Title }} · {{ site.Title }}{{ end }}</title>
{{ $desc := or .Description site.Params.description }}
{{ with $desc }}<meta name="description" content="{{ . }}">{{ end }}
```

- [ ] **Step 4: Create `layouts/_partials/header.html`**

```go-html-template
<header class="border-b border-neutral-200" x-data="{ open: false }">
  <div class="mx-auto max-w-5xl px-4 flex items-center justify-between h-16">
    <a href="{{ site.Home.RelPermalink }}" class="text-lg font-semibold tracking-tight">{{ site.Title }}</a>
    <nav class="hidden sm:flex gap-6">
      {{ range site.Menus.main }}
        {{ $u := .URL }}{{ with .Page }}{{ $u = .RelPermalink }}{{ end }}
        <a href="{{ $u }}" class="text-sm hover:text-neutral-500">{{ .Name }}</a>
      {{ end }}
    </nav>
    <button type="button" class="sm:hidden text-sm" @click="open = !open" :aria-expanded="open" aria-label="Toggle menu">
      <span x-show="!open">Menu</span>
      <span x-show="open" x-cloak>Close</span>
    </button>
  </div>
  <nav x-show="open" x-cloak class="sm:hidden border-t border-neutral-200 px-4 py-3 flex flex-col gap-3">
    {{ range site.Menus.main }}
      {{ $u := .URL }}{{ with .Page }}{{ $u = .RelPermalink }}{{ end }}
      <a href="{{ $u }}" class="text-sm" @click="open = false">{{ .Name }}</a>
    {{ end }}
  </nav>
</header>
```

- [ ] **Step 5: Create `layouts/_partials/footer.html`**

```go-html-template
<footer class="border-t border-neutral-200 mt-16">
  <div class="mx-auto max-w-5xl px-4 py-8 text-sm text-neutral-500 flex flex-col sm:flex-row justify-between gap-2">
    <p>© {{ now.Year }} {{ site.Title }}</p>
    <p>Fashion Design · SCAD</p>
  </div>
</footer>
```

- [ ] **Step 6: Create `layouts/baseof.html`**

```go-html-template
<!DOCTYPE html>
<html lang="{{ or site.Language.LanguageCode "en" }}" class="h-full">
  <head>
    {{ partial "head.html" . }}
    {{ with (templates.Defer (dict "key" "global")) }}
      {{ partial "css.html" . }}
    {{ end }}
  </head>
  <body class="min-h-full flex flex-col bg-white text-neutral-900 antialiased">
    {{ partial "header.html" . }}
    <main class="flex-1">
      {{ block "main" . }}{{ end }}
    </main>
    {{ partial "footer.html" . }}
  </body>
</html>
```

- [ ] **Step 7: Create `layouts/home.html`**

```go-html-template
{{ define "main" }}
<section class="mx-auto max-w-5xl px-4 py-24">
  <h1 class="text-4xl sm:text-6xl font-semibold tracking-tight">{{ site.Title }}</h1>
  <p class="mt-4 text-lg text-neutral-600 max-w-prose">{{ site.Params.tagline }}</p>
  <div class="mt-8">
    <a href="{{ with site.GetPage "/work" }}{{ .RelPermalink }}{{ end }}" class="inline-block border border-neutral-900 px-5 py-2 text-sm hover:bg-neutral-900 hover:text-white transition-colors">View Work</a>
  </div>
  {{ with .Content }}<div class="prose mt-12">{{ . }}</div>{{ end }}
</section>
{{ end }}
```

- [ ] **Step 8: Create `content/_index.md`**

```markdown
---
title: "Steven Connell"
---

Placeholder home introduction. The full design and copy arrive later.
```

- [ ] **Step 9: Build the site**

Run: `hugo --gc`
Expected: exits 0; prints a page count; no ERROR lines.

- [ ] **Step 10: Verify the home page and compiled CSS**

Run: `grep -q "View Work" public/index.html && echo HOME_OK`
Expected: prints `HOME_OK`.

Run: `grep -oE '/css/main[^"]*\.css' public/index.html | head -1`
Expected: prints a stylesheet path (e.g. `/css/main.min.<hash>.css`).

Run: `find public -name 'main*.css' -exec grep -l 'max-width' {} \;`
Expected: prints the compiled CSS file path, confirming Tailwind produced real utility CSS (the `.prose`/container styles include `max-width`).

- [ ] **Step 11: Commit**

```bash
git add assets/css/main.css layouts content/_index.md
git commit -m "feat: 💄 add base layout and tailwind css pipeline"
```

---

## Task 4: TypeScript + Alpine.js interactivity

**Files:**
- Create: `assets/js/main.ts`
- Create: `layouts/_partials/js.html`
- Modify: `layouts/baseof.html` (add the JS partial in `<head>`)

- [ ] **Step 1: Create `assets/js/main.ts`**

```typescript
import Alpine from 'alpinejs'

declare global {
  interface Window {
    Alpine: typeof Alpine
  }
}

window.Alpine = Alpine
Alpine.start()
```

- [ ] **Step 2: Create `layouts/_partials/js.html`**

```go-html-template
{{ with resources.Get "js/main.ts" }}
  {{ $opts := dict "minify" (not hugo.IsDevelopment) "target" "es2020" }}
  {{ with . | js.Build $opts }}
    {{ if hugo.IsDevelopment }}
      <script src="{{ .RelPermalink }}" defer></script>
    {{ else }}
      {{ with . | fingerprint }}
        <script src="{{ .RelPermalink }}" integrity="{{ .Data.Integrity }}" crossorigin="anonymous" defer></script>
      {{ end }}
    {{ end }}
  {{ end }}
{{ end }}
```

- [ ] **Step 3: Wire the JS partial into `layouts/baseof.html`**

Change the `<head>` block so it reads:

```go-html-template
  <head>
    {{ partial "head.html" . }}
    {{ with (templates.Defer (dict "key" "global")) }}
      {{ partial "css.html" . }}
    {{ end }}
    {{ partial "js.html" . }}
  </head>
```

- [ ] **Step 4: Typecheck the TypeScript**

Run: `npm run typecheck`
Expected: exits 0, no output (no type errors).

- [ ] **Step 5: Build and verify the bundled script**

Run: `hugo --gc`
Expected: exits 0, no ERROR lines.

Run: `grep -oE '/js/main[^"]*\.js' public/index.html | head -1`
Expected: prints a script path (e.g. `/js/main.<hash>.js`).

Run: `find public -name 'main*.js' -exec grep -l 'Alpine' {} \;`
Expected: prints the JS file path, confirming Alpine.js was bundled into the output (the `window.Alpine=` assignment survives minification; do NOT grep for `x-data` — that literal never appears in the compiled bundle).

- [ ] **Step 6: Manually verify the mobile toggle (optional but recommended)**

Run: `hugo server` then open `http://localhost:1313` and narrow the window below `640px`.
Expected: the "Menu" button appears; clicking it reveals the nav links; clicking "Close" hides them. Stop the server with Ctrl-C.

- [ ] **Step 7: Commit**

```bash
git add assets/js/main.ts layouts/_partials/js.html layouts/baseof.html
git commit -m "feat: ✨ add typescript pipeline and alpine mobile nav"
```

---

## Task 5: Content pages + remaining layouts

**Files:**
- Create: `layouts/list.html`
- Create: `layouts/page.html`
- Create: `content/work/_index.md`
- Create: `content/work/collection-one.md`
- Create: `content/work/collection-two.md`
- Create: `content/about.md`
- Create: `content/contact.md`

- [ ] **Step 1: Create `layouts/list.html`**

```go-html-template
{{ define "main" }}
<section class="mx-auto max-w-5xl px-4 py-16">
  <h1 class="text-3xl font-semibold tracking-tight">{{ .Title }}</h1>
  {{ with .Content }}<div class="prose mt-4">{{ . }}</div>{{ end }}
  <div class="mt-10 grid gap-8 sm:grid-cols-2">
    {{ range .Pages }}
      <a href="{{ .RelPermalink }}" class="group block">
        <div class="aspect-[4/5] bg-neutral-100 group-hover:bg-neutral-200 transition-colors"></div>
        <h2 class="mt-3 text-lg font-medium">{{ .Title }}</h2>
        {{ with .Params.summary }}<p class="text-sm text-neutral-500">{{ . }}</p>{{ end }}
      </a>
    {{ end }}
  </div>
</section>
{{ end }}
```

- [ ] **Step 2: Create `layouts/page.html`**

```go-html-template
{{ define "main" }}
<article class="mx-auto max-w-3xl px-4 py-16">
  <h1 class="text-3xl font-semibold tracking-tight">{{ .Title }}</h1>
  {{ with .Params.summary }}<p class="mt-2 text-neutral-500">{{ . }}</p>{{ end }}
  <div class="prose mt-8">{{ .Content }}</div>
</article>
{{ end }}
```

- [ ] **Step 3: Create `content/work/_index.md`**

```markdown
---
title: "Work"
---

Selected collections and projects. Placeholder listing until full content is added.
```

- [ ] **Step 4: Create `content/work/collection-one.md`**

```markdown
---
title: "Collection One"
date: 2026-01-01
summary: "A placeholder collection."
---

Placeholder description for Collection One.
```

- [ ] **Step 5: Create `content/work/collection-two.md`**

```markdown
---
title: "Collection Two"
date: 2026-02-01
summary: "Another placeholder collection."
---

Placeholder description for Collection Two.
```

- [ ] **Step 6: Create `content/about.md`**

```markdown
---
title: "About"
summary: "Fashion designer and rising senior at SCAD."
---

Placeholder bio for Steven Connell. Full about copy arrives later.
```

- [ ] **Step 7: Create `content/contact.md`**

```markdown
---
title: "Contact"
summary: "Get in touch."
---

- Email: [hello@stevenconnell.com](mailto:hello@stevenconnell.com)
- Instagram: [@stevenconnell](https://instagram.com/)
```

- [ ] **Step 8: Build and verify all pages render**

Run: `hugo --gc`
Expected: exits 0, no ERROR lines.

Run: `for p in work work/collection-one work/collection-two about contact; do test -f "public/$p/index.html" && echo "OK $p" || echo "MISSING $p"; done`
Expected: five `OK` lines, no `MISSING`.

Run: `grep -q "Collection One" public/work/index.html && echo LIST_OK`
Expected: prints `LIST_OK` (the Work list renders its child collections).

- [ ] **Step 9: Commit**

```bash
git add layouts/list.html layouts/page.html content
git commit -m "feat: 📝 add work, about, and contact pages"
```

---

## Task 6: Archetype, CNAME, and full production build

**Files:**
- Create: `archetypes/default.md`
- Create: `static/CNAME`

- [ ] **Step 1: Create `archetypes/default.md`**

```markdown
---
title: "{{ replace .File.ContentBaseName `-` ` ` | title }}"
date: {{ .Date }}
draft: true
---
```

- [ ] **Step 2: Create `static/CNAME`**

```text
stevenconnell.com
```

- [ ] **Step 3: Run the full production build**

Run: `npm run typecheck && hugo --gc --minify --baseURL "https://stevenconnell.com/"`
Expected: typecheck exits 0; Hugo exits 0 with no ERROR lines.

- [ ] **Step 4: Verify the CNAME is published**

Run: `cat public/CNAME`
Expected: prints `stevenconnell.com`.

- [ ] **Step 5: Verify the archetype works**

Run: `hugo new work/scratch-test.md && test -f content/work/scratch-test.md && echo ARCHETYPE_OK`
Expected: prints `ARCHETYPE_OK`.

Run (cleanup): `rm content/work/scratch-test.md`
Expected: file removed (do not commit the scratch file).

- [ ] **Step 6: Commit**

```bash
git add archetypes/default.md static/CNAME
git commit -m "chore: 🔧 add archetype and custom domain CNAME"
```

---

## Task 7: GitHub Actions deploy workflow

**Files:**
- Create: `.github/workflows/deploy.yml`

- [ ] **Step 1: Create `.github/workflows/deploy.yml`**

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: ["main"]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

defaults:
  run:
    shell: bash

jobs:
  build:
    runs-on: ubuntu-latest
    env:
      HUGO_VERSION: 0.157.0
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "22"
          cache: "npm"
      - name: Install Node dependencies
        run: npm ci
      - name: Type check
        run: npm run typecheck
      - name: Install Hugo CLI
        run: |
          wget -O "${{ runner.temp }}/hugo.deb" "https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}/hugo_extended_${HUGO_VERSION}_linux-amd64.deb" \
          && sudo dpkg -i "${{ runner.temp }}/hugo.deb"
      - name: Setup Pages
        id: pages
        uses: actions/configure-pages@v5
      - name: Build with Hugo
        env:
          HUGO_ENVIRONMENT: production
        run: hugo --gc --minify --baseURL "${{ steps.pages.outputs.base_url }}/"
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: ./public

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

- [ ] **Step 2: Verify the workflow YAML is well-formed**

Run: `hugo --version >/dev/null; python3 -c "import yaml,sys; yaml.safe_load(open('.github/workflows/deploy.yml')); print('YAML_OK')"`
Expected: prints `YAML_OK`.

- [ ] **Step 3: Commit**

```bash
git add .github/workflows/deploy.yml
git commit -m "ci: 👷 add github pages deploy workflow"
```

---

## Task 8: README with dev + deploy + Cloudflare docs

**Files:**
- Modify: `README.md`

- [ ] **Step 1: Replace `README.md` with the full docs**

```markdown
# StevenConnell.com

Portfolio site for Steven Connell — fashion designer, rising senior at Savannah College of Art & Design (SCAD).

Built with [Hugo](https://gohugo.io) (extended), [Tailwind CSS v4](https://tailwindcss.com), TypeScript, and [Alpine.js](https://alpinejs.dev). The visual theme is a neutral placeholder; the full design is developed separately and applied later.

## Prerequisites

- [Hugo extended](https://gohugo.io/installation/) v0.157+
- Node.js 22+

## Local development

```bash
npm install       # first time only
npm run dev        # hugo server with drafts at http://localhost:1313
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
   - `A @ 185.199.108.153`
   - `A @ 185.199.109.153`
   - `A @ 185.199.110.153`
   - `A @ 185.199.111.153`
   - `AAAA @ 2606:50c0:8000::153`
   - `AAAA @ 2606:50c0:8001::153`
   - `AAAA @ 2606:50c0:8002::153`
   - `AAAA @ 2606:50c0:8003::153`
   - `CNAME www stevenconnell.com` (proxied is fine)
2. Wait until **GitHub → Settings → Pages** shows the certificate issued for `stevenconnell.com`, then enable **Enforce HTTPS** there.
3. Switch the apex records to **Proxied** (orange cloud) in Cloudflare.
4. In Cloudflare **SSL/TLS**, set encryption mode to **Full** and enable **Always Use HTTPS**.
5. Add a cache rule for fingerprinted assets (`/css/*` and `/js/*`): cache eligible, long edge TTL — safe because Hugo fingerprints filenames.

> **Why this order:** enabling Cloudflare proxy + Full-strict before GitHub has issued its certificate causes an HTTPS redirect loop. Let GitHub issue the cert over DNS-only first, then turn on the proxy.

## Roadmap

- Apply the finished Claude Design theme (edit `assets/css/main.css` tokens + `layouts/_partials`).
- Add real content archetypes and metadata definitions for collections.
```

- [ ] **Step 2: Verify the build still succeeds**

Run: `hugo --gc --minify`
Expected: exits 0, no ERROR lines.

- [ ] **Step 3: Commit**

```bash
git add README.md
git commit -m "docs: 📝 document dev, deploy, and cloudflare dns setup"
```

---

## Final verification

- [ ] **Step 1: Clean full build from scratch**

Run: `rm -rf public resources && npm run typecheck && hugo --gc --minify --baseURL "https://stevenconnell.com/"`
Expected: typecheck exits 0; Hugo exits 0, no ERROR lines.

- [ ] **Step 2: Confirm every expected route exists**

Run: `for p in index work/index work/collection-one/index work/collection-two/index about/index contact/index; do test -f "public/$p.html" && echo "OK $p" || echo "MISSING $p"; done && cat public/CNAME`
Expected: six `OK` lines and `stevenconnell.com`.

- [ ] **Step 3: Confirm git tree is clean**

Run: `git status --porcelain`
Expected: no output (all work committed; `public/`, `resources/`, `node_modules/`, `hugo_stats.json` are gitignored).
