# Frontend Architecture

## Stack

- React 19
- TypeScript
- Vite
- CSS modules

## High-level component map

- `App`
  - tab state + switching between shorten/stats views
- `ShortenForm`
  - create link action, title polling, history persistence
- `ResultCard`
  - short URL display/copy/title state/retry
- `StatsView`
  - stats fetch, loading/error, chart/table sections
- `BarList` and `VisitsTable`
  - analytics rendering
- `DadJokeEasterEgg`
  - optional fun overlay

## Data and API layer

- `api.ts` wraps backend requests:
  - `createShortLink()`
  - `getLinkStats()`
- Shared types in `types/links.ts`
- Timing/config constants in `constants.ts`

## State and performance notes

- Debounced submit and stats lookup (`300ms`)
- `AbortController` prevents stale stats responses
- Title polling retries after create
- History is local-storage backed and capped

## Add visuals

- [ ] Diagram: component tree
- [ ] Snapshot: network panel for create + stats calls
- [ ] Snapshot: localStorage history key and value

## Related pages

- [Home](Home)