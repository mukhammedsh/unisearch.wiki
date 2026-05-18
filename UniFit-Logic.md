# UniFit Logic

UniFit is the recommendation layer of UniSearch. Its job is to rank universities by how well they match a student's profile, preferences, academic background, interests, and financial context.

UniChance is the admission estimate layer. Its job is to estimate how realistic admission is for a selected university or track.

## Main idea

A good recommendation should balance three things:

1. Academic match
2. Personal and interest match
3. Financial fit

A university can be strong overall but still be a bad recommendation if the student is missing required exams, cannot afford the total cost, or has a low admission chance.

## Academic match

Academic match should consider:

- GPA
- standardized exams such as SAT or ACT where relevant
- language exams such as IELTS, TOEFL, TestDaF, JLPT, TOPIK, and similar exams
- required minimum scores
- program or track requirements
- missing requirements

The output should make blockers clear. For example, "missing IELTS" is more useful than only showing a lower score.

## Interest and semantic match

UniFit can use semantic matching to connect a student's interests with university metadata, program descriptions, and academic focus areas.

This is useful because students do not always know the exact program name. A student may write about interests like robotics, medicine, business, AI, design, or international relations, while the actual university data may use different wording.

## Financial fit

Financial fit should consider:

- tuition
- living costs
- total yearly cost
- grants or scholarships when verified
- study mode, such as online or on-campus
- user's budget or funding preference

Financial fit should not hide expensive options, but it should make cost risk obvious.

## UniChance

UniChance estimates admission probability. It should be treated as decision support, not a guarantee.

Good UniChance output should explain:

- what improves the chance
- what lowers the chance
- which requirements are missing
- whether paid admission and grant admission differ

## UI badges

The backend contains UI badge thresholds for:

- `your_vibe_max_mismatch`
- `top_match_max_mismatch`
- `likely_grant_min_chance_pct`
- `paid_admission_min_chance_pct`

Before changing badge text or thresholds, check the current backend implementation in `backend/app/services/ai_scoring.py`.

## Rules for changing scoring

- Do not change scoring and UI labels separately.
- Update tests when scoring behavior changes.
- Keep explanations aligned with the score.
- Avoid magic numbers without comments.
- Prefer clear fallback behavior when data is missing.
- Never invent missing university facts to make a score look better.

## Things to improve later

- Better explanation of the final UniFit score.
- Clearer separation between academic mismatch, vibe mismatch, and financial mismatch.
- More visible warnings for missing exams or missing verified data.
- Better confidence indicators when data is incomplete.
