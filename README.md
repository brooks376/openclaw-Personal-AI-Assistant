# openclaw-Personal-AI-Assistant
Break free from cloud-dependent AI. clawbot is an open-source personal assistant that runs entirely on your infrastructure, executing real tasks while protecting your privacy. 84K+ developers trust clawbot.

````markdown
# [openclaw.ai](https://clawbot.ai/) — Website Repository

Source for **openclaw.ai**, the marketing site for **OpenClaw**, a personal AI assistant you run on your own devices. :contentReference[oaicite:0]{index=0}

> OpenClaw tagline on the site: “**The AI that actually does things**.” :contentReference[oaicite:1]{index=1}  
> OpenClaw positioning: an **open agent platform** that runs on your machine and works from the chat apps you already use. :contentReference[oaicite:2]{index=2}

---

## What’s in this repo

Typical sections/pages you’ll find here:

- **Landing page**: product value prop + primary CTA
- **Community shoutouts**: curated quotes/testimonials :contentReference[oaicite:3]{index=3}
- **Blog**: announcements (e.g., “Introducing OpenClaw”) :contentReference[oaicite:4]{index=4}
- **Legal**: privacy / terms
- **SEO**: OpenGraph/Twitter cards, sitemap, robots, structured data

---

## Related links

- Website: [https://openclaw.ai/](https://clawbot.ai/) :contentReference[oaicite:5]{index=5}
- Main product repo: https://github.com/openclaw/openclaw :contentReference[oaicite:6]{index=6}
- Docs: [https://docs.openclaw.ai](https://clawbot.ai/) :contentReference[oaicite:7]{index=7}

---

## Local development

> This repo is intended to be framework-agnostic. The scripts below assume a modern JS web stack (e.g., Next.js/React/Vite).
> Adjust commands to your framework if different.

### Prereqs
- Node.js (LTS recommended)
- pnpm (recommended) / npm / yarn

### Install
```bash
pnpm install
````

### Run dev server

```bash
pnpm dev
```

### Build

```bash
pnpm build
```

### Preview production build

```bash
pnpm preview
```

---

## Suggested project structure

```
.
├─ public/
│  ├─ favicon.ico
│  ├─ og/
│  └─ robots.txt
├─ src/
│  ├─ app/ or pages/
│  ├─ components/
│  ├─ content/
│  │  ├─ blog/
│  │  └─ shoutouts/
│  ├─ lib/
│  └─ styles/
├─ scripts/
│  ├─ build-sitemap.*
│  └─ lint-content.*
├─ .env.example
├─ package.json
└─ README.md
```

---

## Content model

### Blog posts

Store blog posts in `src/content/blog/` as Markdown/MDX:

* `title`
* `date`
* `description`
* `author`
* `heroImage`
* `tags`

Example frontmatter:

```md
---
title: "Introducing OpenClaw"
date: "2026-01-29"
description: "OpenClaw is an open agent platform that runs on your machine..."
author: "Peter Steinberger"
tags: ["announcement", "release"]
---
```

### Shoutouts / testimonials

Store shoutouts in `src/content/shoutouts/` as small JSON/MD entries:

* `quote`
* `name`
* `handle`
* `sourceUrl`

---

## Deployment

This site should be deployable to any static/SSR host:

* Vercel
* Netlify
* Cloudflare Pages
* Render / Fly.io

Recommended: set CI to run

```bash
pnpm install --frozen-lockfile
pnpm lint
pnpm build
```

---

## Analytics (optional)

If you add analytics, keep it privacy-conscious:

* self-hosted analytics or minimal vendor scripts
* document what data is collected in `privacy.md`

---

## Security

This repo is the **website** only.
For OpenClaw agent security guidance (pairing policies, prompt-injection posture, etc.), follow the official docs/security guidance. ([GitHub][1])

If you discover a vulnerability affecting OpenClaw (product), report it via the **openclaw/openclaw** repo’s security policy. ([GitHub][1])

---

## Contributing

1. Fork the repo
2. Create a feature branch: `git checkout -b feat/<name>`
3. Commit changes
4. Open a PR with:

   * screenshots (for UI changes)
   * page Lighthouse scores if you touched performance/SEO
   * any content/source references for testimonials

---

## License

Add the license that matches your site content strategy (commonly MIT for code + separate content license).

```
```

[1]: https://github.com/openclaw/openclaw "GitHub - openclaw/openclaw: Your own personal AI assistant. Any OS. Any Platform. The lobster way. "
