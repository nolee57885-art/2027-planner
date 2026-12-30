# 2027 — An Ode to the Virgo Moon ♡

A personal 2027 planner: soft pinks, lilacs, watercolor-inspired accents, and space to become.

## Features
- Daily task list with completion states and a month calendar
- Weekly habit check-ins
- Personal goals with adjustable progress
- Journal entries and a gratitude page
- Simple income / expenses / savings overview in INR
- Sticky-note style notes
- Twelve monthly chapter covers with numbered month navigation (artwork slots ready for your images)
- Downloadable JSON backup of planner data
- Responsive layout for desktop, tablet and mobile
- Browser-local persistence with localStorage

## Typography
- Script accent: [Parisienne](https://fonts.google.com/specimen/Parisienne), a free Google Fonts script with an elegant, flowing handwritten character. It is a visual substitute for HALIMUN, not an exact match.
- Display: Playfair Display
- Interface: DM Sans

Fonts load from Google Fonts. Parisienne is distributed under the SIL Open Font License 1.1; confirm current details on its Google Fonts specimen.

## Add your monthly artwork
Place one image per month in `public/months/` using these filenames: `january.webp`, `february.webp`, `march.webp`, `april.webp`, `may.webp`, `june.webp`, `july.webp`, `august.webp`, `september.webp`, `october.webp`, `november.webp`, and `december.webp`. The planner already has twelve matching chapter slots; the images can be added later without changing the app code. The year-journey background belongs at `public/journey.webp`.

## Run locally
1. npm install
2. npm run dev

## Build
1. npm run build
2. npm run preview

## Data and privacy
This first version stores entries in the current browser localStorage. It does not sync between devices or provide account-based backup yet. Export/import and cloud sync can be added next. Avoid entering sensitive information until backup/export is available.

## Next improvements
- Export/import planner data as JSON
- Full-year monthly and weekly views
- Editable monthly review and mood/energy analysis
- Optional cloud sync and authentication
- Distinct illustrated chapter-opening themes
