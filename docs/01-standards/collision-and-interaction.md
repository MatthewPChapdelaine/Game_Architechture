# Collision and Interaction Standard

## Static architecture

Use simple box colliders for walls, floors, pillars, and other regular kit
pieces. A mesh collider is an exception, not the default: record why primitive
colliders cannot represent the required shape and test its runtime cost and
player behavior.
Unity notes that mesh colliders can match complex geometry, while primitives
can be more efficient and stable for moving or dynamic objects; see the
[Unity collider reference](../05-references/bibliography.md#unity-manual-mesh-collider).

For door and window modules, use a small set of boxes around the opening rather
than a single collider that fills the opening. Collider geometry must match the
visible blocking surface closely enough to avoid invisible catches or gaps.

## Stairs and slopes

Visual stair treads and traversal collision may differ. If a ramp collider is
used, verify it is continuous, does not protrude through the visible shell, and
works for the intended avatars and locomotion. Record slope, rise, run, landing,
and any SDK-specific behavior in the asset or world record.

## Interaction

Each interactive object needs a documented trigger/interaction volume, feedback
state, reset behavior, ownership/authority behavior if multiplayer state is
involved, and a test case. Collision and interaction volumes must not block
accessible paths unexpectedly.

## Verification

Test from both sides of doors and wall joins, at corners, on stairs, near
railings, and while moving at normal player speed. Check for snagging, tunneling,
unexpected fall-through, and unreachable interactive surfaces.
