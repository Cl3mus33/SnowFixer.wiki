# Building from Source

Snow Fixer has two native tools sharing one patch engine:

- **`src/SnowFixer.Core`** (C#, .NET 9) — all scanning/patching logic, built on
  [Mutagen](https://github.com/Mutagen-Modding/Mutagen) and
  [niflysharp](https://github.com/Aetherinox/niflysharp).
- **`native/SnowFixer`** — the wxWidgets GUI shell (CMake + vcpkg + wxWidgets), calling into
  `SnowFixer.Core` through a [DNNE](https://github.com/dotnet/dnne)-exported
  `src/SnowFixer.NativeExport` assembly.
- **`native/SnowFixerTexTools`** — a small native library on top of
  [DirectXTex](https://github.com/microsoft/DirectXTex) that composites and recompresses the
  DirtCliffsRoots snow variant texture (GPU-accelerated with a CPU fallback).

## Requirements

- Windows, Visual Studio 2022 (MSVC toolchain) or the standalone Build Tools
- [vcpkg](https://github.com/microsoft/vcpkg) (manifest mode — dependencies pull automatically)
- .NET 9 SDK (for the Mutagen/niflysharp-based patch backend)
- CMake 3.31+, Ninja

## Build

```bash
git clone https://github.com/Cl3mus33/SnowFixer.git
cd SnowFixer/native
cmake -B buildRelease -S . -G Ninja -DCMAKE_TOOLCHAIN_FILE=<path-to-vcpkg>/scripts/buildsystems/vcpkg.cmake -DCMAKE_BUILD_TYPE=Release
cmake --build buildRelease --config Release
```

`src/SnowFixer.Core` and `src/SnowFixer.NativeExport` are built and published automatically as
part of this same CMake build (via DNNE) — no separate `dotnet build` step is needed. The built
executable and its runtime dependencies (`SnowFixer_dotnetlib/`, a self-contained .NET runtime)
end up in `native/buildRelease/bin/`.

**Deploying as an MO2 tool from a dev build**: the executable must be copied into a mod folder
MO2 already knows about — a plain, unregistered folder under `mods/` won't participate in MO2's
virtual filesystem merge, which `SnowFixer_dotnetlib` resolution depends on.

### If you see `CS0579` duplicate-AssemblyInfo build errors

This usually means `src/SnowFixer.Core/obj|bin` and/or `src/SnowFixer.NativeExport/obj|bin` still
have stale build artifacts from a different build context. Run `dotnet build-server shutdown`,
delete those `obj`/`bin` folders, and rebuild.

### If the final link step fails with `LNK2019: unresolved external symbol`

The DNNE-generated native export shim (`SnowFixer.NativeExportNE.lib`/`.dll`) can sometimes go
stale relative to a freshly-regenerated header. Delete
`native/buildRelease/SnowFixer.NativeExport` entirely and rebuild — this occasionally needs two
consecutive `cmake --build` invocations in a row to fully regenerate.

## Project layout

```
SnowFixer/
├─ src/
│  ├─ SnowFixer.Core/          # patch engine — scanning, NIF editing, plugin generation
│  └─ SnowFixer.NativeExport/  # DNNE-exported bridge for the native shell
├─ native/
│  ├─ SnowFixer/                # wxWidgets GUI (C++)
│  └─ SnowFixerTexTools/        # DirectXTex wrapper for in-process texture generation
└─ README.md
```

## Contributing

Issues and pull requests are welcome at
[github.com/Cl3mus33/SnowFixer](https://github.com/Cl3mus33/SnowFixer). If you're adding a new
detection rule, setting, or shader-flag behavior, please include how you verified it against a
real mod/texture pack — this project leans heavily on empirical verification against real
modlists rather than assumptions, and PRs describing that verification are much easier to review.

## License

GPLv3 — see [LICENSE](https://github.com/Cl3mus33/SnowFixer/blob/master/LICENSE). `native/`
shares its architecture with AutoBlend/AutoSeasons, themselves derived from PGPatcher, all
GPLv3-licensed.
