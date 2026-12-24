# Aluva home 3D viewer

An interactive 3D model of the ground floor, traced from the architect's furniture layout (drawing W-1.01). Open it in any browser, no install needed.

- **Orbit / Top**: drag to spin, scroll or pinch to zoom.
- **Walk**: drag to look, W A S D or arrow keys (or the on-screen pad) to move, double-click/double-tap a spot to walk there. "Go to room" jumps straight into a room.
- **Restyle**: click a piece of furniture to change its style and colour, or a floor/wall to change that room's finishes. "Look" applies a whole-house preset.
- **Walk upstairs**: in Walk, go to the foot of the curved stair in the living room and keep walking; you climb to the upper foyer and can walk into the first-floor rooms. Rooms lists first-floor rooms too, and the "1st floor" button hops between floors while walking.
- **Measure** (or press M): click two points on floors, walls or furniture for a dimension in metres and feet/inches. Shift keeps the second point level. Undo, Clear all, Done.
- **Move furniture**: press and hold a piece (or click it first), then drag it. Dining chairs and bar stools move one by one, and travel with their table. In Top view pieces drag straight away. Undo (Ctrl+Z) and Reset layout sit under the title. The item panel also rotates 15°/45°, nudges 15 cm, raises it on a 10 or 15 cm plinth, hides it, or puts it back. R rotates, Delete hides. Every piece has a switch under Layers, grouped by room, so hidden furniture can be shown again there.
- **Copy link** gives a link that opens with exactly the look and furniture layout you set up (layout is also kept in the browser).

## Where it is published

The viewer has its own page, separate from the website: https://claude.ai/artifact/HoHfyAo4FJQzL5g3fT5Hxs (`index.html` and `assets/env/lebombo_1k.png`, the same files as here, with the `downloads` capability for Save image). A merge here does not update that page; publish the two files to it again. `/aluvahome/` on the website stays offline and only forwards to the main page.

## Editing

Everything lives in `index.html`. Plan coordinates are in pixels of the plan at 100 dpi (71 px ≈ 1 m):

- `ROOMS`, `WALLS`: room outlines, walls, doors and windows.
- `ITEMS`: furniture positions and which styles/colours they offer.
- `FLOORS`, `PAINTS`, `CABS`, `TOPS`, `SETS`: finish and colour options.
- `LOOKS`: whole-house presets. Add one per style concept.

Assumed: 3.0 m ceilings, 230 mm walls, standard door and window heights. Verify against site measurements.

## Render

- **Render photo** path-traces the current view into a still image (three-gpu-pathtracer). Leave it a minute for the cleanest result, then Save image.
