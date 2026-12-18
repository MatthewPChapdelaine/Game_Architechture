# Materials and Atlas Standard

## Material strategy

Prefer a small, intentional set of shared materials for repeating architecture.
A shared trim sheet can reduce material variety and support batching, but actual
draw calls depend on render pipeline, shader, lighting, transparency, mesh
compatibility, and Unity settings. Profile the assembled scene.

## Atlas contract

For each atlas, record dimensions, color space, channel packing, tile/strip
layout, padding, mip behavior, texture compression, and intended shader.
Use non-overlapping UV islands inside assigned regions and leave enough padding
to avoid bleeding at the target mip levels.

The project brief chooses atlas resolution based on target platforms and visible
texel density. Do not treat 2K or 4K as a universal requirement.

## Surface rules

- Keep architectural surfaces opaque unless transparency has a reviewed need.
- Use consistent texel density within a visible material family.
- Preserve a clean UV set for lightmapping when baked lighting is used.
- Avoid unique materials for per-object color changes if a shared property or
  atlas variant can meet the need without harming readability.
- Document emissive surfaces and ensure they do not obscure interaction cues.

## Unity checks

Verify shader compatibility with the declared render pipeline and VRChat SDK
target. Confirm texture import settings, normal map interpretation, compression,
material count per prefab, and visual appearance at intended viewing distance.

## Acceptance evidence

Register atlas/source paths and capture a material test scene containing close,
medium, and distant views. Check UV seams, mip bleed, compression artifacts,
lighting response, and readability in headset when available.
