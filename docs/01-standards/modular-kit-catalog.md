# Modular Kit Catalog

The catalog establishes nominal envelopes and intended roles. It does not
replace a module specification: openings, interfaces, pivot, material slots,
and collider layout must be documented for each produced asset.

| ID | Module | Nominal envelope (W × D × H) | Primary use |
| --- | --- | --- | --- |
| `FLR-4` | Floor / ceiling tile | 4 × 4 × 0.25 m | Horizontal bay surface |
| `WAL-S4` | Solid wall | 4 × 0.25 × 4 m | Structural room boundary |
| `WAL-D4` | Door wall | 4 × 0.25 × 4 m | Wall with 2 × 3 m clear opening |
| `WAL-W4` | Window wall | 4 × 0.25 × 4 m | Wall with documented window opening |
| `PIL-05` | Pillar / seam cover | 0.5 × 0.5 × 4 m | Joint cover or structural accent |
| `STP-4` | Stair bay | 4 × 4 × 4 m | Vertical route; geometry and collider specified separately |
| `TRM-4` | Beam / trim | 4 × 0.25 × 0.25 m | Reusable linear trim |
| `HWF-4` | Half-wall / guardrail | 4 × 0.25 × 1.25 m | Counter, desk, or edge barrier |

## Interfaces

- `FLR-4` tiles align on the 4 m plan grid; the top surface elevation is
  documented in the prefab.
- Walls occupy one 4 m bay and share the same end planes and vertical envelope.
- Door and window variants preserve the wall's external envelope.
- `TRM-4` and `HWF-4` align to bay edges and must not silently reduce a required
  clear opening or walking width.
- `STP-4` is a spatial placeholder, not a universal stair design. Record rise,
  run, headroom, landing, traversal collider, and target comfort test per use.

## Kit acceptance

Every kit asset MUST have a stable ID, nominal dimensions, pivot, front axis,
connection planes, material assignment, collider approach, source file, export
version, and a thumbnail or reference capture. See the
[Module Specification](../04-templates/module-spec.md).

## Optional variants

Create variants for a demonstrable gameplay, navigation, or art-direction need.
Preserve the base interface and identify the variant in the asset ID. Avoid
forking the mesh solely for color; prefer material properties or palette data
when the project's render path supports it.
