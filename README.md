# Room Planner

Draw a room to scale, put in windows, doors, a bed and furniture, and move them until everything fits. It runs in the
browser and keeps your rooms on your own device.

**[Open the planner](https://dymytrii-tretiakov.github.io/planner/)**

![A room of 6 by 4 metres with a window, a door, a bed and a table](docs/planner.png)

## What it does

- A room of any size in metres, with walls, a grid and dimensions
- Windows and doors that slide along the walls; a door has a hinge side, an opening angle and can be mirrored
- Beds with bedside tables, and furniture with your own names and sizes
- Things stay inside the room and do not overlap
- Several rooms saved in the browser (IndexedDB)

Drag things to move them. Press <kbd>R</kbd> to turn the selected bed or piece of furniture.

## Run it

```sh
npm install
npm run dev
```

## How it is built

TypeScript and the Canvas API, no framework and no runtime dependencies.

- `src/models`: the room and the things in it, in metres
- `src/core/layers`: drawing and dragging, one layer for openings, one for beds, one for furniture
- `src/core/storage`: saved rooms
- `src/core/PlannerApp.ts`: connects the page to all of these

Every push to `main` is published to GitHub Pages.
