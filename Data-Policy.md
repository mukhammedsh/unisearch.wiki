UniSearch should be conservative with university data. Trust is more important than filling every field.

## Source priority

Use sources in this order:

1. Official university pages.
2. Official admission pages.
3. Official university-hosted PDFs or reports.
4. Government education databases when they are reliable and relevant.

Avoid using:

- random aggregators
- marketing summaries
- outdated blog posts
- unsourced rankings
- guessed values
- copied text without verification

If a value cannot be verified, leave it empty or mark it as unknown instead of inventing it.

## Verified facts

Verified optional facts should be maintained in the curated data catalogs, not randomly hand-edited in final output files.

Important files:

```text
backend/data/official_facts.json
backend/data/official_admissions.json
backend/data/universities.json
```

Curated data should be synced into `universities.json` through scripts.

## Data update workflow

After changing official facts or admissions data, run:

```bash
python backend/scripts/apply_official_facts.py --verified-at YYYY-MM-DD
python backend/scripts/apply_official_admissions.py
npm run audit:data
python backend/scripts/audit_universities_data.py --check-http --http-timeout 10
```

Use the real verification date for `--verified-at`.

## Media assets

University media should be consistent and optimized.

Recommended standards:

- Covers or thumbnails: 16:9 JPG.
- Logos: 1:1 PNG with transparent background when possible.
- Store assets under `backend/data/university_assets/`.
- Use small variants for lists and ranking pages.
- Use full-size variants on detail pages.

Expected folders:

```text
backend/data/university_assets/logos/
backend/data/university_assets/logos-small/
backend/data/university_assets/thumbnails/
backend/data/university_assets/thumbnails-small/
```

## JSON storage

The project uses JSON data under:

```text
backend/data/
```

This keeps updates simple, but it also means data quality rules matter more. Bad data can quickly affect search, ranking, UniFit, UniChance, and ROI.

## Data quality checklist

- [ ] Source is official or trusted.
- [ ] Source URL works.
- [ ] Fact is not guessed.
- [ ] Missing data is not replaced with fake data.
- [ ] English and Russian display fields are consistent where needed.
- [ ] Media path exists.
- [ ] Data audit passes.
- [ ] HTTP source audit passes for touched URLs.

## Writing style for data

- Use full university names as display names.
- Put abbreviations in search aliases, not as primary names.
- Keep descriptions factual.
- Avoid marketing words unless they are part of an official name or quote.
- Do not overstate admission chances.
