# Total Football

A tiny turn-based soccer puzzle in the spirit of *Hitman GO* — dressed up as a retro Jaleco "Goal!"-style arcade cabinet, played on a CRT. Read each defender's facing, time the patrols, win the ball back, and score the one goal that matters. 14 hand-built levels, one self-contained HTML file.

## Play

The game fetches its audio at runtime, so it needs to be **served over HTTP** (opening `index.html` straight from disk won't load the sounds). Any static server works:

```bash
# Python
python -m http.server 5500
# then open http://localhost:5500
```

```bash
# Node
npx serve
```

## How to play

- **Move**: arrow keys, swipe, or click/drag toward an adjacent node.
- **Facing matters** — step onto a defender from **behind or the side** for a takedown (🟨 yellow card; a second is a red and you're sent off). Step into a defender that's **facing you** and they tackle you — out.
- A defender **with the ball**: take it from the **front** for a clean steal (no card); from behind/side it's a foul.
- You **can't barge the keeper** — beat him by reaching an open goal post.
- The pulsing gold chevrons telegraph each routed defender's **next** step. Use them to time your run.
- Get the ball into the net.

## Tech

- Single self-contained `index.html` — vanilla JS, inline SVG, no build step or dependencies.
- Time-expanded BFS solver verifies every level is solvable and sets the par for the star rating.
- Web Audio API mixes a looping crowd bed with one-shot SFX and language-aware goal commentary.
- Web Animations API drives the piece/ball motion; CSS handles the crowd, CRT scanlines, and vignette.

## Credits & licenses

- Sprites — [Kenney Sports Pack](https://kenney.nl/assets/sports-pack) (CC0).
- "GOAL!" typeface — [Pixelta](https://www.fontspace.com/pixelta-font-f162868) (freeware, **non-commercial**).
- Scoreboard/UI typeface — Press Start 2P (OFL).
- Game code © Nauman Shah.
