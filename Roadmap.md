# Roadmap 2026

This roadmap is a planning document, not a promise. Items should move between sections as the product changes.

## Current focus

### Search and discovery

- Improve university search quality.
- Make filters easier to understand.
- Improve ranking explanations so users can see why a university was recommended.
- Make detail pages more useful for real admission planning.

### Data quality

- Keep verified facts separated from unknown or missing data.
- Add sources only from official or trusted institutional pages.
- Audit changed data before committing.
- Keep media assets consistent and optimized.

### Security and reliability

- Test rate limits for normal and expensive endpoints.
- Verify oversized request bodies return `413 Request body too large`.
- Verify spam requests return `429 Too Many Requests`.
- Keep operational endpoints private.
- Confirm deployment proxy and backend body limits match.

## Next realistic features

### University comparison

Allow users to compare several universities side by side.

Possible fields:

- tuition and total yearly cost
- country and city
- admission requirements
- UniFit score
- UniChance estimate
- scholarship or grant signals
- language requirements

### Favorites

Allow users to save universities they want to revisit.

Start simple:

- local browser storage first
- account-based sync later if authentication is added

### Better explanations

Improve explanations for:

- why UniFit recommends a university
- what hurts the match score
- which admission requirements are missing
- whether cost or language is the main blocker

### Verified reviews

A future review system should avoid fake reviews and low-quality spam.

Possible requirements:

- moderation
- source or student verification
- abuse reports
- no anonymous review spam

## Later

### Google Auth

Useful only when the product needs saved profiles, favorites, or cross-device sync.

### Currency converter

Useful for comparing tuition and living costs across countries.

Needs:

- clear exchange-rate source
- cached rates
- fallback if the rate API fails
- visible update timestamp

### Android app

A native Android app should come after the web product is stable. Building mobile too early can split focus.

### Master's and PhD expansion

This should wait until bachelor-level discovery is reliable. Graduate admissions data is often more program-specific and harder to standardize.

### New markets

Add countries only when reliable sources and admissions data can be maintained.

## Not now

These are risky distractions unless there is a clear reason:

- large social network features
- unsupported AI chat over admissions data
- unverified rankings scraped from random sites
- too many visual redesigns before core search quality is stable
