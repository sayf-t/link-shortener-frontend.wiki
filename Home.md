# Frontend Architecture

## Stack

- React 19
- TypeScript
- Vite
- CSS modules

## High-level component map

- `App`  
  - tab state + routing between views (shorten/stats)
- `ShortenForm`  
  - create link action, title polling, history persistence
- `ResultCard`  
  - short URL display/copy/title state/retry
- `StatsView`  
  - stats fetch, loading/error, chart/table sections
- `BarList` + `VisitsTable`  
  - analytics visual rendering

## Data/access layer

- `api.ts` wraps backend requests:
  - `createShortLink()`
  - `getLinkStats()`
- Types are centralized in `types/links.ts`
- Config constants live in `constants.ts`

## State and performance notes

- Debounced submit and lookup (`300ms`)
- AbortController prevents stale stats responses
- Title polling retries a few times after create
- History list is local-storage backed and capped