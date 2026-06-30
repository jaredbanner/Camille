# Cookout Roulette

A single-file mobile web app that rolls a random Cook Out tray for you: 1 entree, 2 sides, 1 drink/shake.

## Run it

Just open `index.html` in a browser. No build step, no server, no dependencies.

For mobile testing on a phone over LAN:

```
cd cookout
python3 -m http.server 8000
```

Then visit `http://<your-lan-ip>:8000/` on your phone.

## Features

- **Roll a tray** — one tap generates a full random order.
- **Reroll a slot** — the ⟳ button next to each slot rerolls only that item, keeping the rest.
- **Bookmark orders** — saved in `localStorage`, persists across sessions on the same device.
- **Local feed/ticker** — scrolling list of orders. Mixes seeded sample orders with anything you "share to feed" (also stored locally). No backend, no auth.
- **Name on feed** — optional first name / last initial, saved locally.

## Design choices

- One static HTML file: zero install, easy to deploy to any static host (GitHub Pages, Netlify, S3).
- No auth, no backend — everything lives in `localStorage`.
- The "social ticker" is intentionally fake/local. If you want a real shared feed later, swap `loadFeed`/`saveFeed` for calls to Supabase, Firebase, or a tiny serverless endpoint — the rest of the UI doesn't change.

## Menu source

The menu list is approximate and assembled from common Cook Out items; it isn't an official menu and items vary by location and season.
