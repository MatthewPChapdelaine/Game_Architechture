# Unity Assembly and Prefab Workflow

## Project setup

Record Unity version, render pipeline, VRChat SDK version, target platforms,
package constraints, and build target in the world brief. Use the project's
approved folder structure and source-control rules.

## Import and prefab

1. Import an approved export and verify scale, axes, normals, UVs, and material
   assignment against its module spec.
2. Configure mesh compression, read/write, and collider import settings only
   where justified by the project.
3. Create a prefab with stable name and clean hierarchy.
4. Add simple colliders according to the collision standard.
5. Assign shared materials and configure static/instancing behavior deliberately.
6. Add a thumbnail/reference and update the asset register.

## Scene assembly

- Snap module origins to the declared grid; do not repair a mis-modeled asset
  with arbitrary per-instance offsets.
- Group scene hierarchy by functional area or system, not by author.
- Separate reusable prefabs from one-off set dressing.
- Use prefab variants only for intentional, traceable differences.
- Verify door openings, routes, floor continuity, ceilings, and seams in context.

## Integration review

Open the scene in the target editor version. Check missing references, console
errors, material/shader compatibility, collider gaps, prefab overrides, lighting
setup, and profiler behavior. Capture evidence and route failures to the asset
owner before release.
