# Link Shortener API Wiki

A small Rails API that creates short links, redirects visitors, and records analytics (country + timestamp per visit).

## What this service does

- Create short links from long URLs
- Redirect short codes to destination URLs
- Track visits as events
- Return aggregated stats by country/date and recent visits
- Fetch page titles asynchronously after link creation

## Quick start

```bash
bundle install
bin/rails db:create db:migrate
bin/rails server
```

Base URL (local): `http://localhost:3000`

## Main endpoints

- `POST /api/v1/links`
- `GET /api/v1/links/:short_code/stats`
- `GET /:short_code` (redirect)

## Add visuals

- [ ] Screenshot: API health/local boot in terminal
- [ ] Snapshot: API collection overview (Postman/Insomnia/Bruno)
- [ ] Diagram image: create -> redirect -> stats flow

## Related pages

- [API Reference](API-Reference)
- [Architecture & Data Flow](Architecture-and-Data-Flow)
