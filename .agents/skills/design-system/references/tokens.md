# Outpost design tokens (snapshot)

Source of truth is the live `Outpost.figcraft` file (`variable.list`, `style.list`). Update this reference when the user changes tokens.

Units: `px` = `dp` in this project. Typography sizes, line heights, and tracking use `px` 1:1 with the code's `sp` values.

## Color — collection `Color` (modes: `Light`, `Dark`)

Reference these role variables only. Exact values come from the imported NavNorte Material theme, with the approved Outpost purple palette override applied to primary-related roles.

- **Primary:** `primary`, `on-primary`, `primary-container`, `on-primary-container`, `surface-tint`
- **Secondary:** `secondary`, `on-secondary`, `secondary-container`, `on-secondary-container`
- **Tertiary:** `tertiary`, `on-tertiary`, `tertiary-container`, `on-tertiary-container`
- **Error:** `error`, `on-error`, `error-container`, `on-error-container`
- **Neutral/surfaces:** `background`, `on-background`, `surface`, `on-surface`, `surface-variant`, `on-surface-variant`, `surface-dim`, `surface-bright`, `surface-container-lowest`, `surface-container-low`, `surface-container`, `surface-container-high`, `surface-container-highest`
- **Outline and effects:** `outline`, `outline-variant`, `shadow`, `shadow-card` (16% alpha derived from `shadow`), `scrim`
- **Inverse:** `inverse-surface`, `inverse-on-surface`, `inverse-primary`
- **Fixed tones:** `primary-fixed`, `on-primary-fixed`, `primary-fixed-dim`, `on-primary-fixed-variant`, `secondary-fixed`, `on-secondary-fixed`, `secondary-fixed-dim`, `on-secondary-fixed-variant`, `tertiary-fixed`, `on-tertiary-fixed`, `tertiary-fixed-dim`, `on-tertiary-fixed-variant`

50 variables total.

### Approved Outpost purple override

| Variable | Light | Dark |
| --- | --- | --- |
| `primary` | `#B224EA` | `#D98BFF` |
| `surface-tint` | `#B224EA` | `#D98BFF` |
| `on-primary` | `#FFFFFF` | `#2A0A3A` |
| `primary-container` | `#6D1F92` | `#6D1F92` |
| `on-primary-container` | `#F3E5FA` | `#F3E5FA` |
| `inverse-primary` | `#D98BFF` | `#8E1CC0` |
| `primary-fixed` | `#F3E5FA` | `#F3E5FA` |
| `on-primary-fixed` | `#2A0A3A` | `#2A0A3A` |
| `primary-fixed-dim` | `#D98BFF` | `#D98BFF` |
| `on-primary-fixed-variant` | `#5C1A7A` | `#5C1A7A` |

## Radius — collection `Radius` (mode: `Default`)

| Variable | Value |
| --- | --- |
| `extraSmall` | 4 |
| `small` | 8 |
| `medium` | 12 |
| `large` | 16 |
| `largeIncreased` | 20 |
| `extraLarge` | 28 |
| `extraLargeIncreased` | 32 |
| `extraExtraLarge` | 48 |

## Spacing — collection `Spacing` (mode: `Default`)

| Variable | Value |
| --- | --- |
| `extraSmall` | 4 |
| `small` | 8 |
| `medium` | 16 |
| `large` | 24 |
| `largeIncreased` | 32 |
| `extraLarge` | 48 |

## Breakpoints — collection `Breakpoints` (mode: `Default`)

| Variable | Value |
| --- | --- |
| `mediumLowerBound` | 600 |
| `expandedLowerBound` | 840 |
| `largeLowerBound` | 1200 |
| `extraLargeLowerBound` | 1600 |

Use the lower bounds as responsive breakpoints and max-width constraints. `panelMaxWidth` from NavNorte is intentionally not part of Outpost's tokens; the 3-panel layout mirrors the existing design (Home 340 / list 480 / detail 660 on a 1600-wide frame).

## Typography — text styles

Families: **Adamina** for all Display, Headline and Title styles; **Inter** for all Body and Label styles. Weights: Regular = 400, Medium = 500, Bold = 700.

Note: the installed Adamina currently has only the Regular face, so Medium/Bold Adamina styles store the requested weight but render Regular in FigCraft until heavier Adamina faces are installed. Inter resolves Regular, Medium and Bold.

| Style | Family | Weight | Size / Line | Tracking |
| --- | --- | --- | --- | --- |
| `Display/Large` | Adamina | Regular | 57 / 64 | -0.2 |
| `Display/Medium` | Adamina | Regular | 45 / 52 | 0 |
| `Display/Small` | Adamina | Regular | 36 / 44 | 0 |
| `Headline/Large` | Adamina | Regular | 32 / 40 | 0 |
| `Headline/Medium` | Adamina | Regular | 28 / 36 | 0 |
| `Headline/Small` | Adamina | Regular | 24 / 32 | 0 |
| `Title/Large` | Adamina | Regular | 22 / 28 | 0 |
| `Title/Medium` | Adamina | Medium | 16 / 24 | 0.2 |
| `Title/Small` | Adamina | Medium | 14 / 20 | 0.1 |
| `Body/Large` | Inter | Regular | 16 / 24 | 0.5 |
| `Body/Medium` | Inter | Regular | 14 / 20 | 0.2 |
| `Body/Small` | Inter | Regular | 12 / 16 | 0.4 |
| `Label/Large` | Inter | Medium | 14 / 20 | 0.1 |
| `Label/Medium` | Inter | Medium | 12 / 16 | 0.5 |
| `Label/Small` | Inter | Medium | 11 / 16 | 0.5 |
| `Display/Large Emphasized` | Adamina | Medium | 57 / 64 | 0 |
| `Display/Medium Emphasized` | Adamina | Medium | 45 / 52 | 0 |
| `Display/Small Emphasized` | Adamina | Medium | 36 / 44 | 0 |
| `Headline/Large Emphasized` | Adamina | Medium | 32 / 40 | 0 |
| `Headline/Medium Emphasized` | Adamina | Medium | 28 / 36 | 0 |
| `Headline/Small Emphasized` | Adamina | Medium | 24 / 32 | 0 |
| `Title/Large Emphasized` | Adamina | Medium | 22 / 28 | 0 |
| `Title/Medium Emphasized` | Adamina | Bold | 16 / 24 | 0.15 |
| `Title/Small Emphasized` | Adamina | Bold | 14 / 20 | 0.1 |
| `Body/Large Emphasized` | Inter | Medium | 16 / 24 | 0.15 |
| `Body/Medium Emphasized` | Inter | Medium | 14 / 20 | 0.25 |
| `Body/Small Emphasized` | Inter | Medium | 12 / 16 | 0.4 |
| `Label/Large Emphasized` | Inter | Bold | 14 / 20 | 0.1 |
| `Label/Medium Emphasized` | Inter | Bold | 12 / 16 | 0.5 |
| `Label/Small Emphasized` | Inter | Bold | 11 / 16 | 0.5 |
