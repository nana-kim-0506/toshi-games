# Toshi's Games

A small games site. Each game lives in its own folder under `games/`.

## Add a new game

1. Make a folder: `games/<game-name>/` and put the game in `games/<game-name>/index.html`.
2. Open `index.html` (the home page) and add an entry to the `GAMES` list: title, folder link, a one-line blurb, and a tile color (an SVG picture is optional).
3. Commit and push. GitHub Pages updates the site in a minute or two.

## Notes

- Everything else is self-hosted (fonts and three.js are in `assets/`). The only outside request is Cloudflare Web Analytics, which counts page views without cookies.
- Dino River Duck Hunt works with a keyboard (WASD/arrows, Space, X, Q, 1/2, P) or, on phones and tablets, with on-screen controls (stick, Fire, Ability, Swap, Pause).
