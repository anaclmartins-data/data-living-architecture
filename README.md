# Data as Living Architecture — Hybrid Live Edition

Generative visual series exploring data, neural lattices, and agentic systems as living architectural forms.

**This version is hybrid**: the original artworks remain, but the entire visual field (particles, connections, glow, intensity) reacts in real time to live public data.

### Live signals currently used
- Bitcoin 24h price change (CoinGecko)
- Current temperature & wind speed in London (Open-Meteo)
- Derived “System Pulse” that modulates the visuals

Data refreshes automatically every ~50 seconds. No API keys required.

## Files
- `index.html` – main page
- `styles.css` – styling + live panel
- `script.js` – particles, lightbox + live data engine
- `images/` – the four artworks

## How to host for free on GitHub Pages

1. Create a new public repository on GitHub.
2. Upload all files in this folder.
3. Go to **Settings → Pages**.
4. Source: Deploy from a branch → `main` / root.
5. Your site will be live at `https://YOUR-USERNAME.github.io/REPO-NAME/`

### Updating later
Just push new images or code changes. GitHub Pages rebuilds automatically.

## Other free hosts
- Netlify Drop (drag the folder)
- Vercel
- Cloudflare Pages

## Notes
- Completely client-side.
- Graceful fallback if any API is temporarily unavailable.
- Fully responsive.
