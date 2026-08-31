# HeelApply MVP — V2

A browser-only prototype for a Common-App-style student organization application platform at UNC Chapel Hill.

## Open
Open `index.html` directly in a modern browser. No install or server is required.

## Two flows
**Applicant:** shared student profile, club search, My Clubs, organization-specific supplements, review + submit.

**Organization:** recruiting dashboard, application builder, common-profile field requests, applicant review queue, scoring/decision flow, CSV export.

## Persistence
Prototype data is stored in browser `localStorage`. Use **Reset demo** in the interface to restore sample data.

## V2 visual direction
V2 was rebuilt against Common App's official 2025–26 UI screenshots rather than generic SaaS dashboard patterns. See `UI_AUDIT.md` for the geometry and design-system comparison.

## Backend
There is no server/database/authentication yet. A production next step would likely use Next.js/React + Supabase/Postgres + object storage + UNC authentication or verified `@unc.edu` accounts.
