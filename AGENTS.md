nicholai.work - agent guide
===

what this is
---

nicholai.work is a single static page: name, one-line bio, and a list of links. no scroll, dark only, almost no styling. keep it that way. new content belongs on the writing site (`writing/`, blog.nicholai.work), not here.

layout
---

- [[src/pages/index.astro|src/pages/index.astro]]: the whole site. links live in the `links` array at the top; styles are the inline `<style>` block.
- [[src/pages/404.astro|src/pages/404.astro]]: one-line not-found page.
- `public/`: favicons, `_redirects` (`/blog/*` and `/rss.xml` go to blog.nicholai.work), and standalone pages served as-is (`crosstrek-wrx-swap.html`, `signet-native-substrate.html`, `signet-north-star/`).
- `worker/`: Rust Cloudflare worker on the `nicholai.work/*` route. Serves an ANSI page to terminal clients (curl etc.) and proxies everything else to the Pages origin. Deployed separately with wrangler from that folder.
- `writing/`: the blog, its own Astro project and its own deploy workflow.

style
---

- colors: background `#0b0d11`, text `#ffffff`, muted `#94a3b8`, accent `#dd4132` (link hover only).
- font: Schibsted Grotesk Variable, the same as the writing site.
- links are plain underlined text. no cards, icons, animation, or theme toggle.

commands
---

```bash
bun install
bun dev          # localhost:4321
bun run build    # static output in dist/
bun run deploy   # build + wrangler pages deploy (project nicholai-work-2026)
```

the root `package.json` must keep `astro` installed: `writing/` builds against the repo-root `tsconfig.json`, which extends `astro/tsconfigs/strict`.
