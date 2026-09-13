# Troubleshooting

## A mesh/record I expected to be touched wasn't

Check, in order:
1. **Is the mesh or record blacklisted?** See `MeshBlacklist`/`EditorIdBlacklistKeywords` in
   [Configuration Reference](Configuration-Reference) — tree debris meshes under `*\trees\*` are
   excluded by default.
2. **Does its EditorID or mesh path actually mention snow?** Snow Fixer only picks up records
   whose EditorID or model path contains "snow" (case-insensitive) — a record that's visually
   snow-covered but doesn't follow that naming convention won't be detected.
3. Check `SnowFixer-log.txt` in the output folder for warnings about that specific mesh/record.

## DirtCliffsRoots Snow Variant isn't generating anything

- The feature only does anything if `landscape\dirtcliffs\dirtcliffsroots01` (the texture
  Vanaheimr and similar packs ship) is actually present somewhere in your load order — if it
  isn't, there's nothing to generate a snow variant from.
- It only ever applies to the "Skirt" shape of a generated DirtCliffs mesh. If a DirtCliffs-family
  mesh in your load order doesn't carry a shape named exactly "Skirt", check
  `SnowFixer-log.txt` for a note about it being left as-is.

## MountainSlab Mask Swap isn't swapping anything

- The record's EditorID must end in "Snow" or "SN" (case-insensitive) — this is the naming
  convention some texture packs use for their own snow-variant records. A record that's visually
  snow-covered but doesn't follow that convention won't match.
- A "...Mask" sibling of the `mountainslab01`/`mountainslab02` texture must actually exist on
  disk next to it. Snow Fixer never invents a mask texture a pack doesn't ship — check
  `SnowFixer-log.txt` for a note naming the shape and the mask path it looked for.

## NifSkope shows a dimmed, disconnected block in a generated mesh

This was a real bug in versions before **1.0.0**: cloning a shape's shared texture set (for the
DirtCliffs and MountainSlab features above) could leave the original texture set block behind in
the saved mesh, unreferenced by anything. It's fixed as of 1.0.0 — update, then re-run Snow Fixer
to regenerate a clean output (the `meshes\` folder is fully wiped and rebuilt on every run, so no
manual cleanup of old files is needed).

## MO2 setup: Snow Fixer can't find my mods / instance

- **MO2 Instance Path** should be the folder MO2 itself calls "the instance" — the one containing
  `ModOrganizer.ini`.
- Make sure you're launching `SnowFixer.exe` from a mod folder MO2 actually knows about (see
  [Installation](Installation)) — a plain unregistered folder under `mods\` won't participate in
  MO2's virtual filesystem merge.

## Collision material / footstep sounds didn't change

**Collision Material (Footstep Sounds)** is off by default and only remaps Dirt/Grass → Snow on
the generated snow meshes themselves (`SnowOnly`) — there's no "All" mode, and unrelated
collision chunks in the same mesh are always left untouched.

## Still stuck?

Open an issue with your `SnowFixer-log.txt` attached:
[github.com/Cl3mus33/SnowFixer/issues](https://github.com/Cl3mus33/SnowFixer/issues).
