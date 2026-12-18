# Release and Maintenance Workflow

## Pre-release

1. Freeze the declared release candidate and record source revision.
2. Confirm project/SDK versions and platform build target.
3. Run the [Validation Matrix](../03-quality/validation-matrix.md).
4. Complete the [Review Checklists](../03-quality/review-checklists.md).
5. Record performance evidence, known issues, and any accepted exceptions.
6. Complete release notes and identify rollback/recovery steps.

## Release

The world owner approves publication after required gates pass. Keep the
published build identifier, date, target, and source revision in the release
record. Do not publish a build with unresolved critical collision, navigation,
or stability issues.

## Maintenance

For a defect report, capture a reproducible location and steps, affected build,
expected/actual behavior, and severity. Triage to the relevant asset or scene
owner. Validate the fix in isolation and in the integrated world before
publishing an update.

## Deprecation

When replacing a module or material, identify affected prefabs and scenes,
provide a migration path, update the registry, and keep the old ID traceable.
