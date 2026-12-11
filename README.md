# Aluva home 3D viewer

An interactive 3D model of the ground floor, traced from the architect's furniture layout (drawing W-1.01). Open it in any browser, no install needed.

- **Orbit / Top**: drag to spin, scroll or pinch to zoom.
- **Walk**: drag to look, W A S D or arrow keys (or the on-screen pad) to move, double-click/double-tap a spot to walk there. "Go to room" jumps straight into a room.
- **Restyle**: click a piece of furniture to change its style and colour, or a floor/wall to change that room's finishes. "Look" applies a whole-house preset.
- **Copy link** gives a link that opens with exactly the look you set up.

## Editing

Everything lives in `index.html`. Plan coordinates are in pixels of the plan at 100 dpi (74 px ≈ 1 m):

- `ROOMS`, `WALLS`: room outlines, walls, doors and windows.
- `ITEMS`: furniture positions and which styles/colours they offer.
- `FLOORS`, `PAINTS`, `CABS`, `TOPS`, `SETS`: finish and colour options.
- `LOOKS`: whole-house presets. Add one per style concept.

Assumed: 3.0 m ceilings, 230 mm walls, standard door and window heights. Verify against site measurements.

## Photo render and suggestions

- **Render photo** path-traces the current view into a still image (three-gpu-pathtracer). Leave it a minute for the cleanest result, then Save image.
- **Suggest a change** opens a prefilled GitHub issue titled "Suggestion: …". An hourly Claude task picks these up, comments "Working on it…", makes the change, and closes the issue with "Done. Please refresh."
