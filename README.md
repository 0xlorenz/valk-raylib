# valk-raylib

Complete [raylib](https://www.raylib.com) 6.0 C bindings for [Valk](https://valk-lang.dev) — direct C-layout structs, slice-safe FFI, 2D/3D graphics, input, cameras, shaders, audio, and zero-copy helpers.

**[Documentation](https://0xlorenz.github.io/valk-raylib/) · [2D, Input & 3D](https://0xlorenz.github.io/valk-raylib/game-loop.html) · [C-to-Valk Mapping](https://0xlorenz.github.io/valk-raylib/bindings.html) · [API Reference](docs/api.md)**

![valk-raylib 3D scene preview](site/images/preview-hero.png)

## Platform Setup & Install

Requires **Valk 0.12.0+** and native **libraylib 6.0** (pre-built archives are on the [raylib 6.0 release](https://github.com/raysan5/raylib/releases/tag/6.0)):

| Platform | Install native `libraylib` |
| :--- | :--- |
| Ubuntu / Debian | `sudo apt install libraylib-dev` *(or extract `raylib-6.0_linux_amd64.tar.gz` if distro < 6.0)* |
| Arch Linux | `sudo pacman -S raylib` |
| macOS | `brew install raylib` |
| Windows | `vcpkg install raylib` *(or link `raylibdll.lib` via `-L` and keep `raylib.dll` beside the binary)* |

Add the Valk package:

```sh
vman install github.com/0xlorenz/valk-raylib
```

If `libraylib` lives outside default linker paths, pass `-L` when building and set `LD_LIBRARY_PATH` (`DYLD_LIBRARY_PATH` on macOS):

```sh
valk build . -L ~/raylib-6.0_linux_amd64/lib -o game
LD_LIBRARY_PATH=~/raylib-6.0_linux_amd64/lib ./game
```

## First Window

```rust
use raylib

fn main() {
    raylib.set_config_flags(raylib.FLAG_MSAA_4X_HINT | raylib.FLAG_WINDOW_RESIZABLE)
    raylib.init_window(800, 450, "valk-raylib")
    defer raylib.close_window()
    raylib.set_target_fps(60)

    while !raylib.window_should_close() {
        raylib.begin_drawing()
        raylib.clear_background(raylib.RAYWHITE)
        raylib.draw_text("Hello from Valk + raylib!", 24, 24, 24, raylib.DARKGRAY)
        raylib.draw_fps(24, 60)
        raylib.end_drawing()
    }
}
```

Prefer automatic `end_*` calls? Use scoped zero-allocation helpers like `raylib.drawing(fn() { ... })`, `mode_2d`, `mode_3d`, `texture_mode`, and `shader_mode`.

## How `raylib.h` Maps to Valk

| `raylib.h` (C) | `valk-raylib` (Valk) | Rule |
| :--- | :--- | :--- |
| `InitWindow(...)`, `BeginMode3D(cam)` | `raylib.init_window(...)`, `raylib.begin_mode_3d(cam)` | All C functions map to `snake_case` |
| `Vector3`, `Camera3D`, `Texture2D`, `RAYWHITE` | `raylib.Vector3{ y: 1 }`, `Color.from_hex_rgb(0x7aa2f7)` | C ABI layout, `snake_case` fields, color & math helpers |
| `KEY_W`, `CAMERA_ORBITAL`, `FLAG_MSAA_4X_HINT` | `.w`, `.orbital`, `raylib.FLAG_MSAA_4X_HINT` | Enums drop prefixes; bitmask flags keep C names |
| `const Vector2 *pts, int count` / `const char *` | `local &[Vector2]` / `String` | Length-checked slices & native Valk strings |
| `ImageFlipVertical(&img)`, `UnloadTexture(t)` | `img.flip_vertical()`, `t.unload()`, `defer raylib.close_window()` | Pointer mutators become methods; idempotent `.unload()` |

See **[C-to-Valk Mapping & Helpers](https://0xlorenz.github.io/valk-raylib/bindings.html)** for zero-copy `*_in` / `*_into` helpers, dynamic VBO updates, stack-buffered shader uniforms, and unbound C surfaces.

## Development

```sh
make test          # Run headless test suite (no display required)
make test-window   # Also run GPU / hidden-window tests
make lint          # Lint src/
make example       # Build and run the 3D demo
make generate      # Regenerate bindings from tools/raylib_api.json
make docs          # Regenerate docs/api.md and docs/api-full.md
make site-images   # Regenerate headless CPU PNG illustrations
make site-serve    # Preview docs locally at http://localhost:8000
```

Pass `RAYLIB_LIB=~/raylib-6.0_linux_amd64/lib` to any `make` target if raylib is not in a default linker path.

## License

[MIT](LICENSE). raylib is by Ramon Santamaria and contributors, under the zlib license.
