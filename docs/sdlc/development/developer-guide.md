# Developer Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start status -->
_Up to date._
<!-- sdlc:auto:end status -->

<!-- sdlc:auto:start source -->
Generated from commit `cf48860` · model `auto`
<!-- sdlc:auto:end source -->

<!-- sdlc:auto:start overview -->
Media-app is a two-application repository for a photo-sharing product (sign up, profiles, photo upload, follow, feed, likes and comments). The frontend/ folder is a Vite + React 19 + TypeScript single-page app styled with Tailwind, built from reusable page blocks (src/blocks), with an openapi-fetch client generated from the backend's OpenAPI document. Per its README, its screens still run on seeded sample data. The backend/ folder is a FastAPI service using SQLAlchemy 2, Alembic migrations and Pydantic. It defaults to SQLite, and the tests and the approved stack target PostgreSQL 16. Today the backend exposes only POST /auth/login, GET /auth/me and GET /health, and its only model is User. The other features are not implemented yet.
<!-- sdlc:auto:end overview -->

<!-- sdlc:auto:start prerequisites -->
- Node.js and npm (a version supported by Vite 6 and React 19)
- Python 3.12 (the version used in backend/Dockerfile)
- Docker with Docker Compose (optional; for the PostgreSQL 16 database in docker-compose.yml, which the backend tests need)
- Playwright's Chromium browser (only for end-to-end tests; installed with npm run test:e2e:install)
<!-- sdlc:auto:end prerequisites -->

<!-- sdlc:auto:start setup -->
1. cd frontend && npm install
2. cd backend && python -m venv .venv && .venv/bin/pip install -r requirements.txt
3. (Optional, for PostgreSQL) docker compose up -d db
4. (Optional) To use PostgreSQL instead of the default SQLite file ./app.db, set DATABASE_URL to a PostgreSQL URL of the form postgresql+psycopg://<db-user>:<database-password>@localhost:5432/<db-name>; the values for the compose database are in docker-compose.yml
5. Start the backend (see the 'backend' run command), then the frontend (see the 'frontend' run command). The backend applies Alembic migrations and seeds users on startup.
<!-- sdlc:auto:end setup -->

<!-- sdlc:auto:start run -->
| Name | Command | Description |
|---|---|---|
| backend | `cd backend && .venv/bin/python -m uvicorn app.main:app --reload` | Runs the FastAPI service on port 8000 with auto-reload. It runs `alembic upgrade head` and seeds users on startup. The health check is at /health. |
| frontend dev | `cd frontend && npm run dev` | Starts the Vite dev server (port 5173 is the origin the backend allows by default for CORS). |
| frontend build | `cd frontend && npm run build` | Bundles the app with Vite. It does not typecheck. |
| frontend preview | `cd frontend && npm run preview` | Serves the production build locally. |
| typecheck | `cd frontend && npm run typecheck` | Runs tsc --noEmit on the frontend. |
| gen:api | `cd frontend && npm run gen:api` | Exports the backend OpenAPI document (scripts/export_openapi.py) and regenerates src/api/schema.ts with openapi-typescript. It uses backend/.venv/bin/python unless PYTHON is set. |
| database | `docker compose up -d db` | Starts a PostgreSQL 16 container on port 5432 with a persistent volume. |
| backend image | `cd backend && docker build -t media-app-backend .` | Builds the backend container image. It runs as an unprivileged user and has a /health HEALTHCHECK. |
<!-- sdlc:auto:end run -->

<!-- sdlc:auto:start structure -->
| Path | Purpose |
|---|---|
| `.devcontainer/` | Dev container configuration. |
| `.quorq/` | Platform handoff metadata (handoff.json). |
| `backend/` | FastAPI service: Dockerfile, requirements.txt, alembic.ini, pytest.ini, ruff.toml. |
| `backend/app/` | Application code: main.py (app, CORS, lifespan migrations and seeding), auth.py (login and /auth/me), database.py, models.py, schemas.py, api_model.py (camelCase base model), seed.py. |
| `backend/app/routers/` | Placeholder package for generated per-component routers (currently empty). |
| `backend/alembic/` | Alembic environment; the schema is defined by the migrations in alembic/versions/ (0001_initial.py). |
| `backend/scripts/` | export_openapi.py (feeds gen:api) and smoke.py. |
| `backend/tests/` | pytest suite, with integration/ (test_auth.py, test_health.py) and unit/ subfolders and a shared conftest.py. |
| `frontend/` | Vite + React SPA: package.json, vite.config.ts, tsconfig.json, ESLint, Prettier and Playwright configs. |
| `frontend/src/` | Application source: main.tsx entry point and index.css. |
| `frontend/src/api/` | client.ts (openapi-fetch client) and schema.ts (generated types from the backend OpenAPI). |
| `frontend/src/blocks/` | Reusable page and UI blocks: auth form/page, dashboard, data table/list/form, list page, composed page, plus theme and skin files. |
| `frontend/src/lib/` | api.ts (API base URL and session-token helpers), ui.tsx, icons.tsx, navigate.ts. |
| `frontend/e2e/` | Playwright end-to-end specs; e2e/support/admin.ts holds helpers. |
<!-- sdlc:auto:end structure -->

<!-- sdlc:auto:start conventions -->
- Backend JSON uses camelCase: every Pydantic model extends ApiModel (app/api_model.py).
- The database schema comes only from Alembic migrations, never create_all. Migrations run at app startup, not at import, so importing the app opens no connection.
- DATABASE_URL selects the database and defaults to sqlite:///./app.db. ALLOWED_ORIGINS (comma separated) sets CORS origins and defaults to the local Vite dev origins on port 5173.
- Backend code is checked and formatted with ruff. Frontend code uses ESLint and Prettier.
- The frontend calls the API through the generated client in src/api/client.ts, not through raw fetch. Regenerate types with npm run gen:api after backend changes.
- The frontend API base URL comes from VITE_API_BASE_URL (default http://localhost:8000). The login token is kept in localStorage via setSessionToken in src/lib/api.ts.
- The frontend uses the `@` import alias for src/ (vite.config.ts and tsconfig.json).
- Frontend unit tests (Vitest) live in src/ beside the components they cover. Playwright specs live in e2e/.
- A test for test case TC-102 includes `tc102` in its name. JUnit XML reports are written to reports/junit/ (see TESTING.md).
<!-- sdlc:auto:end conventions -->

<!-- sdlc:auto:start testing -->
| Name | Command | Description |
|---|---|---|
| frontend unit tests | `cd frontend && npm run test` | Runs Vitest component tests (jsdom) over src/**/*.{test,spec}.{ts,tsx} and writes a JUnit report to reports/junit/vitest.xml. |
| frontend lint | `cd frontend && npm run lint` | Runs ESLint over the frontend (npm run lint:fix applies automatic fixes). |
| frontend format check | `cd frontend && npm run format:check` | Checks Prettier formatting. |
| e2e install | `cd frontend && npm run test:e2e:install` | Installs the Chromium browser Playwright needs. |
| e2e | `cd frontend && npm run test:e2e` | Runs Playwright tests. Without E2E_BASE_URL it starts the backend from backend/.venv and builds and previews the frontend on port 4173. With E2E_BASE_URL set it tests that deployed URL. |
| backend tests | `cd backend && .venv/bin/python -m pytest` | Runs the pytest suite in backend/tests and writes a JUnit report to reports/junit/pytest.xml. The tests need PostgreSQL (see TESTING.md). |
| backend lint | `cd backend && .venv/bin/ruff check .` | Lints the backend with ruff (use `ruff format .` to format). |
<!-- sdlc:auto:end testing -->

<!-- sdlc:auto:start troubleshooting -->
| Problem | Solution |
|---|---|
| Backend tests fail to connect or skip because no PostgreSQL is available. | The app defaults to SQLite, but the tests need PostgreSQL (see backend/tests/conftest.py and TESTING.md). Start the database with `docker compose up -d db`, then point the tests at it as described in TESTING.md. |
| The browser blocks API calls with a CORS error. | The backend only allows http://localhost:5173 and http://127.0.0.1:5173 by default. Run the frontend on port 5173, or set ALLOWED_ORIGINS to the frontend's origin before starting the backend. |
| The frontend calls the wrong API host. | Set VITE_API_BASE_URL when running or building the frontend. The default is http://localhost:8000. |
| `npm run gen:api` or `npm run test:e2e` cannot find Python or uvicorn. | Both expect backend/.venv. Create it and install requirements (see setup steps), or set PYTHON to another interpreter for gen:api. |
| `npm run build` succeeds but `npm run typecheck` reports errors. | This is expected: the build does not typecheck, and the generated screens may have untyped state. Fix the errors reported by tsc --noEmit. |
| The frontend fails to resolve `@/App`, or the README's src/screens/ and src/lib/brand.ts are missing. | main.tsx imports `@/App`, but App.tsx, src/screens/ and src/lib/brand.ts are not in the provided file tree and the README may be out of date. Check that these files exist in your checkout and restore them if not. |
| Backend startup fails with 'alembic.ini is missing beside app/'. | Restore backend/alembic.ini and backend/alembic/. The Dockerfile copies both into the image, and startup needs them to run migrations. |
<!-- sdlc:auto:end troubleshooting -->
