# Data as Living Architecture — Hybrid Live Edition

Generative visual series exploring data, neural lattices, and agentic systems as living architectural forms.

**This version is hybrid**: the original artworks remain, but the entire visual field (particles, connections, glow, intensity) reacts in real time to live public data.

### Live signals currently used
- Bitcoin 24h price change (CoinGecko)
- Current temperature & wind speed in London (Open-Meteo)
- Derived “System Pulse” that modulates the visuals

Data refreshes automatically every ~50 seconds. No API keys required.

## Current status
Core files are in the repo (`index.html`, `styles.css`, `README.md`).

**Please upload these remaining files** from the zip (use GitHub → Add file → Upload files):
- `script.js`
- the entire `images/` folder (4 JPG files)

Then enable GitHub Pages:
1. Go to **Settings → Pages**
2. Source: **Deploy from a branch** → `main` / `(root)`
3. Save

**Live URL once ready:**
https://anaclmartins-data.github.io/data-living-architecture/

## Notes
- Completely client-side.
- Graceful fallback if any API is temporarily unavailable.
- Fully responsive.
