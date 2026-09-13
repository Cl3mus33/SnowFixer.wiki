# FAQ

### Does Snow Fixer modify my existing mods or save games?

No. It only reads your installed mods/plugins and your game's own files, and writes everything it
generates into its own dedicated output mod/plugin. Nothing else is touched.

### Do I need to run this every time I change my modlist?

Only if you add/remove/reorder mods that affect snow-related meshes, records, or the textures the
DirtCliffs/MountainSlab features depend on. Since Snow Fixer resolves everything from your
*current* load order at run time, and its `meshes\` output is fully wiped and rebuilt on every
run, re-running it after a modlist change is the safe default whenever you're unsure.

### Why does Snow Fixer duplicate meshes instead of patching them in place?

So the original assets are never touched. A record that matches gets its winning mesh duplicated
into Snow Fixer's own output folder, patched there, and pointed at via `SnowFixer.esp` — the
mod(s) that actually ship the original mesh are left completely untouched, and removing Snow
Fixer's output plugin/mod fully reverts everything.

### What's the "Snow"/"SN" naming convention the MountainSlab feature relies on?

Some texture packs ship their own hand-authored snow variant of a record under an EditorID that
ends in "Snow" or "SN" (e.g. `MountainTrimSlab_HeavySN`), separate from the plain non-snow
record. The MountainSlab Mask Swap feature detects that suffix specifically — it's not a general
"anything that looks snowy" heuristic.

### Does the DirtCliffsRoots Snow Variant work with any texture pack?

It's built around one specific texture: `landscape\dirtcliffs\dirtcliffsroots01`, as shipped by
Vanaheimr and similar packs. It detects whether that texture (and the mesh's shader setup) uses
the Vanilla, Complex Material, or True PBR convention and generates a matching snow variant
accordingly — but if that exact texture isn't present in your load order, the feature has nothing
to act on.

### Does Snow Fixer affect performance?

Not by adding overhead — it produces static content (duplicated/patched meshes, generated
textures, and a plugin), no scripts, no runtime logic.

### Can I use this alongside AutoSeasons, AutoBlend, PGPatcher, or DynDOLOD?

Yes. Snow Fixer generates new meshes/records that those other tools can then process like any
other content in your load order — run Snow Fixer first in your patching pipeline so the tools
that come after it can see and patch what it generates too. See the pipeline order note on the
mod's Nexus page for the recommended order.

### Where do I report bugs or request features?

[GitHub Issues](https://github.com/Cl3mus33/SnowFixer/issues).
