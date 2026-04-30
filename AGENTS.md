# AGENTS.md

## Cursor Cloud specific instructions

This is a client-side React + TypeScript calculator app built with Vite. No backend, database, or Docker services are required.

### Services

| Service | Command | Notes |
|---------|---------|-------|
| Dev server | `npm run dev` | Vite dev server on port 5173 with HMR |

### Commands

- **Lint:** `npm run lint` (ESLint 9 with TypeScript and React plugins)
- **Build:** `npm run build` (runs `tsc -b && vite build`)
- **Dev server:** `npm run dev` (or `npm run dev -- --host 0.0.0.0` for network access)
- **Preview prod build:** `npm run preview`

### Notes

- The freeCodeCamp test suite is loaded from an external CDN (`cdn.freecodecamp.org`) in `index.html`. Internet access is needed for those acceptance tests to run in the browser.
- Vite warnings about `eval` usage in `App.tsx` are expected (the calculator uses `eval` for expression evaluation) and do not block the build.
- No environment variables or `.env` files are needed.
