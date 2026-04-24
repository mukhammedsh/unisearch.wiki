# 🚀 Developer Guide

## 🛠️ Current Technology Stack
- **Backend**: FastAPI (Python 3.12+), Pydantic v2.
- **Frontend**: Vanilla JS (ES6+ Modules), CSS Variables.
- **Cache & AI**: Redis for ranking acceleration and session state.
- **Testing**: Playwright (E2E), Pytest (Unit/Integration).

## 💻 Essential Commands
- `npm run dev`: Launch the full stack (Backend + Frontend).
- `npm run sync:heroicons`: Update Heroicons across the project.
- `npm run test:e2e`: Run all Playwright browser tests.
- `npm run bump:version`: Increment project version according to SemVer.

## 🔐 Authentication & State
- **Current**: Local profile state management in the browser.
- **Planned**: Transition to Google OAuth 2.0 (see `docs/google_auth_user_state_migration.md`).
