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
- Global search across tasks, journal entries, notes, dreams, memories and reflections
- Recurring daily, weekly and monthly tasks
- JSON backup and restore
- Scrapbook photo uploads (small images stored in browser data)
- Self-discovery prompts, seasonal bucket lists and a visual vision archive
- Reading, sleep, dreams, meditation, mood and energy trackers
- Monthly reviews with task, journal, memory, sleep, meditation, reading and mood statistics
- Four-quarter year journey with interactive milestone checklists and beginning/mid-year/year-end letters
- Lunar observatory with 2027 astronomical moon phase times in IST, Pune Amavasya/Purnima tithi timings, a wider curated Pune/Marathi list of Ekadashi, Sankashti, major festivals and seasonal observances, plus a separate personal auspicious-date layer
- Dedicated twelve-month photograph library and separate year-journey background, stored locally in browser IndexedDB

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

## Calendar data and accuracy
- Astronomical 2027 moon phase instants are shown in IST, based on the AstroPixels 2027 IST sky almanac.
- Pune Amavasya observance dates and tithi start/end timings are based on Drik Panchang's 2027 Pune Amavasya calendar.
- Pune Purnima dates and tithi timings are based on Hora Panchang's 2027 Pune listing.
- Major Hindu festival dates are curated from Drik Panchang's 2027 Hindu calendar for Pune.
- The planner intentionally distinguishes the astronomical phase instant from local tithi/observance dates. It is not a full daily Panchang: daily Nakshatra, Yoga, Karana, sunrise/sunset, Rahu Kalam and tradition-specific muhurta are not yet calculated for every date. Festival and vrat dates may vary by tradition; verify important religious observances with your preferred local Panchang.

## Data and privacy
Planner entries are stored in the current browser localStorage. Photographs are resized and stored in the same browser's IndexedDB. There is no account-based cloud sync; data and photos do not automatically appear on another device. JSON backup/restore covers planner data; keep original photos separately. Keep regular backups. Avoid entering highly sensitive information.

## Remaining enhancements
- Optional authenticated cloud sync across devices
- Full daily Panchang data (daily Nakshatra, Yoga, Karana, sunrise/sunset, Rahu Kalam and tradition-specific muhurta) remains outside the current curated important-date calendar
- In-app push notifications (a separate calendar reminder can be used instead)
- More complete budget categories and expense history
- Seasonal chapter photography and year-journey artwork supplied by the user
