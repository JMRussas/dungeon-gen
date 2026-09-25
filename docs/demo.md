# One-minute dungeon walkthrough

[Watch the walkthrough](media/walkthrough.mp4) · [Try the live app](https://jmrussas.github.io/dungeon-gen/)

![Actual browser output from the dungeon generator](media/dungeon.png)

The recording runs the application locally. It switches among three floors, increases the grid to 6 × 6, and generates new layouts. Random layouts vary between runs.

| Time | Action |
|---|---|
| 0–10 seconds | Inspect the starting 4 × 4, three-level dungeon |
| 10–30 seconds | Switch to levels 2 and 3 |
| 30–40 seconds | Increase rows and columns to six; generate |
| 40–50 seconds | Return to level 1 |
| 50–60 seconds | Generate a different layout |

## What the implementation demonstrates

- [Maze generation](../src/algorithms/maze.ts): shuffled edges and Union-Find build a connected, acyclic maze.
- [Room assignment](../src/algorithms/rooms.ts): breadth-first distances drive placement, including the farthest room as boss.
- [Algorithm tests](../src/algorithms/__tests__): check invariants rather than requiring one random maze layout.

Run `npm ci` and `npm run dev`, then follow the steps above. Validate with `npm test`, `npm run lint`, and `npm run build`.
