# ReviewLens

A Chrome extension that displays IMDb, TMDB, Metacritic, and Rotten Tomatoes ratings and reviews directly on Netflix title pages.

## Project Structure

```
ReviewLens/
  backend/           Vercel serverless backend (API proxy)
    api/reviews.js   Single endpoint: GET /api/reviews?title=...&year=...
    vercel.json      Vercel config
    .env.example     Required environment variables
  extension/         Chrome extension (Manifest V3, vanilla JS)
    manifest.json
    src/
      background/    Service worker (calls backend, caches responses)
      content/       Content scripts (Netflix DOM detection, UI injection)
        ui/          Overlay, panel, and review components
      options/       Options page (feature toggles, attribution)
    styles/          Scoped CSS (Netflix-like dark theme)
    icons/           Extension icons
```

## Setup

### 1. Backend (Vercel)

1. Get free API keys:
   - OMDb: https://www.omdbapi.com/apikey.aspx
   - TMDB: https://www.themoviedb.org/settings/api

2. Deploy to Vercel:
   ```bash
   cd backend
   vercel
   ```

3. Set environment variables in the Vercel dashboard:
   - `OMDB_API_KEY`
   - `TMDB_API_KEY`

4. Note your deployment URL (e.g. `https://reviewlens-backend.vercel.app`).

### 2. Extension

1. Update `host_permissions` in `extension/manifest.json` with your backend URL.

2. Update `API_BASE` in `extension/src/background/service-worker.js` with your backend URL.

3. Load the extension in Chrome:
   - Go to `chrome://extensions/`
   - Enable "Developer mode"
   - Click "Load unpacked"
   - Select the `extension/` folder

4. Open Netflix and navigate to any title page to see ratings.

## Features

- **Ratings overlay**: IMDb, TMDB, RT, and Metacritic scores inline with Netflix metadata
- **Reviews panel**: Slide-out drawer with review excerpts and "Read full review" links
- **Random review**: One-click random review from available reviews
- **Rating comparison**: Side-by-side comparison of all available ratings
- **Should I Watch This?**: One-line recommendation based on aggregated scores
- **Error handling**: "Reviews unavailable" message with retry button
- **Options**: Toggle comparison, recommendation, and random review features

## Data Attribution

Ratings and reviews provided by [TMDB](https://www.themoviedb.org/) and [OMDb](https://www.omdbapi.com/). ReviewLens is not affiliated with Netflix, TMDB, or OMDb.
