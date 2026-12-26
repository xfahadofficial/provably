# Provably — Multi-page website

A responsive multi-page skills certification platform demo built with React, TypeScript, Vite, Tailwind CSS, Motion and Lucide.

## Pages
- `/provably/#/` — Animated Provably hero, product overview and how it works
- `/provably/#/certifications` — Searchable and filterable certification catalog
- `/provably/#/business` — Organization solutions
- `/provably/#/resources` — Guides and insights
- `/provably/#/about` — Mission and values
- `/provably/#/contact` — Contact form demo with client-side success state
- `/provably/#/verify` — Credential verification demo (sample ID: `PRV-2026-10482`)

## Run locally

```bash
npm install
npm run dev
```

## Production build

```bash
npm run build
npm run preview
```

## GitHub Pages deployment

The GitHub Actions workflow builds the site and deploys `dist` when changes are pushed to `main`. In the repository settings, set **Settings → Pages → Build and deployment → Source** to **GitHub Actions**. The Vite base path is `/provably/`, and hash-based routes continue to work after refresh.

The contact form and credential lookup are front-end demonstrations; the contact form does not submit data and verification only recognizes its sample record. Connect a form service/backend and a credential verification API before using these features in production.
