# Grid and Scale Standard

## Units and axes

- Model and measure in meters. One Unity unit represents one meter.
- Use `X` for width, `Y` for vertical, and `Z` for depth.
- A standard bay is `4 m × 4 m`; the standard floor-to-floor envelope is `4 m`.
- Snap primary structure at `1 m`, secondary detail at `0.25 m`.
- Use finer increments only for detail that does not change module boundaries.

## Module coordinate contract

For a module with width `W`, depth `D`, and height `H`, its default origin is
the lower-left-back corner when viewed from the front (`+Z`). The bounding
envelope is `0..W` on X, `0..H` on Y, and `0..D` on Z. A project may choose a
different pivot for a specific asset class, but must state it in the module
specification and asset register.

Faces that connect to neighboring modules MUST land on the declared grid.
Origins and bounds must be checked in both the DCC scene and the Unity prefab.

## Human-scale starting dimensions

| Feature | Standard | Notes |
| --- | ---: | --- |
| Clear ceiling | 4 m | Measure finished floor to lowest obstruction |
| Door clear opening | 2 m wide × 3 m high | Opening, not the outer frame |
| Wall thickness | 0.25 m | Use the kit interface unless a project records an exception |
| Pillar envelope | 0.5 m × 0.5 m | Confirm it does not reduce required clear width |

These are defaults, not accessibility certification. Check turning, approach,
head clearance, ramps, and player interaction in the assembled world.

## Tolerance and seams

Model to exact nominal dimensions. Do not rely on overlapping geometry or
floating-point offsets to hide an interface error. Small bevels and surface
details must not extend past a connection plane unless the kit catalog permits
the overlap. Check seams under the target lighting.

## Exceptions

Record a non-grid element's dimensions, origin, connection behavior, use case,
and neighboring interfaces in its module spec. Do not round a required
clearance down to fit a module.
