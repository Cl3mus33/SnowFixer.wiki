# Snow Fixer Wiki

Snow Fixer is a standalone tool for **Skyrim Special Edition** that scans your load order for
every snow-related mesh and record, duplicates the winning ones, patches them, and writes a
single output plugin pointing at the fixes — without ever touching an original asset.

## What it does, in one paragraph

Snow-related meshes across vanilla, DLC, and mod-added content carry a handful of recurring
rough edges: baked-in vertex color tinting meant for a different look, shader flags that make
them pop or vanish at a distance, collision materials that still play a dirt/grass footstep
sound under snow, and a couple of specific textures (DirtCliffsRoots, MountainSlab) that some
texture packs ship a snow-aware sibling for but nothing wires up automatically. Snow Fixer scans
your whole load order for every record whose EditorID or mesh path mentions snow, duplicates the
winning mesh for each one, applies whichever of these fixes you've enabled, and writes a small
patch plugin pointing at the results. It never touches your save, the running game, or any
original asset — everything it generates lives in its own output mod.

## Wiki contents

- **[Installation](Installation)** — download, MO2/Vortex/manual setup
- **[Getting Started](Getting-Started)** — first run walkthrough
- **[Configuration Reference](Configuration-Reference)** — every setting explained
- **[Troubleshooting](Troubleshooting)** — common problems and fixes
- **[FAQ](FAQ)**
- **[Building from Source](Building-from-Source)**
- [Changelog](https://github.com/Cl3mus33/SnowFixer/blob/master/CHANGELOG.md)

## Quick links

- [Latest release](https://github.com/Cl3mus33/SnowFixer/releases/latest)
- [Report an issue](https://github.com/Cl3mus33/SnowFixer/issues)
- [Source code](https://github.com/Cl3mus33/SnowFixer)

## Credits

Snow Fixer's native shell architecture (wxWidgets + a DNNE-bridged .NET patch backend) shares its
lineage with [AutoBlend](https://github.com/Cl3mus33/AutoBlend), itself adapted from
[AutoSeasons](https://github.com/Cl3mus33/AutoSeasons), which is built on
[PGPatcher](https://github.com/hakasapl/PGPatcher) by hakasapl. It uses
[nifly](https://github.com/ousnius/nifly)/[niflysharp](https://github.com/Aetherinox/niflysharp)
for NIF file handling, [Mutagen](https://github.com/Mutagen-Modding/Mutagen) for reading and
writing Bethesda plugin files, and [DirectXTex](https://github.com/microsoft/DirectXTex) for the
DirtCliffsRoots snow variant's texture compositing/compression.
