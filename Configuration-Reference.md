# Configuration Reference

Snow Fixer's full configuration lives in `%APPDATA%\SnowFixer\settings.json`. Every field has a
matching control in the launcher (see [Getting Started](Getting-Started)). This page documents
each one.

## Core paths

| JSON key | Type | Description |
|---|---|---|
| `GameLocation` | string | Skyrim SE install folder (containing `Data\`). |
| `OutputLocation` | string | Folder Snow Fixer writes its generated mod into. |
| `ModManager` | int | `0` = None/Vortex, `1` = Mod Organizer 2. |
| `Mo2InstancePath` | string | MO2 instance root (containing `ModOrganizer.ini`). |
| `Mo2ProfileName` | string | MO2 profile name, default `"Default"`. |

## Vertex colors and collision

| JSON key | Type | Description |
|---|---|---|
| `LandscapeVertexColorMode` | int | `0` = None (default), `1` = All, `2` = SnowOnly. Clears baked-in vertex color tinting on terrain (LAND) records. |
| `MeshVertexColorMode` | int | `0` = None, `1` = SnowOnly (default), `2` = All. Clears baked-in vertex color tinting on landscape-folder meshes (rocks, cliffs, icebergs, ...), including DLC variants. Entirely separate from `LandscapeVertexColorMode` — one clears terrain records, the other clears mesh geometry. |
| `CollisionMaterialMode` | int | `0` = None (default), `1` = SnowOnly. Remaps collision materials on the generated snow meshes toward their snow equivalent (currently just Dirt/Grass → Snow) so footstep sounds match the snowy visual. Works per collision chunk, so unrelated materials in the same mesh are left alone. There's no "All" option — duplicating a non-snow mesh purely to fix its collision material wasn't judged worth the extra mesh. |

## Exclusion rules

| JSON key | Type | Description |
|---|---|---|
| `MeshBlacklist` | array of wildcard strings | Meshes matching any pattern here are never duplicated or patched. Default: `*\trees\*` (tree debris meshes living under the same `Landscape\Trees\` folder as real Tree records, which are already excluded by record type). |
| `EditorIdBlacklistKeywords` | array of strings | Case-insensitive substrings; a record whose EditorID contains one is skipped entirely. Empty by default. |

## DirtCliffsRoots snow variant

| JSON key | Type | Description |
|---|---|---|
| `GenerateDirtCliffsSnowVariant` | bool | Off by default. When on, generates a snow-covered version of `landscape\dirtcliffs\dirtcliffsroots01` — the texture Vanaheimr and similar packs ship — by compositing the RGB of the game's own `landscape\snow01` with a hand-painted alpha mask that keeps only the "dirt" band's shape, so the roots and the unrelated bottom band of the source texture stay exactly as transparent as they are in the original. Detects Vanilla / Complex Material / True PBR conventions automatically (correct compression format, plus a matching PBRNifPatcher JSON when needed) and applies the result to exactly the "Skirt" shape of the generated DirtCliffs meshes — every other shape in the same mesh (roots, the cliff rock geometry itself) keeps whatever texture it already had. This is a one-specific-texture-pair feature, not a general "snowify any texture" engine — it only ever does anything if the DirtCliffsRoots texture is actually present in your load order. |

## MountainSlab Mask Swap

| JSON key | Type | Description |
|---|---|---|
| `SwapMountainSlabMask` | bool | Off by default. When on, for any record whose EditorID ends in "Snow" or "SN" (case-insensitive — a naming convention some texture packs use for their own hand-authored snow variant of a record), every shape in that mesh using the plain `mountainslab01`/`mountainslab02` diffuse gets repointed to its "...Mask" sibling in the same folder, when that sibling actually exists on disk. Like the DirtCliffs feature above, this is one specific, hardcoded texture pair rather than a general engine — it never invents a path a texture pack doesn't ship. |

## Localization / UI

| JSON key | Type | Description |
|---|---|---|
| `UiLanguage` | string | `en`, `fr`, `es`, `de`, `it`, or `pt-BR`. |
| `UiTheme` | string | `system`, `light`, or `dark`. |

## Editing settings.json by hand

You can edit `%APPDATA%\SnowFixer\settings.json` directly with any text editor while Snow Fixer
isn't running; the launcher reloads it on next start. Mainly useful for scripting/CI setups or
for copying a known-good configuration between machines.
