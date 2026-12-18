# Validation Matrix

Run applicable checks for every release candidate. Mark `N/A` with a reason;
do not leave rows ambiguous. Add project-specific checks from the world brief.

| Area | Check | Evidence | Gate |
| --- | --- | --- | --- |
| Dimensions | Module envelope matches spec and grid | DCC measurement / Unity inspection | Pass or approved exception |
| Pivot and axes | Origin, orientation, and scale are correct | Import or prefab inspection | Pass |
| Geometry | No unintended gaps, inverted normals, or visible intersections | DCC review and assembled capture | Pass |
| Materials | Slots, UVs, atlas regions, and shaders match project | Material test capture | Pass |
| Collision | Openings clear; no snagging, holes, or invisible blockers | Playtest notes/video | Pass |
| Navigation | Primary route, exits, thresholds, and vertical access are understandable | Route walkthrough | Pass |
| Comfort | Height, slopes, effects, and sightlines reviewed at player scale | Comfort review | Pass or tracked limitation |
| References | No missing assets, broken links, or unexpected console errors | Editor log/build check | Pass |
| Performance | Representative scenes meet project-defined budgets | Profiler/build report | Pass or owner-approved exception |
| Build | Correct target, SDK, and source revision recorded | Build record | Pass |
| Multiplayer | Relevant interactions and shared-state behavior tested | Scenario results | Pass or N/A with reason |

## Severity

- **Blocker:** prevents safe/usable traversal, breaks a critical interaction, or
  prevents the declared target build. Must be fixed before release.
- **Major:** materially harms experience or exceeds a required budget. Fix or
  obtain a documented owner-approved exception before release.
- **Minor:** limited impact; may be scheduled after release with an owner and due
  date.

## Result record

For every failed or waived check, record the finding, affected asset/location,
severity, owner, disposition, and retest result in the review report.
