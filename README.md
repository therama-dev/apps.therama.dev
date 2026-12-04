# apps.therama.dev

Portfolio and deployment operations dashboard for [therama.dev](https://therama.dev) applications, built with React, TypeScript, Vite, and Tailwind CSS.

![apps.therama.dev](public/apps-therama-dev-large.png)

## Features

- **Portfolio Overview (`/`)**: Showcases featured and archived applications with status badges, technology tags, live preview links, and rendered project READMEs.
- **Project Registry (`/projects`)**: Searchable table and chart view of Vercel projects, mapping status, frameworks, production domains, and deployment counts.
- **Deployment History (`/deployments`)**: Live Vercel deployment feed with environment filtering (Production / Preview), build duration charts, per-project summaries, and commit metadata.
- **Theme Support**: Light, dark, and system theme switching.

## Tech Stack

- **Framework**: React 19, TypeScript, Vite (SWC)
- **Routing & State**: React Router v7, TanStack Query
- **UI & Charts**: Tailwind CSS v4, Radix UI (`shadcn/ui`), Recharts, Lucide Icons
- **Data & Assets**: Read-only `apps-api.therama.dev` API and Cloudflare R2 CDN (`cdn.therama.dev/apps`)
- **Hosting & CI/CD**: Vercel + GitHub Actions (`.github/workflows/deploy.yml`)

## Getting Started

```bash
git clone https://github.com/therama-dev/apps.therama.dev.git
cd apps.therama.dev
npm install
npm run dev
```

The Vite dev server starts on port `8080`.

### Scripts

- `npm run dev` — Start the Vite development server
- `npm run build` — Run TypeScript typechecking and build production bundle to `dist/`
- `npm run typecheck` — Typecheck with `tsc -p tsconfig.app.json --noEmit`
- `npm run lint` — Run ESLint
- `npm run preview` — Preview the production build locally

## Environment Variables

Both variables are optional and default to the public production endpoints:

```env
VITE_APPS_API_URL=https://apps-api.therama.dev
VITE_CDN_BASE_URL=https://cdn.therama.dev/apps
```

## Deployment

Pushes to `main` automatically build and deploy to Vercel via `.github/workflows/deploy.yml` using `VERCEL_TOKEN`, `VERCEL_ORG_ID`, and `VERCEL_PROJECT_ID` repository secrets. `vercel.json` configures SPA rewrites and immutable asset caching headers.

## Links

- **Live Site**: [https://apps.therama.dev](https://apps.therama.dev)
- **Author**: Rama Subba Reddy ([therama.dev](https://therama.dev))
- **License**: MIT (see `package.json`)
