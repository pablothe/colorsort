# Color Sort

A small single-file browser puzzle: pour colored liquids between bottles until each bottle holds a single color. The only scratch space you have is a couple of empty bottles — the challenge is tracking your degrees of freedom.

## Play

Open [`index.html`](index.html) in any modern browser — double-click the file, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

No build step, no dependencies, no tracking. Everything is in one HTML file.

## Controls

- Click a bottle to pick it up, click another to pour.
- You can only pour onto an empty bottle, or onto a matching color on top.
- Consecutive same-color layers pour together.
- Win when every bottle is either empty or full of a single color.

Keyboard: `U` undo, `R` restart, `N` new puzzle, `Esc` deselect / close win screen.

## Difficulty

| Level  | Colors | Empty bottles |
| ------ | ------ | ------------- |
| Easy   | 4      | 2             |
| Medium | 6      | 2             |
| Hard   | 8      | 2             |
| Expert | 10     | 2             |

Best-move counts are saved per difficulty in `localStorage`.

## Tech

Plain HTML/CSS/JS. Bottles are inline SVG with a `clipPath` for the glass shape and fixed-slot `<rect>` layers whose `fill`/`opacity` transition on pour. Light/dark modes follow `prefers-color-scheme`.
