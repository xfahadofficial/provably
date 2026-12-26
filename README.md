# Provably — Multi-page website

A responsive multi-page skills certification platform demo built with React, TypeScript, Vite, Tailwind CSS, Motion and Lucide.

## Pages
- `/` — Animated Provably hero, product overview and how it works
- `/certifications` — Searchable and filterable certification catalog
- `/business` — Organization solutions
- `/resources` — Guides and insights
- `/about` — Mission and values
- `/contact` — Contact form demo with client-side success state
- `/verify` — Credential verification demo (sample ID: `PRV-2026-10482`)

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

The contact form and credential lookup are front-end demonstrations. Connect a backend/API before using them in production. Configure your hosting provider for SPA fallback so direct visits to nested paths serve `index.html`.
