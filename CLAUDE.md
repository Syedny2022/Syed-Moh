# CLAUDE.md

Repo: **Syedny2022/Syed-Moh** — the personal site / founder hub for **Syed Moh (Moh)**.
Live at **https://zyvibe.me**.

## What this is
A single-page **static site**. No framework, no build step, no dependencies.
- `index.html` lives at the **repo root** and is the entire page (inline CSS + JS).
- Images referenced by it: `/assets/syed-moh.jpg` (hero) and `/assets/syed-moh-about.jpg` (about).

## Deployment — do NOT change the shape of this
- **Cloudflare Pages**, connected to this repo, production branch `main`.
- Build command: *(none)* · Build output directory: **`/` (the repo root)**.
- Custom domain **zyvibe.me** is set in the Cloudflare Pages dashboard (not via a repo `CNAME` file).
- Every push to `main` triggers a Pages build automatically.

**Do NOT** move `index.html` into `public/` or any subfolder, do NOT add a bundler / build step, and do NOT re-introduce Cloudflare Workers (`wrangler.toml`, `src/`, `package.json`) or a GitHub-Pages `CNAME` — those were intentionally removed. The site must keep building from the repo root.

## Files
- `index.html` — the page
- `assets/` — images (`syed-moh.jpg` 560×700, `syed-moh-about.jpg` 460×575)
- `sitemap.xml`, `robots.txt` — SEO; both resolve to `https://zyvibe.me/`
- `_headers` — Cloudflare Pages security + cache headers

## Design system
- Swiss Minimalist “Kanton Dark”. Palette: bg `#111214` / surface `#18191c`, text `#f4f3ee`, accent **Swiss Vermilion `#e05a47`**, 1px hairline borders.
- Fonts: Space Grotesk (display), Inter (body), Space Mono (labels).
- Light/dark toggle persisted in `localStorage` key `zyvibe:theme`.

## Content / positioning
- **Syed Moh — backend engineer & solo founder** building the Zyvibe Network. Not a freelancer, not an agency.
- Four-pillar network, each linked: zyvibe.com (AI-agent directory), seo.zyvibe.com (SEO software directory), blog.zyvibe.com (guides), zyvibe.me (this founder hub).
- Blueprints = modular self-serve playbooks. No retainers, no agency services, no $1,999 sprint, no $9 report.

## Analytics / SEO
- Google tag **GT-NNXKN8VR** in `<head>` with a cross-domain linker for zyvibe.com, seo.zyvibe.com, blog.zyvibe.com, zyvibe.me.
- JSON-LD Person + WebSite; canonical + Open Graph + Twitter all `https://zyvibe.me/`.

## Open TODO
- Contact section: X and LinkedIn links read “to confirm” until real handles are added.
