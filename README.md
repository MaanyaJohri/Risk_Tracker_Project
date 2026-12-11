# Achieva Student Dashboard

A student workspace for tracking coursework, weekly schedules, study habits, classmates, alerts and academic progress, with a separate advisor view. The app currently runs on demo data stored in the frontend.

## Tech stack

- pnpm workspace (Node.js 24, TypeScript 5.9)
- `artifacts/achieva-student`: React 19 + Vite 7, Tailwind CSS 4, Radix UI, wouter for routing
- `artifacts/mockup-sandbox`: a component preview sandbox (not deployed)
- `artifacts/api-server` and `lib/*`: an Express API scaffold, OpenAPI spec, generated clients and a Drizzle schema (not used by the deployed frontend yet)

## Running locally

```bash
pnpm install
pnpm --filter @workspace/achieva-student run dev
```

`PORT` (default `5173`) and `BASE_PATH` (default `/`) can be set to override the dev server port and the base URL.

## Deployment

Netlify builds the dashboard with the command in `netlify.toml` and publishes `artifacts/achieva-student/dist/public`. All routes fall back to `index.html` so client-side routes such as `/login` and `/advisor` work on reload.
