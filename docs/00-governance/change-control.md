# Change Control

## What is controlled

Shared dimensions, module interfaces, naming rules, material contracts,
collision rules, and quality gates are standards. World-specific art direction,
layout, and approved exceptions belong to the world project.

## Change procedure

1. Describe the problem and affected projects/assets.
2. Propose the smallest compatible change and identify migration work.
3. Record alternatives, risks, and compatibility in a
   [Decision Record](../04-templates/decision-record.md).
4. Review affected standards and workflows together; update examples and
   templates that depend on the change.
5. Validate a representative asset and one assembled scene.
6. Publish the decision and update the status/date in affected documents.

## Compatibility policy

- **Compatible:** existing compliant assets remain valid without edits.
- **Migration required:** existing assets need a documented conversion; provide
  steps and a completion owner.
- **Breaking:** module dimensions, interfaces, or identifiers change. Create a
  new standard version or an explicit migration plan; do not overwrite history.

## Review checklist

- Is the reason backed by a reproducible issue or project requirement?
- Are dimensions, axes, pivots, and connections unambiguous?
- Are Blender, Unity, QA, and registry instructions consistent?
- Can a reviewer verify compliance without guessing?
- Are legacy assets and exceptions accounted for?

## Versioning

Use `major.minor.patch` for releases of the shared system: major for breaking
contracts, minor for additive standards, patch for clarification and corrections
that do not change behavior. Date individual decisions using ISO `YYYY-MM-DD`.
