# UniSearch

UniSearch is a full-stack web app for university discovery and decision support.
It helps students explore universities, compare options, estimate fit, and make a more informed admission plan.

## What UniSearch does

- Shows a structured university catalog with search and filters.
- Ranks universities through UniFit, using student preferences and profile data.
- Estimates admission probability through UniChance.
- Estimates ROI and yearly cost context for universities.
- Supports English and Russian UI through backend-driven localization.

## Project principles

### Official data first

University facts should come from official university pages, official admissions pages, official university-hosted reports, or trusted government education sources. If a fact cannot be verified, it is better to leave it empty than to guess.

### Explainable recommendations

UniFit should not feel like a black box. When possible, users should understand why a university is a good match, weak match, expensive option, or risky admission choice.

### Calm academic workspace

The product should feel like a focused planning tool, not a noisy landing page. The interface should stay readable, calm, and useful on both desktop and mobile.

### Practical over flashy

A feature is only worth adding if it helps students make a better decision, trust the data more, or use the product faster.

## Main pages

- [Roadmap 2026](Roadmap)
- [UniFit Logic](UniFit-Logic)
- [Design System](Design-System)
- [Development Guide](Development-Guide)
- [Data Policy](Data-Policy)
- [Security](Security)

## Current focus

- Keep data accurate and sourced.
- Improve search, ranking, and explanations.
- Keep Russian and English localization in sync.
- Harden the backend against spam, large requests, and exposed admin endpoints.
- Keep the frontend lightweight and framework-free.
