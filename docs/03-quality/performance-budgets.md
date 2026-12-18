# Performance Budgets

There are no universal frame-rate, draw-call, or memory numbers in this system.
Each world sets budgets for its actual target platform and expected experience.
Do not claim compliance from editor appearance or from a single empty room.

## Project budget record

Complete the table in the world brief or copy it into a project-specific report.
Use the same build configuration and representative test scenes for baseline
and candidate measurements.

| Metric | Target / limit | Measurement method | Test scene / conditions | Result |
| --- | --- | --- | --- | --- |
| Frame time / frame rate | Project-defined | Target profiler/device |  |  |
| Draw calls / batches | Project-defined | Target profiler |  |  |
| Runtime texture memory | Project-defined | Build/profiler tooling |  |  |
| Lightmap memory | Project-defined | Build report |  |  |
| Build size | Project-defined | Build report |  |  |
| Load / join time | Project-defined | Repeated target test |  |  |

## Test conditions

Record device/model, runtime version, graphics settings, scene, avatar or
representative load, number of participants if relevant, warm-up, sample length,
and whether values are peak, average, or percentile.

## Budget changes

If a target changes, explain why, update the world brief, capture a new baseline,
and retest the representative worst case. Optimization must not introduce
collision, visual, comfort, or interaction regressions.
