# AGENTS.md

## Architecture

pnpm monorepo originally created on Replit. Only the static frontend `artifacts/achieva-student` is deployed to Netlify.

- `artifacts/achieva-student/` — React + Vite single-page app (wouter routes, demo data in `src/App.tsx` and `src/advisor-data.ts`, demo login in `src/pages/login.tsx`). Builds to `dist/public`.
- `artifacts/mockup-sandbox/` — component preview sandbox; not deployed.
- `artifacts/api-server/` — Express API scaffold; not deployed and not called by the frontend.
- `lib/` — OpenAPI spec, generated React Query client and Zod schemas, Drizzle DB package.

## Netlify configuration

- `netlify.toml` sets the build command (`pnpm --filter @workspace/achieva-student... run build`), the publish directory, Node 24, and the SPA fallback redirect.
- `redwood.toml` is only a marker so the Netlify CLI skips its monorepo project-selection prompt. This is not a RedwoodJS project; don't delete it without checking CLI deploys.
- `package.json` pins `packageManager` to pnpm 10, which is needed for `catalog:` versions and the `minimumReleaseAge` setting in `pnpm-workspace.yaml`.

## Conventions and gotchas

- Use pnpm only; a `preinstall` script rejects npm and yarn.
- Both `vite.config.ts` files fall back to `PORT=5173` and `BASE_PATH=/` when those env vars are missing, so production builds don't need them. Replit still sets them for its dev servers.
- If the API server or database is ever brought to Netlify, use Netlify Functions and Netlify Database rather than the Replit autoscale setup in `.replit`.
