# Is this claude or not i guess we will never know . Impossible to find out, .

# libgodot builds

GitHub Actions workflow that builds [LibGodot](https://docs.godotengine.org/en/stable/classes/class_godotinstance.html)
(Godot as a shared library) for Linux, Windows and macOS, in two variants:

| Variant      | Flags                                     | Use for                                                                                                  |
| ------------ | ----------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `debug`      | `target=template_debug debug_symbols=yes` | development: debugger, profiler, `--remote-debug`, runtime checks; symbols for stepping into engine code |
| `production` | `target=template_release production=yes`  | shipping: `-O3` + LTO (no LTO on MSVC, by design)                                                        |

Both expose the same GDExtension API, so host code works with either; `OS.is_debug_build()` tells them apart.

The Godot source is checked out from `godotengine/godot` at the requested tag, so this repo holds nothing
but the workflow.

## Usage

- **Manual:** Actions → _Build LibGodot_ → _Run workflow_. Enter a tag (`4.8-stable`, `4.8.1-stable`, …)
  or leave `latest`. The build outputs are attached as workflow artifacts and, with _publish_ ticked, as a
  GitHub release named after the Godot tag.
- **Automatic:** every Monday the workflow checks for a new stable Godot release and builds and publishes
  it if this repo doesn't have a release for that tag yet.

## What each zip contains

```
lib/        libgodot.linuxbsd.<target>.x86_64.so
            godot.windows.<target>.x86_64.dll (+ import .lib, D3D12 runtime DLLs)
            libgodot.macos.<target>.universal.dylib (install name @rpath/…)
            debug only: .so.debugsymbols / .pdb / .dylib.dSYM next to the library
include/    libgodot.h, gdextension_interface.h, gdextension_interface.json
GODOT_VERSION.txt, LICENSE.txt, COPYRIGHT.txt
```

Keep the debug symbol files next to the library and gdb/lldb/Visual Studio pick them up automatically.
Don't ship them with the game.

On Windows, ship the D3D12 DLLs (`D3D12Core.dll`, `d3d12SDKLayers.dll`) next to the Godot DLL if you
want the Direct3D 12 renderer.

## Notes

- **Runner cost:** macOS minutes are free on public repos but billed at a 10× multiplier on private ones.
  The macOS jobs build two architectures each, so they're the slowest (expect ~1–2 h for `production`).
- **Crash reports from players:** add `debug_symbols=yes separate_debug_symbols=yes` to the `production`
  variant's flags to get symbol files you keep private. Symbols don't change the generated code.
- **Linux ARM:** uncomment the `linux-arm64` entry in the matrix.
- **Trimming the engine:** add flags such as `build_profile=…` or `module_*_enabled=no` to
  `SCONS_FLAGS` at the top of the workflow.
- If a future Godot version changes how dependencies are installed, compare against the
  workflows in `.github/workflows/` of the Godot repo at that tag. This workflow mirrors them.
