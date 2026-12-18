# Standardization & Modular World-Building

**Private Library · Architectural Design SOP**  
*Core Architectural Philosophy, Design-to-Engineering Translation, and VRChat Modular Kit Specification*

- **Core Principle:** Standardization (“One Is Many”)
- **Application:** 3D Spatial Architecture & VRChat Worlds
- **Base Module:** 4-Meter VR Grid

---

## 1. Core Philosophy: Standardization (“One Is Many”)

The fundamental principle of this system is **Standardization**. Rather than fabricating bespoke geometry for every surface, a constrained set of repeatable units can compose into complex environments.

In software, the **Flyweight pattern** shares intrinsic data between repeated objects while keeping instance-specific state separate. Applied to a world kit, meshes and materials may be shared while placement and other per-instance properties vary. Reuse can improve authoring consistency; performance effects depend on the target engine and must be measured. See the [linked bibliography](docs/05-references/bibliography.md).

In design, “one is many” can support both efficiency and a shared visual language:

- **It can improve reuse.** Shared assets reduce duplicated authoring; the actual memory and rendering effects depend on the engine, asset format, and target hardware.
- **It can create a shared language.** Repeated rules may make meaningful exceptions easier to notice, but this is a design intention, not a guaranteed user response; check readability in context.

**Standardization meets composition:** Standardization alone produces a warehouse of identical pieces. Design quality emerges from how standardized pieces snap together and shape the experience.

## 2. The Principles of Design as Engineering Implications

Traditional art and design instruction presents the Principles of Design as 2D aesthetic guidelines. In 3D world-building, these principles can inform implementation choices; the following are design implications, not literal engineering laws or performance guarantees.

| Design Principle | 2D Aesthetic Dialect | 3D Systems & Engineering Implication |
| :--- | :--- | :--- |
| **Repetition** | Creates visual rhythm and pattern across a layout. | Supports reusable prefabs; compatible repeated meshes may use GPU instancing. Benefits depend on implementation and target hardware. |
| **Unity** | Harmonizes colors, shapes, and visual style. | Encourages shared materials and a coherent trim sheet; batching and draw-call outcomes depend on the render pipeline and scene. |
| **Proportion** | Establishes visual ratios between elements. | Uses the 4-meter module as this kit's planning convention; fit and comfort require testing with intended users and avatars. |
| **Contrast** | Draws attention to a focal point. | Repeated kit pieces can establish a baseline against which intentional landmarks stand out; verify readability in context. |

## 3. VRChat Modular World Kit: Project Baseline (“Goomba Kit”)

This kit proposes a consistent grid and reusable assets for Blender-to-Unity VRChat projects. It does not guarantee comfort, a specific amount of kit coverage, or a minimum draw-call count; validate the assembled world on its declared targets.

### 3.1 The Project Scale Convention

Use a **4-meter base module** as this library's project convention, not as an industry-wide VR standard. Avatar scale, movement, and comfort vary; review the assembled spaces with the intended avatar range and target users.

- **Grid Snap:** 1m major grid, 0.25m minor grid.
- **Ceiling Height:** 4m floor-to-floor envelope by default. Check finished clear height after floors, ceilings, and fixtures are assembled.
- **Doorways:** 2m wide × 3m high clear opening by default. This is a kit dimension, not a code or accessibility claim; test avatar clearance and collision.
- **Pivot Points:** Lower-left-back at `(0, 0, 0)` by default, using the coordinate contract in the [grid standard](docs/01-standards/grid-and-scale.md). Record any asset-class exception in its module specification.

### 3.2 The Core 8-Piece Kit

These eight module types are a starting kit for composing hallways, rooms, plazas, and balconies. Actual coverage depends on the world brief and may require reviewed variants or bespoke assets.

| Piece | Dimensions (W × D × H) | Role & Reuse Standard |
| :--- | :--- | :--- |
| **Floor / Ceiling** | `4m × 4m × 0.25m` | Flip upside down to double as the ceiling tile. |
| **Wall (Solid)** | `4m × 0.25m × 4m` | Primary structural workhorse; keep both sides cleanly UV-mapped. |
| **Wall (Doorway)** | `4m × 0.25m × 4m` | Centered 2m × 3m clear opening by default; validate avatar clearance and collision. |
| **Wall (Window)** | `4m × 0.25m × 4m` | Centered opening; keep glass as a separate optional plane. |
| **Pillar / Seam Cover** | `0.5m × 0.5m × 4m` | Optional joint or corner cover; verify it does not reduce required clear width. |
| **Staircase** | `4m × 4m × 4m` | Starting envelope. Specify visible steps and traversal collision separately; test slope, landing, headroom, and locomotion comfort. |
| **Beam / Trim** | `4m × 0.25m × 0.25m` | Functions horizontally as a baseboard, ceiling cornice, or railing. |
| **Half-Wall / Balcony** | `4m × 0.25m × 1.25m` | Doubles as a desk, counter, or upper-level guardrail. |

### 3.3 The Performance & Optimization Standard

Performance depends on the complete scene and target hardware. Use the following as implementation guidance, then profile and validate:

- **Shared Materials (Trim Sheet):** Map compatible meshes to a shared trim sheet texture (horizontal strips for wall paneling, floor tiles, metal trim, and emissive accents). A shared material can reduce material variety and create batching opportunities, but does not guarantee minimal draw calls; profile the assembled world on its target platform and see Unity's [static batching reference](docs/05-references/bibliography.md#unity-manual-static-batching).
- **Simple Colliders by Default:** Prefer primitive colliders for regular architectural shapes and openings. Use a Mesh Collider when the required shape justifies it, and verify its cost and behavior for the intended object and target; see the [Unity collider reference](docs/05-references/bibliography.md#unity-manual-mesh-collider).
- **Static or Instanced:** Mark objects static when their immobility, lighting, or batching workflow justifies it. Enable GPU instancing only for compatible meshes, shaders, and materials. These techniques have different constraints; choose deliberately and verify gains in the target project. See Unity's references for [static batching](docs/05-references/bibliography.md#unity-manual-static-batching) and [GPU instancing](docs/05-references/bibliography.md#unity-manual-gpu-instancing).

> **Operating Maxim:** One is many. Build the kit once, lock it to the grid, and snap it together anywhere.

## 4. Production Library

The companion [Modular World-Building Library](README.md) expands this SOP into
governance, grid and kit standards, Blender and Unity workflows, quality gates,
and reusable project templates. The [linked bibliography](docs/05-references/bibliography.md)
maps technical claims to sources; the [documentation QA report](docs/03-quality/documentation-qa.md)
records review findings and remaining validation limits. Its Markdown files are
the maintained source of truth for the production system.
