# christmas-tree · v17.6

An interactive particle Christmas tree — a single self-contained `index.html`
(no build step, no dependencies, no external assets).

## Features

- ~5,400 particle needles rendered on a 2D canvas with pseudo-3D projection
- Spiral string of colour-cycling lights with individual pulse phases
- Glowing star with rotating light rays at the apex
- 3D snowfall with wind sway, plus a soft snow mound at the base
- Drag to rotate · scroll / pinch to zoom · auto-rotation when idle
- Optional synthesized "Jingle Bells" melody via Web Audio (no audio files)
- Responsive layout, device-pixel-ratio aware, reduced particle count on small screens

## Run

Open `index.html` in any modern browser, or serve it:

```bash
python -m http.server 8080
# then visit http://localhost:8080
```

## Deploy

Any static host works — GitHub Pages, Netlify, Vercel, Cloudflare Pages.
For GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / `(root)`**.