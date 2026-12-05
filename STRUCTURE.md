# STRUCTURE.md

```
Syed-Moh/
├─ index.html        # the entire page — root-served, do not move
├─ assets/
│  ├─ syed-moh.jpg        # hero portrait (560×700)
│  └─ syed-moh-about.jpg  # about portrait (460×575)
├─ sitemap.xml       # -> https://zyvibe.me/
├─ robots.txt        # -> sitemap
├─ _headers          # Cloudflare Pages headers
├─ CLAUDE.md
├─ STRUCTURE.md
└─ README.md
```

## Rules
- **Static site, no build.** Cloudflare Pages serves the repo **root**. Build command empty, output dir `/`.
- `index.html` stays at the root. Image paths inside it are `/assets/...`.
- Do **not** add `public/`, a bundler, Cloudflare Workers, or a GitHub-Pages `CNAME`.
- To edit the site: edit `index.html` (or files in `assets/`) directly, commit, push to `main`; Cloudflare Pages redeploys automatically.
