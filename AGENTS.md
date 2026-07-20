# dental-api (TaskFlow API)

Express 5 + TypeScript + PostgreSQL API.

## Commands

| Command | Action |
|---------|--------|
| `npm run dev` | Start dev server with `ts-node-dev` (hot reload) |
| `npm run build` | Compile `src/` → `dist/` via `tsc` |
| `npm start` | Run compiled `dist/index.js` |

No test, lint, or typecheck scripts exist.

## Structure

- `src/index.ts` — app entrypoint (Express app setup, middleware, 404 handler)
- `src/config/database.ts` — pg `Pool` from `DATABASE_URL` env var; connects on import
- `src/routes/health.ts` — `GET /health` (checks DB connectivity, returns status)

## Setup

1. Copy `.env.example` → `.env` and populate:
   - `PORT` (default `3000`)
   - `DATABASE_URL` — PostgreSQL connection string
   - `NODE_ENV` — `development` / `production`
2. `npm install`
3. `npm run dev`

## Notes

- `.env` is gitignored; keep secrets out of the repo.
- The project is internally named "TaskFlow API" (seen in `/` response, not `package.json` `name`).
- No test framework, linter, or CI is configured.
- The DB connection is established eagerly (on module import), so the app may fail at startup if DB is unreachable.
