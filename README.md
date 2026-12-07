# christmas-tree · v17.6

An interactive particle Christmas tree — a self-contained `index.html`
(no build step, no framework) plus one ambient music file.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole scene: canvas renderer, interaction, audio wiring |
| `bgm.mp3` | 60 s instrumental Christmas background music (loop, ~936 KB) |

## Features

- ~5,400 particle needles rendered on a 2D canvas with pseudo-3D projection
- Spiral string of colour-cycling lights with individual pulse phases
- Glowing star with rotating light rays at the apex
- 3D snowfall with wind sway, plus a soft snow mound at the base
- Drag to rotate · scroll / pinch to zoom · auto-rotation when idle
- Click the headline to write your own greeting: 50-character limit, golden
  shimmering text, auto-shrinks when long, remembered in `localStorage`
- Looping background music with 1.8 s fade-in; starts on the first click/keypress
  (browsers block un-gestured autoplay), toggled by the ♪ button
- Responsive layout, device-pixel-ratio aware, reduced particle count on small screens

## Run

Keep `bgm.mp3` next to `index.html`, then open `index.html` in any modern browser,
or serve the folder:

```bash
python -m http.server 8080
# then visit http://localhost:8080
```

## Deploy

Any static host works — GitHub Pages, Netlify, Vercel, Cloudflare Pages.
For GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / `(root)`**.