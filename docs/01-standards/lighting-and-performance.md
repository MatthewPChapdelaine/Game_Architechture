# Lighting and Performance Standard

## Measurement first

Every project defines target platforms, representative scenes, test conditions,
and acceptance budgets in the world brief and
[Performance Budgets](../03-quality/performance-budgets.md). Capture a baseline
before optimization and compare like-for-like builds.

## Static, baked, and instanced content

Mark objects static only when their behavior and intended lighting workflow
justify it. GPU instancing requires compatible meshes, materials, shaders, and
render settings. Static batching and instancing have different constraints and
may not benefit the same objects. Choose deliberately and profile rather than
enabling flags indiscriminately. See Unity's references on
[static batching](../05-references/bibliography.md#unity-manual-static-batching)
and [GPU instancing](../05-references/bibliography.md#unity-manual-gpu-instancing).

## Lighting and materials

Use shared materials where they preserve quality and compatibility; do not
assume material reuse guarantees a specific draw-call reduction. Document
baked-lighting assumptions, lightmap UV requirements, probe strategy, and
dynamic-light exceptions. Check seams, lightmap artifacts, exposure, and
readability at player height.

## Runtime cost review

Measure frame time, draw calls/batches, visible geometry, texture memory,
lightmap memory, and load time where the target tooling exposes them. Inspect
representative worst cases, not only an empty test room.

## Optimization loop

1. Reproduce the issue and save profiler/build evidence.
2. Identify the dominant measured cost.
3. Change one category at a time.
4. Rebuild and compare under the same conditions.
5. Check visual quality, interaction, and other target platforms for regressions.
6. Record the result in the performance budget and release review.
