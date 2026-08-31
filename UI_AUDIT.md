# HeelApply V2 — Common App UI Audit

## Reference set
Primary reference: Common App's official **2025–2026 First-Year Application UI Update** PDF (updated May 21, 2025), especially Dashboard, My Common Application, My Colleges, College Search, and Review & Submit screens.

- https://www.commonapp.org/files/Common-App-UI-updates.pdf
- https://www.commonapp.org/blog/learn-more-about-common-apps-new-look-and-feel-2025-2026/
- UNC digital palette reference: https://www.kenan-flagler.unc.edu/wp-content/uploads/2025/02/KFBS25-005_Brand_Guide_Update_2024_FNL_Digital_revised_2.pdf

## Pixel-geometry read from the official Common App screenshots
The app screenshot embedded in Common App's 1440 px-wide reference slide occupies about 1,073 px of width before the explanatory slide copy. Its recurring desktop geometry is approximately:

| Region | Common App reference | HeelApply V2 |
|---|---:|---:|
| Main app width | ~1,073 px | 1,065 px + 14 px inter-column gaps |
| Left navigation | ~285–286 px | 286 px |
| Main work surface | ~548–550 px | 548 px max |
| Help & support | ~215–216 px | 216 px |
| Inter-column gap | ~6–7 px | 7 px |
| Logo/header band | ~64–67 px | 66 px |
| Main content inset | ~23–25 px | 23–24 px |
| Input width on forms | ~298–300 px | 300 px typical |
| Input height | ~34–37 px | 37 px |
| Desktop panel radius | ~7–9 px | 8 px |
| Selected-nav radius | ~4–5 px | 4–5 px |

These are visual measurements from the official screenshots rather than Common App-published design tokens.

## What was wrong with V1
V1 looked like a modern component-library SaaS dashboard rather than Common App:

- 12–22 px rounded cards everywhere.
- Floating stat tiles and KPI cards.
- Large decorative hero blocks.
- Strong drop shadows and nested cards.
- Top navigation bar in addition to side navigation.
- Pills/chips used as the default status language.
- Wide two-column form grids.
- Dense blue/navy branding inside the work surface.
- Discovery rendered as consumer marketplace cards.

Common App's actual 2025–26 UI is much more institutional and restrained: compact white work surfaces on a blue field, thin gray rules, black text, gray selection states, small-radius inputs, simple outlined/blue pill buttons, a dedicated help panel, and completion circles/checkmarks.

## V2 changes
### Global shell
- Rebuilt desktop into the same **286 / 548 / 216** three-column geometry.
- Removed the topbar.
- Put navigation, workspace, and Help & support in separate white panels on a Carolina-blue field.
- Added the tiny footer/legal link strip that visually anchors the Common App shell.

### Navigation
- Default pages use the same hierarchy: Dashboard, APPLY, EXPLORE, settings/user at bottom.
- Detail pages switch to a narrow icon rail + section tree, matching My Common Application / My Colleges.
- Active state is neutral gray, not Carolina blue.
- Completion is green check circles; incomplete is blue dotted circles.

### Dashboard
- Removed KPI/stat cards.
- Rebuilt around two large progress sections, with a striped neutral track and green completion fill.
- Greeting now lives in the pale aqua header block instead of a rounded marketing hero.

### Forms
- Main labels are regular weight rather than bold component labels.
- Inputs are ~300 px wide, 37 px tall, 1 px dark border, ~2 px radius.
- Required asterisks use a restrained red/pink.
- Radio questions and Clear answer buttons use the same vertical rhythm as Common App.
- Preview is an outlined pill button; Continue is a compact blue pill.

### My Clubs
- Replaced dashboard table/KPIs with Common App-style stacked organization cards.
- Each organization has a logo cell, linked title, application status, and gray Show more details strip.

### Club search
- Replaced three-column marketplace cards with compact search-result rows.
- Add action is a blue pill at the far right, matching College Search.

### Review & submit
- Added a dedicated numbered review screen with a pale yellow warning panel and final blue action.

### Organization portal
The admin side intentionally uses the same visual shell and controls, rather than introducing a second visual system. This makes HeelApply feel like one platform with two roles rather than two unrelated dashboards.

## Carolina adaptation
The shell keeps the Common App interaction grammar but changes the brand layer to UNC:

- Carolina Blue: `#4B9CD3`
- Athletics Navy: `#13294B`
- Accessible small-link blue follows the UNC/Kenan-Flagler guidance rather than using light Carolina Blue for small text.

The product deliberately does **not** copy the Common App name, logo, illustrations, or trademarked brand assets.
