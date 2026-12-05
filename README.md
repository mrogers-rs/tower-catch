# Tower Catch

A browser arcade game in the spirit of the 80s lander games: fly a rocket booster down, shoot the drones with its side cannons, then hover between the launch tower's arms so they catch it.

Live at https://tower-catch.pages.dev

## Layout
- `public/index.html`: the whole game (canvas, controls, styles and script in one file).
- `functions/api/scores.js`: Cloudflare Pages Function for the global top-10 high score board.

## Deploy
Cloudflare Pages, connected to this repo. Every push to `main` deploys.
- Framework preset: None
- Build command: (empty)
- Build output directory: `public`
- KV namespace binding: `SCORES` → `tower-catch-scores` (Settings → Bindings)

## Controls
Tilt (← → or A D), Thrust (↑ W or Space), Fire both side cannons (Q E F), Grab (S ↓), Pause (P). On touch screens use the button deck along the bottom.
