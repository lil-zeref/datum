# DATUM – design-led tile setout

DATUM finds where to start the first tile so a room ends up with as few thin slivers as possible. It is one Python component for Grasshopper (Rhino 8) and works on any room outline: rectangles, L-shapes, angled walls, arches and free-form rooms.

IAAC Computational Design hackathon, December 2026 · Sahil Khan

![Before and after in a free-form room](docs/before_after_blob.png)

## The problem

On site, a tiler starts the grid from a corner or from the centre of the room. In irregular rooms that rule leaves narrow strips (slivers) at the walls: hard to cut, easy to crack, and they look wrong. DATUM tests hundreds of start positions in the real room shape, scores each one against the designer's priorities, and shows the best one next to the site rule.

**Demo video:** [docs/DATUM_demo.mp4](docs/DATUM_demo.mp4) (82 s, captions)

## Files

| File | What it is |
| --- | --- |
| `Datum_v03.gh` | The Grasshopper definition: inputs → DATUM component → display |
| `datum.py` | The script inside the DATUM component (Python 3, Rhino 8 Script Editor) |
| `docs/` | Demo video, architecture diagram, screenshots |

## How to use

1. Rhino 8, file units in **millimetres**. Draw the room floor as one closed, flat curve in the Top view.
2. Open `Datum_v03.gh`. Right-click **Room** → **Set one Curve** → click the outline.
3. Optional: set an **Anchor** point (for example a door centre) to line the grid up with.
4. Set **Tile X / Tile Y**, **Grout**, **Sliver Limit**, **Style** and **Anchor Weight**.
5. Keep **Use Best** on. The tiles update in 1–5 s.
6. Read the coloured tiles (green full, orange cut, red sliver), the before/after copy, the heatmap and the report panel. Bake the Custom Preview to keep the layout.

## Inputs

| Input | Meaning | Default |
| --- | --- | --- |
| Room | Floor outline, one closed planar curve | – |
| Tile X / Tile Y | Tile size (mm) | 600 / 600 |
| Grout | Joint width (mm); tile + grout = pitch | 3 |
| Sliver Limit | Cut pieces narrower than this are slivers (mm) | 200 |
| Style | 0 = fewer tiles and cuts, 1 = nicer cuts | 0.44 |
| Anchor / Anchor Weight | Optional point to align with, and how much it matters | – / 0.27 |
| Centre Mode | Tile centre (True) or grout cross (False) on the anchor | False |
| Use Best | Show the best layout (True) or the manual one (False) | True |
| Offset X / Y | Manual start position, used when Use Best is off | 597 / 372 |

## How it works

![Architecture](docs/architecture.png)

1. **Check and prepare**: warns about wrong units, open or self-crossing outlines and rotated walls; converts curves to short segments (0.5 mm tolerance).
2. **Test positions**: shifts the grid across one pitch in up to 40 × 40 steps, clips every tile to the room outline (Sutherland–Hodgman) and counts tiles, cuts, slivers and cut sizes. Results are cached, so the Style and Anchor sliders re-score instantly.
3. **Score and pick**: efficiency (stock tiles, cuts) and aesthetics (even cuts, no tiny pieces) blended by Style, the anchor by Anchor Weight, −15 points per avoidable sliver. The best grid position is refined in 3 mm steps.

## Where it works and where it breaks

| Test | Result | Verdict |
| --- | --- | --- |
| Free-form room 5.8 × 4.2 m | corner start 10 slivers → DATUM 7 (the minimum for that shape) | Works |
| Corridor 0.9 × 8 m | 2 slivers → 0 | Works |
| Hall 20 × 20 m, 1,156 tiles | 67 slivers → 0, about 2 s | Works |
| Arched wall, L-shape, rectangle | correct; keeps the site rule when it is already best | Works |
| Tiny room, huge tiles, zero grout, mosaic | correct | Works |
| 300 × 600 tiles | correct, but tiles are never turned 90° | Limit |
| Rotated room | grid stays along X/Y, slivers remain | Breaks, warns |
| Self-crossing outline, file in cm | results unreliable | Breaks, warns |
| Room with a column or hole | only one outline is read | Breaks |
| Curved cuts | counted the same as straight cuts | Limit |

The score is DATUM's own design objective, not a building standard. "Best" means the best of the positions tested, under the weights the designer chose.
