# 🎨 Design System: Calm Academic Workspace

We build a **Native-like Productivity Tool**. Our UI feels like a professional instrument (Notion/Linear), not a generic SaaS landing page.

## 💎 Design Tokens (CSS Variables)
- **Primary**: `--accent: #5715db` (Deep Indigo).
- **Surfaces**: `--bg` (#ffffff / #0f0f0f) and `--surface` (#ffffff / #1a1a1a).
- **Separators**: `--line: rgba(0, 0, 0, 0.08)` (Key for our flat structure).

## 📏 Geometry & Typography
- **Radii**: 10px for UI elements, 18px for major containers (modals/cards).
- **Typography**: "Noto Sans" and "Outfit" for a modern, legible feel.
- **Elevation**: Zero `box-shadow` on cards; we use borders to define space.

## 🌓 Dark Mode
Full support via `data-theme="dark"`. All components must be tested for contrast and readability in both themes.
