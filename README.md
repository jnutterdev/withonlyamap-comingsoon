# withonlyamap.com

Dark speculative fiction anthology zine. Built with Astro + TinaCMS.

---

## Status

🚧 Pre-development — holding page live, full site not yet in active build.

---

## Stack

- [Astro](https://astro.build) — static site framework
- [TinaCMS](https://tina.io) — git-backed CMS
- Scoped CSS + CSS custom properties
- GitHub Actions for CI/CD
- Self-hosted VPS

---

## Fonts

Loaded via Google Fonts:

- **Bebas Neue** — display / headlines
- **Crimson Pro** — body / editorial
- **DM Mono** — metadata / UI

---

## Local Development

> These instructions apply once the full Astro site is scaffolded. For now, only the holding page exists.

```bash
npm install
npm run dev
```

TinaCMS local mode:

```bash
npx tinacms dev -c "astro dev"
```

---

## Project Structure

```
/
├── public/
│   └── fonts, static assets
├── src/
│   ├── components/
│   ├── content/
│   │   ├── issues/
│   │   └── stories/
│   ├── layouts/
│   └── pages/
├── tina/
│   └── config.ts
└── astro.config.mjs
```

---

## Holding Page

The current live page is a single self-contained HTML file (`index.html`) with no dependencies beyond Google Fonts. It can be deployed directly to the webroot without a build step.

**To update copy or styles**, edit `index.html` directly — no build process needed until the full Astro site replaces it.

---

## Design Reference

See `withonlyamap-site-brief.md` for full palette, typography, aesthetic direction, and planned page structure.

---

## Content Model (Planned)

### Issue

```
title: string
slug: string
publishedDate: date
description: string
coverImage: image
stories: Story[]
```

### Story

```
title: string
slug: string
author: string
issue: reference → Issue
body: rich text
excerpt: string
tags: string[]
```

---

## Deployment

CI/CD via GitHub Actions on push to `main`. Deploys to self-hosted VPS via SSH.

> CI/CD config to be written when full site build begins.

---

## License

Fiction and editorial content © respective authors. Site code MIT.

---

## Contact

dispatch@withonlyamap.com
