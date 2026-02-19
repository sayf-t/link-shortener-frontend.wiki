# Link Shortener Frontend Wiki

React + TypeScript app for creating short links and viewing analytics.

## What users can do

- Shorten long URLs
- Copy short URLs quickly
- View page title (with retry if still fetching)
- Browse local history of recently shortened links
- Open stats dashboard (total clicks, country/date bars, recent visits)
- Discover a tiny easter egg

## Quick start

```bash
npm install
npm run dev
```

Set API target via `.env`:

```bash
VITE_API_URL=http://localhost:3000
```

Default API URL: `http://localhost:3000`

## Main screens

- **Shorten tab**: create links + history
- **Stats tab**: look up code and inspect analytics

## Add visuals

- [ ] Screenshot: full app shell with tab switcher
- [ ] Screenshot: shorten result card with copy action
- [ ] Screenshot: stats dashboard with charts and visits table

## Related pages

- [User Flows & UI](User-Flows-and-UI)
- [Frontend Architecture](Frontend-Architecture)
