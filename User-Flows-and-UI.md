# User Flows & UI

## Flow 1: Create short link

1. User pastes a URL and clicks **Shorten**
2. App calls backend create endpoint
3. Result card shows:
   - short URL
   - target URL
   - title state (loaded/loading/retry)
4. User can copy URL or jump directly to stats

### UX details

- Submit is debounced to reduce accidental duplicate requests
- Input/button are disabled during loading
- Errors are shown inline

## Flow 2: Explore stats

1. User enters short code
2. App fetches stats
3. UI displays:
   - total clicks
   - by-country bars
   - by-date bars
   - recent visits table

### UX details

- Lookup is debounced
- In-flight request is aborted when a new lookup starts
- Data sections are only rendered when data exists

## Flow 3: History and quick reuse

- Shortened links are cached in local storage
- History appears in an accordion
- Each entry supports:
  - open short URL
  - copy URL
  - jump to stats for that code

## Easter egg

A hidden dad-joke trigger opens a small bubble and fetches jokes from `icanhazdadjoke`.

## Add visuals

- [ ] Screenshot: create link success + title loading
- [ ] Screenshot: title retry action
- [ ] Screenshot: history accordion opened
- [ ] Screenshot: easter egg bubble

## Related pages

- [Home](Home)