# Standardization & Modular World-Building

**Private Library · Architectural Design SOP**  
*Core Architectural Philosophy, Design-to-Engineering Translation, and VRChat Modular Kit Specification*

- **Core Principle:** Standardization (“One Is Many”)
- **Application:** 3D Spatial Architecture & VRChat Worlds
- **Base Module:** 4-Meter VR Grid

---

## 1. Core Philosophy: Standardization (“One Is Many”)

The fundamental principle of architecture is **Standardization**. Rather than fabricating bespoke geometry for every surface, resilient systems rely on a constrained set of repeatable units that compose into complex environments.

*Super Mario Bros.* for the NES demonstrates this principle under extreme hardware constraints (40 kilobytes of ROM). Nintendo did not merely reuse a single Goomba across the entire game; they stored **one single walking sprite** and flipped it horizontally back and forth to fake a walk cycle. Clouds and bushes used the exact same tile data, differentiated only by color palette.

In both physical and software architecture, “one is many” performs two critical functions:

- **It multiplies efficiency.** In physical building, this is the standardized brick, I-beam, or shipping container. In software engineering, it is the **Flyweight pattern**—storing heavy, shared data (such as a Goomba’s sprite and AI) in one place while tracking only tiny, unique variables (each instance’s X/Y coordinates and direction) in memory.
- **It creates a shared language.** Standardization teaches the user. Once a player interacts with the first Goomba in World 1-1, they hold a permanent mental model for every Goomba that follows. Because the baseline is predictable, any exception—a Koopa shell, a winged enemy, or a sudden pit—registers instantly without tutorial text.

**Standardization meets composition:** Standardization alone produces a warehouse of identical bricks. Architectural quality emerges from the rules of *composition*—how standardized pieces snap together. One Goomba on a flat plane is trivial; two Goombas trapped between two pipes under a row of brick blocks is a distinct spatial experience built from the exact same parts.

## 2. The Principles of Design as Engineering Laws

Traditional art and design instruction presents the Principles of Design as 2D aesthetic guidelines. In 3D world-building, games, and physical architecture, those exact principles operate as **engineering laws** governing performance, legibility, and spatial comfort.

| Design Principle | 2D Aesthetic Dialect | 3D Systems & Engineering Law |
| :--- | :--- | :--- |
| **Repetition** | Creates visual rhythm and pattern across a layout. | Drives **prefabs and GPU instancing**, allowing one mesh to populate an entire world at minimal memory cost. |
| **Unity** | Harmonizes colors, shapes, and visual style. | Enforces a **single shared trim sheet material**, keeping draw calls low and lighting cohesive. |
| **Proportion** | Establishes pleasing visual ratios between elements. | Establishes the **4-meter VR scale** so avatars never feel cramped or claustrophobic in virtual space. |
| **Contrast** | Draws the eye to a focal point on a page. | Provides the payoff of standardization: when 90% of a room is built from a predictable kit, the one unique doorway, prop, or focal point pops immediately without artificial markers. |

## 3. VRChat Modular World Standard (“Goomba Kit”)

To build a fast, clean VRChat world, lock the entire asset pipeline in Blender and Unity to a strict modular grid. Every piece must snap cleanly, feel comfortable at VR scale, and batch into as few draw calls as possible.

### 3.1 The VR Scale Standard

Real-world architectural dimensions feel cramped in virtual reality. Lock the entire kit to a **4-meter base module** to accommodate avatars (typically 1.5m–2m tall):

- **Grid Snap:** 1m major grid, 0.25m minor grid.
- **Ceiling Height:** 4m to provide generous headroom for tall avatars and jumping.
- **Doorways:** 2m wide × 3m tall to prevent players from snagging on frames.
- **Pivot Points:** Bottom-center or bottom-front-left at `(0, 0, 0)` on every mesh. Never leave pivots floating in the middle of a wall, or rotation snapping will break.

### 3.2 The Core 8-Piece Kit

Approximately 90% of a complete world—hallways, multi-story rooms, plazas, and balconies—can be assembled from eight standardized prefabs:

| Piece | Dimensions (W × D × H) | Role & Reuse Standard |
| :--- | :--- | :--- |
| **Floor / Ceiling** | `4m × 4m × 0.25m` | Flip upside down to double as the ceiling tile. |
| **Wall (Solid)** | `4m × 0.25m × 4m` | Primary structural workhorse; keep both sides cleanly UV-mapped. |
| **Wall (Doorway)** | `4m × 0.25m × 4m` | Centered 2m × 3m cutout for unobstructed avatar passage. |
| **Wall (Window)** | `4m × 0.25m × 4m` | Centered opening; keep glass as a separate optional plane. |
| **Pillar / Seam Cover** | `0.5m × 0.5m × 4m` | Placed at every wall joint and corner to hide seams and eliminate the need for custom corner meshes. |
| **Staircase** | `4m × 4m × 4m` | Visual steps paired with a **flat, invisible ramp collider** so VR players walk smoothly without camera jitter. |
| **Beam / Trim** | `4m × 0.25m × 0.25m` | Functions horizontally as a baseboard, ceiling cornice, or railing. |
| **Half-Wall / Balcony** | `4m × 0.25m × 1.25m` | Doubles as a desk, counter, or upper-level guardrail. |

### 3.3 The Performance & Optimization Standard

Standardization only delivers frame-rate gains when materials, colliders, and lighting flags follow the same discipline:

- **Shared Materials (Trim Sheet):** Map compatible meshes to a shared trim sheet texture (horizontal strips for wall paneling, floor tiles, metal trim, and emissive accents). A shared material can reduce material variety and create batching opportunities, but does not guarantee minimal draw calls; profile the assembled world on its target platform.
- **Primitive Colliders Only:** Never use Mesh Colliders on modular architecture. Attach a single Unity `BoxCollider` to each prefab (or a few simple boxes framing a doorway).
- **Static or Instanced:** Mark objects static only when their lighting and behavior require it. Enable GPU instancing only for compatible meshes, shaders, and materials. These techniques have different constraints; choose deliberately and verify gains in the target project.

> **Operating Maxim:** One is many. Build the kit once, lock it to the grid, and snap it together anywhere.

## 4. Production Library

The companion [Modular World-Building Library](README.md) expands this SOP into
governance, grid and kit standards, Blender and Unity workflows, quality gates,
and reusable project templates. Its Markdown files are the maintained source of
truth for the production system.
