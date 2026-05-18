This page is for contributors and AI coding agents working on UniSearch.

## Tech stack

- Backend: FastAPI, Python 3.12+
- Frontend: Vanilla JavaScript, HTML, CSS
- Data: JSON files under `backend/data/`
- E2E tests: Playwright
- Frontend icons: Heroicons through `frontend/javascript/icons.js`
- Localization: English and Russian files under `frontend/Localization/`

## Local setup

Install Node dependencies:

```bash
npm install
```

Create backend environment config:

```bash
cp backend/.env.example backend/.env
```

PowerShell alternative:

```powershell
Copy-Item backend/.env.example backend/.env
```

Create and activate Python virtual environment:

```bash
cd backend
python -m venv .venv
```

PowerShell activation:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install backend dependencies:

```bash
pip install -r requirements.txt
cd ..
```

Start backend:

```bash
npm run dev:backend
```

Start frontend in another terminal:

```bash
npm run dev:frontend
```

Open local frontend:

```text
http://127.0.0.1:5501/index.html
```

## Useful commands

```bash
npm run dev:backend
npm run dev:frontend
npm run check:i18n
npm run check:encoding
npm run fix:encoding
npm run check:version
npm run audit:data
npm run audit:performance
npm run test:backend
npm run test:unit
npm run test:e2e:pr
npm run test:e2e:nightly
npm run test:all
npm run build:frontend-env
```

## Development rules

### Use existing patterns

Before adding new structure, search for the closest existing implementation and follow it.

### Keep changes focused

Do not mix unrelated work in one commit or PR:

- feature work
- refactor
- formatting cleanup
- data update
- dependency update

These should usually be separate.

### Localization first

Do not hardcode user-facing text in JavaScript or HTML when the project already has localization patterns.

For UI text, update both:

- `frontend/Localization/eng`
- `frontend/Localization/ru`

### No framework rewrite

Do not introduce React, Vue, Svelte, or another frontend framework unless the project direction changes deliberately.

### Icons

Use existing Heroicons integration through:

```text
frontend/javascript/icons.js
```

Do not paste random inline SVGs everywhere.

### Runtime config

Do not hardcode backend URLs. Use the existing runtime config flow through:

```text
frontend/env.js
frontend/config.js
```

### Backend and API changes

When changing an API contract:

- update backend schemas
- update frontend callers
- add or update tests
- update docs when needed
- avoid exposing raw technical errors to users

## AI agent protocol

AI agents should follow the same rules as human contributors.

Before editing:

- inspect nearby files
- identify existing patterns
- avoid broad rewrites unless requested
- keep changes small and testable

After editing:

- list changed files
- explain what changed and why
- list checks run
- mention checks not run
- mention risk areas

## Before push checklist

- [ ] `npm run check:i18n`
- [ ] `npm run check:encoding`
- [ ] `npm run test:backend`
- [ ] `npm run test:e2e:pr` for visible UI flow changes
- [ ] `npm run test:all` for broad behavior changes
- [ ] Screenshots or notes for UI changes
- [ ] Light and dark themes checked
- [ ] No secrets, `.env`, local paths, cookies, personal IPs, logs, or dumps
