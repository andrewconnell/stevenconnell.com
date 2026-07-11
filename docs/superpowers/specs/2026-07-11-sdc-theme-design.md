# Steven Connell Portfolio — Design System Theme Application

Date: 2026-07-11
Status: Approved

## Context

The core scaffold (see `2026-07-04-portfolio-scaffold-design.md`) shipped a deployable Hugo site with a deliberately neutral Tailwind placeholder theme, built so the real design could "drop into" it via `assets/css/main.css` tokens and the `layouts/_partials`. That real design now exists: a **Claude Design** design-system project named "Steven Connell" (`1ecc6b9f-306f-4cc8-8e39-a46e4333907f`), authored specifically for this Hugo site. It ships a `HUGO.md` integration contract, token CSS files, React reference components, a full click-through UI kit, and ready-to-copy sample content.

This spec covers **applying that design system to the Hugo site**: porting its tokens and component visuals into the templates, self-hosting its fonts, and replacing the placeholder content with the design system's sample content so the theme is proven end-to-end. The site stays `noindex` until launch, so real photography and final copy land later; this work makes the theme real and correct against a realistic content model.

## The design system in brief

Stark monochrome, typography-forward, photography-first, near-zero chrome. Warm-neutral ink (`--ink-900 #14110F`) on warm paper (`--paper-50 #FAF9F6`), **no accent hue** — interaction is expressed through opacity and a single underline, never color. Two families: **Hanken Grotesk** (UI, nav, labels, most body) and **Newsreader** (display, wordmark, long-form serif prose). UPPERCASE + `0.14em` tracking is reserved for nav/labels/buttons; sentence case everywhere else. Square corners, hairline (1px) borders, no shadows in base layouts, slow honest fades (`~520ms` ease-out, respecting `prefers-reduced-motion`). Iconless by design — the wordmark is the logo; Unicode arrows (`← → ↗`) carry direction. Voice is quiet, first-person, plainspoken; no emoji, no exclamation points, no marketing CTAs.

## Goals

- Port the design system's tokens and component visuals into the existing Hugo templates with high fidelity.
- Self-host the two font families through the Hugo asset pipeline (no third-party CDN dependency).
- Replace placeholder content with the design system's sample content, exercising the full project schema (`credits`, `gallery`, `cover`, `category`, multi- and single-image bundles).
- Add a real image pipeline (Hugo `image.Process`) with responsive `srcset`, WebP, and lazy loading.
- Keep the site deployable and green (`typecheck` + `hugo --minify`) throughout.

## Non-Goals

- Real portfolio photography and final marketing copy (Steven supplies these later; grayscale placeholders stand in).
- Launch/go-public actions — the site stays `noindex`; flipping that is a separate, deliberate step.
- Licensed reference fonts — Hanken Grotesk + Newsreader are the design system's chosen OFL substitutes; swapping in licensed faces later is a token edit.
- Dark mode, a lightbox, or Work-category filtering — not in the base design system; deferred.
- Pushing anything back to the Claude Design project (this is a one-way read/apply).

## CSS Architecture

Mirror the pattern established in the `andrewconnell.com` spotlight theme (`themes/andrewconnell-v7-spotlight-v1`): raw tokens live in `:root` as the source of truth, a `@theme inline` block bridges them into Tailwind utilities, and templates author primarily with Tailwind utilities plus a small component-CSS escape hatch. This fits the design system cleanly because its tokens are already authored as `:root` custom properties.

`assets/css/main.css` becomes the entry point:

- `@import "tailwindcss"`, `@plugin "@tailwindcss/typography"`, `@source "hugo_stats.json"` (kept from the current pipeline).
- `@import` the design-system token files, copied near-verbatim into `assets/css/tokens/`: `colors.css`, `typography.css`, `spacing.css`. These define the `:root` custom properties (ink/paper ramps, semantic aliases, type scale, roles, spacing, motion).
- `@import "./fonts.css"` — self-hosted `@font-face` rules (see Fonts).
- `@import "./sc-components.css"` — the design system's `base.css` element resets plus the `.u-label / .u-eyebrow / .u-display / .u-prose / .u-caption / .u-link` helper classes and the `font:`-shorthand role helpers (`--role-display`, `--role-prose`) that don't express cleanly as Tailwind utilities.
- `@theme inline { … }` bridges the semantic color aliases into Tailwind color utilities (e.g. `--color-page: var(--bg-page)`, `--color-raised: var(--bg-raised)`, `--color-ink: var(--text-primary)`, `--color-muted: var(--text-muted)`, `--color-faint: var(--text-faint)`, `--color-line: var(--line)`, `--color-line-strong: var(--line-strong)`), so templates use `bg-page`, `text-ink`, `border-line`, etc.
- `@theme { … }` maps the font families (`--font-sans`, `--font-serif`) and the type scale (`--text-display`, `--text-h1`…`--text-micro`) so Tailwind emits matching utilities.

No `.dark` layer — the brand is single-theme monochrome. The `[x-cloak]` rule is removed with Alpine (see Templates).

The build stays on Hugo's native `css.TailwindCSS` transform in `_partials/css.html` — unchanged. Only the contents of `main.css` and its imports change.

## Fonts (self-hosted)

Add `assets/fonts/` containing **Hanken Grotesk** and **Newsreader** (both OFL). Prefer the **variable woff2** files — roman + italic per family (four files) — to preserve Newsreader's optical sizing and minimize bytes. `assets/css/fonts.css` declares `@font-face` with weight ranges and `font-optical-sizing: auto`, sourcing from `/fonts/…`. Fonts are Hugo-mounted so they publish under `/fonts/`. `head.html` adds `<link rel="preload" as="font" type="font/woff2" crossorigin>` for the two roman faces. This replaces the design system's Google Fonts `@import`, which is dropped.

## Content Model (adopt design-system sample content)

Replace the placeholder content with the design system's `templates/sample-content/`, structured to the `HUGO.md` schema. Remove `content/work/collection-one.md` and `collection-two.md`.

- `content/_index.md` — `title`, `eyebrow`, `statement` front-matter (home hero copy lives here).
- `content/work/tidewater/index.md` — **multi-image page bundle**: `category`, `summary`, `cover`, `featured: true`, `weight`, an ordered `credits[]` list, a `gallery[]` list (three entries with captions and `ratio`), and long-form serif body copy.
- `content/work/understudy/index.md` — **single-image page bundle**, same shape with one gallery entry; proves the single-photo project path and `featured: false`.
- `content/work/_index.md` — minimal Work index intro (authored; not in sample set).
- `content/about.md` — authored in the design-system voice (first-person, plainspoken), consistent with `About.jsx`.
- `content/contact.md` — `email` + `socials[]` front-matter and the "For commissions, collaborations, internships, or just to say hello." lede.
- `archetypes/work.md` — scaffolds the full project schema (empty `credits`/`gallery` stubs) per `HUGO.md`, replacing the default archetype for `work/`.

**Placeholder images.** The sample content ships no images. Commit lightweight grayscale placeholder JPGs into each bundle at the ratios the schema expects — `cover.jpg` (`4/5`) plus `look-01.jpg`, `look-03.jpg` (`4/5`) and `detail-01.jpg` (`16/9`) for Tidewater, `cover.jpg` for Understudy — so the image pipeline and gallery render truthfully. Steven replaces these with real photography later.

Only the two design-system-shipped bundles are scaffolded; the four additional sample projects in the UI kit's `data.js` (Salt Index, Field Notes, Paper Patterns, Low Country) are noted as optional extras Steven can add using the archetype.

## Templates → Components

Port each design-system component's markup and CSS-custom-property styling into the Hugo templates, translating React inline styles into Tailwind utilities plus the `.u-*` helpers. Do not ship React. The `HUGO.md` mapping:

| Hugo template | Design-system reference |
|---|---|
| `_partials/header.html` | `SiteHeader` — serif `WordMark` (name) left, uppercase letterspaced `NavLink`s right; active link gets a 1px underline |
| `_partials/footer.html` | `Footer` — name, location note, social links, hairline top rule |
| `home.html` | `Home.jsx` — eyebrow, serif display `statement`, "Selected Work" 3-col grid of featured `ProjectCard`s |
| `list.html` (Work) | `Work.jsx` + `ProjectCard` — full project grid |
| `single.html` (project) | `templates/project-page/` + `Figure`, `MetaList`, `Tag` — title/summary split, lede image, credits, serif copy, gallery |
| `page.html` (About/Contact) | `About.jsx` / `Contact.jsx` + `Field`, `Button` |

A dedicated `layouts/work/single.html` (or equivalent) renders the project page; About and Contact continue to use `page.html`. Contact renders a plain, iconless **direct-contact block** — the `email` as a quiet link plus the `socials[]` list — matching the brand's no-CTA voice. No contact form ships in the base build; the `Field`/`Button` styling exists in the design system if a form is wanted later.

**Responsive rules** (from the design system README): masthead stays wordmark-left / nav-right down to phone (the nav is three short words — it fits); Work grid is 3 → 2 → 1 columns keeping the tight grid gap; project split grids and About/Contact splits stack below 1024px; display type clamps down on small screens (`clamp(2rem, 8vw, var(--text-display))`); nav/button tap targets are ≥ 44px on touch.

**Simplification — remove Alpine.js.** The design system explicitly favors a visible three-word text nav over a hamburger, so the mobile-menu toggle is unnecessary. Removing it makes the site fully JS-free (on-brand): drop `assets/js/main.ts`, the `alpinejs` + `@types/alpinejs` dependencies, the `_partials/js.html` include (and its use in `baseof.html`), the `x-data`/`x-show`/`x-cloak` markup, and the `[x-cloak]` CSS. Since no `.ts` remains, remove `tsconfig.json` and the `typecheck` npm script, and delete the typecheck step from `.github/workflows/deploy.yml`.

## Image Pipeline

`ProjectCard` and the project page use Hugo `image.Process` on bundle resources: generate responsive `srcset` at ~480 / 800 / 1200 / 1800px with `sizes` matching the grid, prefer WebP with a JPG fallback, `loading="lazy"` below the fold. Cover images are processed to a consistent `4/5` crop for a tidy index grid; gallery figures honor their declared `ratio` (`natural | 3/4 | 4/5 | 1/1 | 16/9`). Grayscale is treated as an art-direction choice in the source images, not a CSS filter, so color images can coexist later.

## Success Criteria

- `hugo --gc --minify` builds with zero errors and no template warnings; the deploy workflow stays green (with the typecheck step adjusted for the JS removal).
- `hugo server` renders Home (eyebrow + serif statement + Selected Work grid), Work (Tidewater + Understudy cards), a multi-image project page (Tidewater: lede, credits, serif copy, gallery), a single-image project page (Understudy), About, and Contact — all responsive across the phone / tablet / desktop breakpoints.
- Fonts load self-hosted from `/fonts/` (no network request to fonts.googleapis.com).
- The rendered site visually matches the design system's UI kit: monochrome, square corners, hairline rules, serif display + grotesque UI, opacity-only hover, no shadows.
- No Alpine.js or client-side JavaScript ships.
- The theme reads from tokens such that swapping licensed fonts or real photography later is a token/asset edit, not a restructure.
