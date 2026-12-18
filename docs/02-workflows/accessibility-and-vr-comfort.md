# Accessibility and VR Comfort Workflow

This workflow is a design review aid, not a claim of accessibility compliance.
Test with the intended audience and target hardware.
For broader XR accessibility needs, consult the
[W3C XR Accessibility User Requirements](../05-references/bibliography.md#w3c-xr-accessibility-user-requirements);
it is informative guidance, not a conformance standard.

## Spatial comfort

- Inspect clear height, thresholds, slopes, landings, and sudden openings from
  multiple avatar heights.
- Avoid relying on forced camera movement, tight repetitive passages, or
  visually confusing floor/edge transitions.
- Keep collision surfaces predictable and test locomotion on every route.
- Offer a safe way to pause, leave, or recover from a disorienting area.

## Wayfinding and perception

- Provide more than one cue for critical navigation (shape, light, landmark,
  text, or sound as appropriate).
- Maintain readable contrast for doors, edges, interactables, and hazards.
- Do not communicate essential state by color alone.
- Review visual effects, flicker, exposure, and audio levels in context.

## Social use

For multi-user worlds, check that routes, interaction points, and gathering
spaces support the expected group size without forcing avatars into obstructed
or uncomfortable positions. Confirm platform-specific voice and interaction
assumptions in the project brief.

## Evidence

Use the [Playtest Scenarios](../03-quality/playtest-scenarios.md), record
observations without unnecessary personal data, and track each issue to an
owner and resolution.
