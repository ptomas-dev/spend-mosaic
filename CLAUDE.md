# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository

Spend Mosaic is a personal finance app (expenses and income, a dashboard and reports). It is an **npm workspaces monorepo**: `backend/` (Express 5 + Sequelize + PostgreSQL, strict TypeScript) and `frontend/` (React 18 + Vite + Redux Toolkit/RTK Query + React Router + Tailwind). Install and change dependencies only from the root. Keep only the root `package-lock.json` and never add lockfiles inside a workspace.

Further docs: [README.md](README.md), [frontend/README.md](frontend/README.md) (detailed frontend behaviour contracts and test helpers), [docs/GIT_WORKFLOW.md](docs/GIT_WORKFLOW.md), [.github/instructions.md](.github/instructions.md).

## Commands (run from the repository root)

```bash
npm install                          # installs both workspaces
npm run dev:backend                  # nodemon + ts-node, port 5000 (needs PostgreSQL + backend/.env)
npm run dev:frontend                 # Vite on :5173, proxies API calls to localhost:5000

# Required validations before merge
npm run build:frontend               # tsc -b && vite build
npm run lint -w frontend
npm run typecheck -w backend         # backend changes
npm run test -w backend              # builds to dist/, then node --test test/backend.test.cjs
npm run test -w frontend             # Vitest, non-watch; for frontend behaviour changes

# Single frontend test file / test name
npm run test -w frontend -- src/test/transaction-pages.test.tsx
npm run test -w frontend -- -t "retains the draft"

# Production backend: build first; start runs compiled dist/ only
npm run build:backend && npm run start:backend
```

Neither test suite needs a running backend or database. Backend tests use the **compiled** `dist/` output, real Express routers and stubbed Sequelize methods. Frontend tests use MSW against `http://localhost/expenses` and `/income`.

## Architecture

### Backend (`backend/src/`)
- Keep the `config/` → `models/` → `controllers/` → `routes/` separation. `server.ts` mounts `/expenses` and `/income` and listens on port 5000 only after `sequelize.sync()` succeeds.
- `config/database.ts` reads `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST` and `DB_DIALECT=postgres` from the environment or `backend/.env`. Missing values or an unsupported dialect throw an explicit configuration error.
- `Expense` and `Income` have the same schema (`id`, `date`, `amount` FLOAT, `category`, `memo`). Shared types are in `models/transaction.ts` and `controllers/transactionRequest.ts`. These are compile-time types only; the controllers do runtime validation. Endpoint paths, response formats, validation behaviour and table definitions are treated as a stable contract.
- Compiles to CommonJS in `backend/dist`, which is gitignored.

### Frontend (`frontend/src/`)
- `application/`: the Redux store, typed hooks, routes and navigation, and the single RTK Query `api` (`api.ts`). The base URL comes from `VITE_API_BASE_URL` (public, build-time) and otherwise defaults to the current origin. Errors are normalised to `{ status, message }`. Cache policy: `keepUnusedDataFor: 60` and no refetch on mount, focus or reconnect.
- `features/expenses|income/api.ts`: inject the endpoints into `api`. Each resource has its own `LIST` tag, which a mutation invalidates only on success. There are no optimistic updates.
- `domain/transactions/`: API, domain, draft and payload types; conversions in both directions (`normalizeTransaction`, `draftToPayload`); EUR and date formatting; reporting aggregations; and `page/useTransactionPage.ts`. This hook holds the logic for the shared Expenses/Income page: local form state, editing selection, errors, and a synchronous ref guard against duplicate mutations.
- `components/` are presentational and make no HTTP calls. `pages/` are thin entry points that connect the generated RTK Query hooks to `useTransactionPage`. The Dashboard and Reports pages reuse the expense and income queries and add no backend endpoints or chart libraries.
- State rule: RTK Query owns remote data. Don't add Redux slices or copies of remote lists. Derive totals from the records instead of storing them.
- Dates are shown and entered as `dd/mm/yyyy` through the shared `DateInput`, and become `yyyy-mm-dd` in state and payloads. Filtering and display use the stored calendar-date prefix with no timezone conversion.
- Follow the existing folder-per-component/page layout with a colocated `index.ts` barrel.

## Conventions

- All project content (docs, UI text, errors, code comments, commits, PR descriptions) is written in **English**, even when the conversation is in Portuguese.
- Git Flow: branch from `develop` as `feature/`, `fix/`, `docs/` or `chore/<desc>` and open a PR back to `develop`. `release/<version>` and `hotfix/<desc>` merge into both `main` and `develop`. Never commit directly to `main` or `develop`.
- Conventional Commits: `<type>(<scope>): <description>`, where type is `feat`, `fix`, `docs`, `chore`, `refactor` or `test`.
- Update `README.md` or `changelog.md` when a user-facing workflow or release behaviour changes. On a release, the manifest versions (root, backend, frontend), the root lockfile, the changelog and the `v<version>` tag must all match.
