UniSearch should feel like a calm academic workspace: focused, readable, and useful for serious planning.

The interface should not look like a noisy SaaS landing page. It should feel closer to a productivity tool: clear hierarchy, clean spacing, useful cards, and low visual noise.

## Design principles

### Calm over loud

Use visual style to reduce stress. University search is already complicated, so the UI should not add chaos.

### Information first

Cards, tables, and detail pages should make important facts easy to scan:

- university name
- country and city
- cost
- admission chance
- match score
- key requirements
- language requirements

### Consistency over decoration

Do not create one-off UI patterns for every page. Reuse existing components and spacing patterns.

### Accessibility matters

Interactive elements should be usable with keyboard and readable in both light and dark themes.

## Visual direction

- Professional academic feel.
- Clean card layout.
- Borders instead of heavy shadows.
- Subtle color usage.
- Strong text readability.
- Light and dark theme support.

## Layout rules

- Keep pages scannable.
- Use clear section headings.
- Avoid long blocks of dense text in UI.
- Keep mobile width usable, not just desktop.
- Do not hide important filters or actions behind unclear icons.

## Cards

University cards should show enough information to compare options without opening every detail page.

Good card content:

- name
- location
- short academic focus or type
- cost signal
- fit or chance signal when available
- main call to action

Avoid:

- too many badges
- repeated text
- giant images that push useful data down
- decorative shadows that reduce clarity

## Colors and themes

The project supports light and dark themes. Any UI change should be checked in both modes.

When editing CSS:

- use existing variables and patterns first
- do not hardcode random colors inside components
- keep contrast readable
- do not assume only light theme exists

## Typography

Typography should be readable before it is stylish.

Rules:

- use short labels where possible
- avoid vague marketing phrases in core UI
- keep error messages direct and useful
- keep Russian and English versions aligned

## Components to keep consistent

- buttons
- inputs
- filters
- cards
- modals
- badges
- navigation
- empty states
- error states

## UI change checklist

- [ ] Checked desktop width
- [ ] Checked mobile width
- [ ] Checked light theme
- [ ] Checked dark theme
- [ ] Checked Russian text length
- [ ] Checked English text length
- [ ] No hardcoded backend URL
- [ ] No hardcoded user-facing text outside localization files
