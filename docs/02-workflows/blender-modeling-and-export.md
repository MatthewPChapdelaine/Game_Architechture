# Blender Modeling and Export Workflow

## Before modeling

1. Read the grid, kit catalog, naming, and material standards.
2. Copy the [Module Specification](../04-templates/module-spec.md).
3. Confirm intended dimensions, pivot, front axis, interfaces, material slots,
   collider plan, target export format, and owner.

## Model

1. Set scene units to metric and confirm the project unit scale. See the
   [Blender units reference](../05-references/bibliography.md#blender-manual-units).
2. Model the nominal envelope against a dimensioned reference or grid.
3. Keep the module origin and connection planes exact.
4. Apply transforms before export where the pipeline requires it; verify scale
   remains `1,1,1` in the exported asset.
5. Keep topology appropriate to silhouette and target use; remove hidden
   surfaces only when they cannot become visible through reuse.
6. Create non-overlapping UVs for the atlas and a lightmap UV set if required.
7. Name objects and materials using stable IDs; separate visual geometry from
   collision proxies when that simplifies maintenance.

## Review in Blender

- Check dimensions, pivot, axes, face normals, non-manifold geometry, UVs,
  material slots, and seams.
- Place two copies in every supported orientation and inspect the join.
- Check the module against the brief's visual and performance constraints.

## Export

Export only approved objects and required data. Use the format and options named
by the project; do not assume one FBX preset is correct for every pipeline.
See the [Blender FBX reference](../05-references/bibliography.md#blender-manual-fbx)
and verify the selected exporter options in the target application.
Export a test copy, import it into the target Unity version, and verify
orientation, scale, normals, materials, naming, and pivot before publishing.

## Handoff

Update the asset register and module specification with source/export paths,
version, review status, known limitations, and verification date. Keep source
files editable and make the published export reproducible from them.
