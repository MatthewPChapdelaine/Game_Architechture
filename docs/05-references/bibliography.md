# Linked Bibliography

Primary sources are preferred for engine and platform behavior. These references
support the technical guidance below; they do not prove that the kit's chosen
dimensions are comfortable or suitable for every project.

**Accessed:** 2026-12-18. Online manuals can change; confirm the page for the
Unity, Blender, and VRChat versions recorded in each project's brief.

## References

### Game Programming Patterns: Flyweight

[Robert Nystrom, “Flyweight,” *Game Programming Patterns*](https://gameprogrammingpatterns.com/flyweight.html)

Explains separating shared intrinsic data (for example, mesh and texture data)
from per-instance state (such as position and scale). This supports the
software-pattern analogy in the SOP, not a claim about a specific commercial
game's implementation.

### Unity Manual: GPU Instancing

[Unity User Manual, GPU instancing](https://docs.unity3d.com/Manual/GPUInstancing.html)

Describes rendering repeated compatible mesh/material instances and documents
shader, render-pipeline, lighting, and platform constraints. Unity explicitly
notes that gains depend on platform/GPU; this is why the library requires target
profiling rather than promising a frame-rate or memory reduction.

### Unity Manual: Static Batching

[Unity User Manual, Static batching](https://docs.unity3d.com/Manual/static-batching.html)

Explains how static batching combines eligible static meshes using the same
material to reduce render-state changes/draw calls and describes limitations.
Supports the qualified batching guidance; it does not support “mark everything
static” or a fixed draw-call target.

### Unity Manual: Mesh Collider

[Unity User Manual, Mesh Collider component reference](https://docs.unity3d.com/Manual/class-MeshCollider.html)

Documents mesh colliders as a way to match complex geometry and notes that
primitive colliders can be more efficient and stable for moving or dynamic
objects. Supports choosing collision shapes for the use case, not a blanket
prohibition on mesh colliders.

### VRChat Creator Docs: World Creation and Optimization

[VRChat, World Creation, Optimization, and Community Labs Tips](https://creators.vrchat.com/worlds/submitting-a-world-to-be-made-public/)

Platform-specific advice includes testing in VR, checking performance, being
cautious with mirrors and real-time lights, and a current recommendation to aim
for at least 45 FPS with one VR user at spawn. Treat that figure as VRChat
guidance in its stated context, not a universal hardware budget or certification.

### VRChat Creator Docs: First World

[VRChat, Creating Your First World](https://creators.vrchat.com/worlds/creating-your-first-world/)

Documents the Unity/SDK world workflow, SDK validation messages, and local build
and test options. Supports keeping a build target and SDK validation in the
project's release workflow; it does not replace runtime or multiplayer testing.

### Blender Manual: Units

[Blender Manual, Scene Properties: Units](https://docs.blender.org/manual/en/latest/scene_layout/scene/properties.html)

Documents Blender's metric/imperial display units and unit scale. It supports
the modeling workflow's unit configuration; the library's “one Unity unit is
one meter” mapping remains an explicit project convention to verify on import.

### Blender Manual: FBX

[Blender Manual, FBX import/export](https://docs.blender.org/manual/en/latest/files/import_export/fbx.html)

Describes FBX as an interchange format and points to Blender's exporter. It
supports using a documented interchange workflow, but export settings and
round-trip correctness still require checking in the declared Unity version.

### W3C: XR Accessibility User Requirements

[W3C Working Group Note, XR Accessibility User Requirements](https://www.w3.org/TR/xaur/)

Collects XR accessibility user needs and considerations. The document explicitly
states that it is not a set of baseline requirements. It informs the library's
review prompts; it does not certify accessibility or validate the dimensions in
this kit.

## Claim-to-source map

| Library claim or practice | Evidence | What the source does not establish |
| --- | --- | --- |
| Share reusable data, vary per-instance state | [Flyweight](#game-programming-patterns-flyweight) | That a particular world will use less memory or run faster |
| Consider GPU instancing for repeated compatible meshes | [GPU instancing](#unity-manual-gpu-instancing) | That every material, shader, pipeline, or device benefits |
| Use static batching selectively | [Static batching](#unity-manual-static-batching) | That every placed object should be marked static |
| Prefer simple collision shapes where they meet the need | [Mesh Collider](#unity-manual-mesh-collider) | A universal rule against mesh colliders |
| Test world builds and measure target performance | [VRChat optimization tips](#vrchat-creator-docs-world-creation-and-optimization), [VRChat first-world guide](#vrchat-creator-docs-first-world) | A substitute for project-specific device and multiplayer tests |
| Configure units and validate interchange | [Blender Units](#blender-manual-units), [Blender FBX](#blender-manual-fbx) | An automatic guarantee of Blender-to-Unity scale correctness |
| Consider diverse XR interaction and accessibility needs | [W3C XR Accessibility](#w3c-xr-accessibility-user-requirements) | Compliance, certification, or universal comfort |

## Unvalidated project conventions

No reference above establishes the library's 4 m bay, 4 m ceiling envelope,
2 m × 3 m doorway, 1 m / 0.25 m grid, 0.5 m pillar, or 90% kit coverage as
universal or evidence-based values. The 90% assertion has been removed. The
remaining dimensions are explicitly project baselines; validate them with
representative avatars, traversal tests, and the intended audience before
adopting them for a production world.

The previous detailed *Super Mario Bros.* claims about ROM size, Goomba sprite
flipping, and cloud/bush tile reuse were not independently supported by a
reliable source in this review and have been removed rather than cited as fact.
