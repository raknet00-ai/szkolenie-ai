# AGENTS.md

Guidance for AI agents working in this repository.

## Cursor Cloud specific instructions

### Product overview

Single **10x Astro Starter** app (Astro 5 SSR + React 19 + Tailwind 4). No monorepo, no Docker, no Supabase/OpenRouter wired in code yet (only `.env.example` and Cursor rules for future use).

### Services

| Service | Required for dev | Port | Start |
|---------|------------------|------|-------|
| Astro dev server | Yes | **3000** | `npm run dev` |
| Astro preview | Optional (after build) | **4321** (default) | `npm run build` then `npm run preview` |

### Node version

Use **Node.js 22.x** (`.nvmrc` specifies `22.14.0`). The cloud VM may ship a newer 22.x patch; that is fine.

### Common commands

See `README.md` for the canonical list:

- `npm install` — install dependencies
- `npm run dev` — development server (port 3000)
- `npm run build` — production SSR build to `dist/`
- `npm run preview` — preview production build
- `npm run lint` / `npm run lint:fix` — ESLint (includes Prettier via `eslint-plugin-prettier`)

### Lint caveat

`npm run lint` may fail on **pre-existing** Prettier formatting in `src/components/ui/button.tsx` and `src/lib/utils.ts` until those files are formatted (`npm run lint:fix` or `npm run format`). This does not block `npm run build` or `npm run dev`.

### Tests

No automated test runner or `test` script is configured. Validate changes with lint, build, and manual browser checks against `http://localhost:3000/`.

### Long-running dev server

Use **tmux** for `npm run dev` so the process survives backgrounding, e.g. session name `astro-dev-server` from `/workspace`.

### Git hooks

Husky pre-commit runs `lint-staged` (ESLint on `*.{ts,tsx,astro}`, Prettier on `*.{json,css,md}`). Ensure `npm install` has run so Husky is available.

### Environment variables

Copy `.env.example` to `.env` when adding Supabase/OpenRouter. Not required for the current welcome landing page.
