# 🚀 Engineering & AI Protocol

## 🛠️ Current Tech Stack
- **Backend**: FastAPI (Python 3.12), Pydantic v2, Redis.
- **Frontend**: Vanilla JS (ES Modules), Modern CSS.
- **Mobile (Roadmap)**: Kotlin / Android SDK.
- **QA**: Playwright (E2E), Pytest (Backend).

## 🤖 AI-Agent Protocol (For Antigravity/Claude)
To maintain code quality, all AI agents must follow these rules:
1. **Localization First**: No hardcoded text. Use `frontend/Localization/`.
2. **Iconography**: Use only `icons.js` (Heroicons).
3. **No Frameworks**: Stick to Vanilla JS/CSS as defined in `docs/design-system.md`.

## 💻 Setup
1. `npm install`
2. `npm run dev` (Starts everything)
3. `npm run test:e2e` (Verify before push)
