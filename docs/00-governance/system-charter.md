# System Charter

## Mission

Build legible, comfortable, maintainable spatial worlds from a small library of
standardized modules. Reuse should make creation faster without making every
space feel identical.

## Scope

The system covers world briefs, the 4-meter modular kit, asset production,
Unity assembly, navigation and comfort, validation, and maintenance. It is
written for Blender-to-Unity work with VRChat as a target use case.

This library is not a Unity package, Blender add-on, world-specific design, or
guarantee of compatibility with any particular SDK version. Projects MUST name
their engine, SDK, target platforms, and tested versions in their world brief.

## System layers

1. **Intent:** audience, experience, constraints, and acceptance criteria.
2. **Spatial grammar:** grid, dimensions, module interfaces, and exceptions.
3. **Assets:** source meshes, materials, prefabs, colliders, and metadata.
4. **Composition:** rooms, routes, sightlines, transitions, and focal moments.
5. **Verification:** measurable checks, user testing, performance evidence,
   and release records.

Each layer consumes the preceding layer's decisions. A downstream asset should
not invent a new grid or interface without a recorded exception.

## Definition of done

A world increment is ready when:

- Its brief and project-specific constraints are current.
- New or changed assets appear in the asset register.
- Required checks in the validation matrix pass, or have a visible exception.
- Comfort, navigation, and multiplayer-relevant interactions were reviewed.
- The target build and platform are recorded with test evidence.
- Release notes describe changes, known issues, and rollback information.

## Roles

One person may hold multiple roles. Every project still names an accountable
owner for each decision.

| Role | Accountability |
| --- | --- |
| World owner | Scope, acceptance criteria, release decision |
| Spatial designer | Layout, player routes, visual hierarchy, comfort |
| Asset author | Source geometry, UVs, materials, export and metadata |
| Integrator | Prefabs, collision, lighting setup, scene composition |
| Reviewer / tester | Independent checks, playtest observations, evidence |

## Tailoring

Small prototypes may combine workflow steps, but MUST retain the grid contract,
asset identity, a review pass, and a recorded build target. Any waived check
must have an owner, rationale, and follow-up date.
