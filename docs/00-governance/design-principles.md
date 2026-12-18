# Design Principles

## One is many

Reuse shared geometry and material data; vary placement, orientation, palette,
lighting, and context to create distinct experiences. Use a unique asset when
it changes function, player understanding, navigation, or a focal moment—not
only to avoid repetition.

## Rules before exceptions

Choose a grid and publish module interfaces before modeling a kit. An exception
must solve a named problem, remain compatible at its boundaries, and be entered
in the decision log.

## Legibility is functional

Use contrast, landmarks, consistent thresholds, and readable routes so a
first-time visitor can understand where to go and what can be interacted with.
Decoration must not obscure navigation or disguise hazards.

## VR scale is experienced, not inferred

Dimensions are a starting contract, not proof of comfort. Review spaces at
avatar scale, in headset when available, and with varied avatar heights.

## Optimize from evidence

Shared materials and repeated meshes can improve batching opportunities, but
do not guarantee a draw-call count or frame rate. Profile representative
scenes on the declared target and keep a baseline for comparison.

## Prefer reversible decisions

Keep source assets, identifiers, and release records stable. Make changes
incrementally so a faulty prefab, material, or scene change can be isolated
and reverted without rebuilding unrelated work.
