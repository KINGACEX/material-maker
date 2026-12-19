# BTV procedural material production pipeline

This document defines how the Material Maker fork can support Beyond the Veil: The Last Watch (BTV). Material Maker remains a standalone desktop authoring tool; BTV consumes exported texture assets and does not embed the editor.

## Goals

- Produce original, reusable PBR materials for BTV environments and props.
- Keep the asset workflow practical for Android-first development and later PC quality tiers.
- Preserve editable Material Maker graph files alongside approved exports.
- Make every exported material traceable, reviewable, and testable in Godot.

## Supported material channels

Material Maker's documented PBR workflow supports Albedo, Metallic, Roughness, Emission, Normal, and Depth. Export only the channels a material actually needs. Do not create empty maps merely to fill a template.

| Channel | BTV use | Required when |
| --- | --- | --- |
| Albedo | Surface base colour | Every material |
| Normal | Fine surface lighting detail | Surface relief materially affects appearance |
| Roughness | Gloss / matte response | Every material |
| Metallic | Metalness response | Every material; use zero for non-metals |
| Emission | Self-illuminated surfaces | Only for emissive assets |
| Depth / Height | Parallax or displacement workflows | Only when the target shader and platform budget support it |

Ambient occlusion is optional and must be sourced from a validated workflow; it is not assumed to be a mandatory Material Maker export channel.

## Naming convention

Use:

`BTV_<CATEGORY>_<MATERIAL>_<VARIANT>_<RESOLUTION>_<CHANNEL>.<ext>`

Examples:

- `BTV_ENV_Rock_Granite_A_1K_Albedo.png`
- `BTV_ENV_Rock_Granite_A_1K_Normal.png`
- `BTV_ENV_Metal_RustedSteel_A_1K_Roughness.png`
- `BTV_PROP_Wood_Oak_B_2K_Albedo.png`

Use stable material IDs in the Godot resource metadata and keep the editable `.mmg` graph with the material source folder.

## Resolution and platform tiers

| Tier | Target | Default resolution | Guidance |
| --- | --- | --- | --- |
| Mobile baseline | Android devices with limited memory | 512 px | Repeating surfaces, distant props, small surfaces |
| Mobile standard | Android close / medium surfaces | 1K | Default production tier |
| PC standard | PC medium / close surfaces | 2K | Use when visual benefit is measurable |
| Hero / cinematic | PC close-up assets only | 4K selectively | Avoid as a default; profile memory and bandwidth |

Use power-of-two dimensions unless a specific atlas or platform requirement justifies otherwise. Prefer tiling materials and trim sheets for large environments. Do not ship 4K maps to Android by default.

## Suggested library taxonomy

- Environment: rock, soil, sand, concrete, brick, plaster, asphalt, snow.
- Nature: bark, leaf litter, moss, grass, stone, mud.
- Architecture: timber, roofing, masonry, painted surfaces.
- Industrial: steel, iron, rust, painted metal, machinery surfaces.
- Interior: wood, fabric, ceramic, tile, glass.
- Story-specific: ancient structures, damaged surfaces, Veil-corrupted surfaces, faction-specific finishes.

Story-specific materials must remain original BTV art direction and must not rely on copied game textures.

## Authoring workflow

1. Create a new graph from the appropriate Material Maker material/export node template.
2. Name and save the editable graph before authoring.
3. Build the surface from procedural generators, transforms, filters, and combinations.
4. Keep tiling behaviour intentional; inspect seams on all four edges.
5. Set physically plausible channel values. Non-metal materials should not receive arbitrary metallic values.
6. Preview under neutral lighting and at grazing angles.
7. Export only the channels used by the target Godot material.
8. Import into a dedicated Godot test scene before approval.
9. Compare the Android baseline and PC tier under the same lighting conditions.
10. Record source graph, export settings, Godot shader/resource, reviewer, and validation status.

## Quality-control gates

A material is not approved until it passes:

- **Integrity:** files open, dimensions are correct, no unexpected alpha channel, no corrupt exports.
- **Consistency:** channel dimensions match; normal map format and import settings are correct.
- **Visual:** no visible tiling seams, obvious repetition, stretching, unintended colour shifts, or excessive noise.
- **PBR:** roughness and metallic response are coherent under neutral and directional lighting.
- **Performance:** Android memory and frame-time cost are acceptable; mipmaps and platform compression are configured.
- **Provenance:** editable source graph and license/provenance notes are retained.
- **Integration:** Godot test scene renders correctly on Android and desktop export targets.

## Recommended repository layout

```text
BTV_Art/
  Materials/
    Environment/
    Nature/
    Architecture/
    Industrial/
    Interior/
    StorySpecific/
  SourceGraphs/
  GodotPreviews/
  Validation/
    material_manifest.csv
    review_checklist.md
```

Keep large binary exports out of the Material Maker source repository. Store approved game assets in the BTV asset repository or an explicitly configured Git LFS workflow.

## First production batch

Start with a small representative set before scaling the library:

1. Granite rock
2. Weathered limestone
3. Packed earth
4. Mud
5. Mossy stone
6. Rough timber
7. Aged brick
8. Concrete
9. Painted steel
10. Rusted steel
11. Worn fabric
12. Ceramic tile

This batch tests the full range of surface response without creating a large unvalidated asset backlog.

## Current implementation status

This branch adds the BTV pipeline specification only. It does not yet contain newly authored `.mmg` graphs, exported textures, or Godot import resources. Those assets must be created and visually validated in Material Maker and the BTV project before being labelled production-ready.
