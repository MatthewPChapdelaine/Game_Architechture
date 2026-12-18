# Naming and Identifiers

Names should describe role and variant, not author or temporary state. IDs
remain stable after publication; use asset-registry redirects when an asset
must be renamed.

## Asset ID pattern

`<TYPE>-<ROLE>-<SIZE>[-<VARIANT>]-v<MAJOR>`

Examples:

- `MOD-FLR-4M-v1`
- `MOD-WAL-DOOR-4M-A-v1`
- `MAT-TRIM-NEUTRAL-v1`
- `PFB-ROOM-ENTRY-v1`

Use uppercase ASCII and hyphens. Do not encode dates, personal names, Unity
instance numbers, or mutable texture resolution in a stable ID.

## Folder and file conventions

- Keep Blender source and Unity-imported/export files in distinct locations.
- Match the stable ID across source file, exported mesh, prefab, and asset
  register where practical.
- Use descriptive scene names such as `SCN_World_Assembly`; do not use
  `NewScene`, `FinalFinal`, or numbered save copies.
- Put backups and experiments outside published asset folders.
- Use lowercase hyphenated names for documentation files.

## Required metadata

Record ID, display name, category, version, owner, source path, export path,
dimensions, pivot, dependencies, license/source, status, and verification date.
The [Asset Register](../04-templates/asset-register.csv) is the shared index.

## Status vocabulary

`draft` → `review` → `approved` → `deprecated`

Only approved assets may be used in a release build unless a project owner
records a temporary exception. Deprecated IDs stay in the register for
traceability and point to a replacement when available.
