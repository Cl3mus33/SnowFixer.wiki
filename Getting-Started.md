# Getting Started

This walks through the launcher window field by field. Settings are saved automatically to
`%APPDATA%\SnowFixer\settings.json` as soon as you close the launcher or start a run, so you only
need to set most of this up once.

## The General tab

| Field | What it's for |
|---|---|
| **Game Location** | Your Skyrim Special Edition install folder (the one containing `Data\`, not the `Data` folder itself). |
| **Output Location** | Where Snow Fixer writes its generated mod (duplicated meshes, `SnowFixer.esp`, and the run log). Point this at a dedicated mod folder — e.g. `mods\Snow Fixer Output\` in MO2. |
| **Mod Manager** | **None / Vortex** if your load order is already merged into the real Data folder, or **Mod Organizer 2** to read an MO2 instance's virtual filesystem directly. |
| **MO2 Instance Path** *(MO2 only)* | The folder containing `ModOrganizer.ini` for your instance. |
| **Landscape Vertex Colors** | Clears baked-in vertex color tinting on terrain (LAND) records: off, on every snow-classified texture, or across all terrain. Off by default. |
| **Mesh Vertex Colors** | Same idea, but for landscape-folder meshes (rocks, cliffs, icebergs, ...) rather than terrain records: off, only on the generated snow meshes (default), or on every landscape mesh including non-snow originals. |
| **Collision Material (Footstep Sounds)** | Remaps collision materials on the generated snow meshes toward their snow equivalent (currently Dirt/Grass → Snow). Off by default — it's a new capability with audible gameplay impact, so it starts opt-in. |
| **Mesh Blacklist** | Wildcard path patterns (e.g. `*\trees\*`, the one default rule) for meshes that should never be duplicated or patched. Right-click to add/remove rows. |
| **EditorID Blacklist Keywords** | Case-insensitive substrings — any record whose EditorID contains one of these is skipped entirely. Empty by default. Right-click to add/remove rows. |

## The Options tab

| Field | What it's for |
|---|---|
| **DirtCliffsRoots Snow Variant** | Generates a snow-covered version of the `dirtcliffsroots01` texture (the one Vanaheimr and similar packs ship) and applies it to the "Skirt" shape of generated DirtCliffs meshes. Off by default. See [Configuration Reference](Configuration-Reference). |
| **MountainSlab Mask Swap** | For a record whose EditorID ends in "Snow"/"SN", repoints any shape using MountainSlab01/02 to its "...Mask" sibling when one exists on disk. Off by default. |
| **Language** | GUI language: English, French, German, Spanish, Italian, or Brazilian Portuguese. |
| **Theme** | System / Light / Dark. |

## Running a patch

1. Fill in **Game Location**, **Output Location**, and (if applicable) **Mod Manager**/**MO2
   Instance Path**.
2. Enable whichever options you want under the General and Options tabs.
3. Click **Start**.
4. Watch the progress window — it shows a running log of what's being processed.
5. When it finishes, enable the generated `SnowFixer.esp` in your mod manager's plugin list,
   alongside the output mod itself.

## After the run

The output folder contains:
- `meshes\` — every duplicated, patched snow mesh, at the same relative path as the original it
  was duplicated from. This folder is wiped and fully regenerated on every run.
- Any generated DirtCliffsRoots snow variant textures, if that option was enabled.
- `SnowFixer.esp`, pointing your load order at the duplicated meshes.
- `SnowFixer-log.txt`, a plain-text summary of the run (counts + any warnings, including meshes
  or records that were skipped and why).

**Re-running**: because `meshes\` is wiped and rebuilt from scratch every run, just re-run Snow
Fixer after any modlist change that could affect snow textures/meshes — there's no stale state to
worry about.
