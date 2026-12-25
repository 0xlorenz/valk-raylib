# valk-raylib

Complete [raylib](https://www.raylib.com) 6.0 bindings for [Valk](https://valk-lang.dev) — 2D/3D graphics, input, cameras, textures, shaders, audio, math, and safe zero-copy helpers.

**[Documentation](https://0xlorenz.github.io/valk-raylib/) · [Step-by-Step Guide](https://0xlorenz.github.io/valk-raylib/tutorial.html) · [Examples](https://0xlorenz.github.io/valk-raylib/gallery.html) · [API Reference](docs/api.md)**

![valk-raylib 3D scene preview](site/images/preview-hero.png)

## Requirements

- **Valk** `0.12.0` or newer
- **raylib 6.0** installed on the system (pre-built libraries are available on the [raylib 6.0 release](https://github.com/raysan5/raylib/releases/tag/6.0)):

| Platform | Install |
| :--- | :--- |
| Arch Linux | `pacman -S raylib` |
| macOS | `brew install raylib` |
| Windows | Link against `raylibdll.lib` (`-L <dir>`) and keep `raylib.dll` next to the binary |
| Other Linux | Extract `raylib-6.0_linux_amd64.tar.gz` and pass `-L <dir>/lib` + `LD_LIBRARY_PATH` |

## Install

```sh
vman install github.com/0xlorenz/valk-raylib
```

## Quick start

```rust
use raylib

fn main() {
    raylib.init_window(800, 450, "Hello")
    defer raylib.close_window()
    raylib.set_target_fps(60)

    let camera = raylib.Camera3D{
        position: .{ x: 4, y: 4, z: 4 }
        up: .{ y: 1 }
        fovy: 45
    }
    while !raylib.window_should_close() {
        camera.update(.orbital)
        raylib.drawing(fn() {
            raylib.clear_background(raylib.RAYWHITE)
            raylib.mode_3d(camera, fn() {
                raylib.draw_cube(.{ y: 0.5 }, 1, 1, 1, raylib.RED)
                raylib.draw_grid(10, 1)
            })
            raylib.draw_text("Hello from Valk", 10, 10, 20, raylib.DARKGRAY)
        })
    }
}
```

When raylib is not installed in a default system library path, pass `-L` when building and `LD_LIBRARY_PATH` when running:

```sh
valk build . -L ~/raylib-6.0_linux_amd64/lib -o game
LD_LIBRARY_PATH=~/raylib-6.0_linux_amd64/lib ./game
```

New to `valk-raylib`? Follow the **[Step-by-Step Guide](https://0xlorenz.github.io/valk-raylib/tutorial.html)** or browse the **[Examples](https://0xlorenz.github.io/valk-raylib/gallery.html)**.

## Highlights

- **Full raylib 6.0 coverage** — Every window, input, 2D/3D drawing, texture, font, model, animation, shader, and audio function mapped cleanly to snake_case Valk APIs with safe `String` and slice views (`local &[T]`).
- **Scoped rendering & safe lifecycles** — Zero-allocation draw blocks (`drawing`, `mode_2d`, `mode_3d`, `texture_mode`, `shader_mode`, `blend_mode`, `scissor_mode`) plus `.is_valid` and idempotent `.unload()` on GPU/CPU resources and owned handles (`FontGlyphs`, `ModelAnimations`, `MaterialList`).
- **Complete math, easing & 3D splines** — Operators and methods on `Vector2`, `Vector3`, `Quaternion`, `Matrix`, `Transform`, `Rectangle`, `BoundingBox`, `Ray`, `Color`, 28 easing curves, and 3D Bezier / Catmull-Rom splines.
- **Ergonomic cameras & picking** — `Camera2D` (`screen_to_world`, `visible_bounds`, `zoom_at`, `follow`) and `Camera3D` (`matrix`, `projection_matrix`, `move_*`, `yaw`/`pitch`/`roll`, `screen_to_world_ray`).
- **Procedural meshes & GPU buffer updates** — Build meshes with `MeshBuilder` or directly from slices via `mesh_from_slices`, and update VBOs in place (`update_vertices`, `update_colors`, `update_indices`).
- **Zero-copy & buffer-reusing hot paths** — `load_image_colors_in`, `export_image_to_memory_into`, `update_texture_rec`, `load_wave_samples_in`, `shader.set_colors` (stack fast path), and `FilePathList.read_into`.

<details>
<summary><strong>How the API maps &amp; high-performance helpers</strong></summary>

### API conventions

- **Functions:** snake_case raylib names (`InitWindow` &rarr; `raylib.init_window`, `BeginMode3D` &rarr; `raylib.begin_mode_3d`).
- **Structs:** same names and C layout with snake_case fields and defaults (`raylib.Vector3{ y: 1 }`), including aliases (`Camera`, `Texture2D`, `RenderTexture2D`, `Quaternion`).
- **Enums &amp; flags:** enum prefixes are dropped (`raylib.is_key_down(.w)`, `camera.update(.orbital)`); bitmask flags keep their C names (`raylib.FLAG_MSAA_4X_HINT | raylib.FLAG_VSYNC_HINT`).
- **In-place mutators:** pointer-taking raylib functions become methods (`image.flip_vertical()`, `camera.update(.first_person)`, `mesh.upload(false)`, `material.set_texture(...)`).
- **Slices &amp; strings:** C pointer+count pairs accept any `local &[T]` view (`draw_line_strip(points, raylib.RED)`) with 32-bit length checks; text parameters take Valk `String`.

### Ergonomic vs. zero-copy helpers

| Area | Ergonomic API | Zero-Copy / Buffer-Reusing API |
| :--- | :--- | :--- |
| Image pixels &amp; palettes | `load_image_colors(img)`, `load_image_palette(img, max)` | `load_image_colors_in(img, out)`, `load_image_palette_in(img, out)` |
| Image export | `export_image_to_memory(img, ".png")` | `export_image_to_memory_into(img, ".png", bb)`, `export_image_to_memory_in(img, ".png", slice)` |
| Texture uploads | `update_texture(tex, pixels)` | `update_texture_rec(tex, rec, pixels)`, `update_texture_bytes`, `update_texture_rec_bytes` |
| Meshes | `MeshBuilder` (`reserve`, `vertex`, `quad`, `build`) | `mesh_from_slices(...)`, `mesh.update_vertices` / `update_colors` / `update_indices` |
| Audio | `load_wave_samples(wave)` | `load_wave_samples_in(wave, out)`, `update_audio_stream_f32` / `i16` / `bytes` |
| Shaders | `shader.set_float`, `set_vec3`, `set_color`, `set_texture` | `shader.set_floats`, `set_vec4s`, `set_colors` (stack-buffered up to 32 colors) |
| Data &amp; lists | `compress_data`, `load_file_data`, `files.to_array()` | `compress_data_into`, `load_file_data_into`, `files.read_into(out)` |

### Not bound

- C callbacks (`SetTraceLogCallback`, file/audio callbacks) and varargs (`TraceLog`, `TextFormat`) — use `raylib.set_trace_log_level(.warning)` and Valk string formatting.
- raylib `Text*` / `LoadUTF8` helpers (covered by Valk `String`) and raw `extern` bindings in `src/extern.valk` (kept package-private for safety).

</details>

## Run the included example

```sh
make example
```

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
