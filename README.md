# Modular World-Building Library

This repository is the documentation source of truth for a repeatable, VR-scale
world-building system. It turns the [Architectural Design SOP](architectural_design_sop_standardization_modular_world_building.md)
into standards, production workflows, quality gates, and reusable templates.

## Start here

1. Read the [System Charter](docs/00-governance/system-charter.md) for scope and
   operating rules.
2. Read the [Grid and Scale Standard](docs/01-standards/grid-and-scale.md) and
   [Modular Kit Catalog](docs/01-standards/modular-kit-catalog.md) before
   creating assets.
3. Use the [Blender Workflow](docs/02-workflows/blender-modeling-and-export.md)
   and [Unity Workflow](docs/02-workflows/unity-assembly-and-prefabs.md) to
   produce and assemble the kit.
4. Run the [Validation Matrix](docs/03-quality/validation-matrix.md) and
   [Review Checklists](docs/03-quality/review-checklists.md) before release.
5. Copy the relevant files from [Templates](docs/04-templates/) for each world,
   asset, decision, review, and release.
6. Consult the [Documentation QA Report](docs/03-quality/documentation-qa.md)
   and [Linked Bibliography](docs/05-references/bibliography.md) for evidence
   coverage and known validation limits.

## Library map

| Area | Purpose |
| --- | --- |
| [00 — Governance](docs/00-governance/) | Scope, shared principles, and change control |
| [01 — Standards](docs/01-standards/) | Normative dimensions, IDs, materials, collision, and performance |
| [02 — Workflows](docs/02-workflows/) | Repeatable modeling, assembly, layout, comfort, and release procedures |
| [03 — Quality](docs/03-quality/) | Verification matrix, reviews, budgets, and playtest scenarios |
| [04 — Templates](docs/04-templates/) | Copy-ready records and project starter documents |
| [05 — References](docs/05-references/bibliography.md) | Linked sources and claim-to-evidence map |

## System boundary

This repository defines a production system; it does not contain a Unity project,
Blender source assets, or a VRChat world build. Engine- and project-specific
settings are recorded in each project's brief and asset register rather than
assumed here. See [System Charter](docs/00-governance/system-charter.md).

## Source of truth

The Markdown files are authoritative and should be reviewed in version control.
The supplied PDF preserves the original SOP as an archival snapshot. The
revised Markdown is authoritative; regenerate the PDF from the approved text
before distributing an updated SOP. Changes to shared standards follow
[Change Control](docs/00-governance/change-control.md).
