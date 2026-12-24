# valk-raylib

[raylib](https://www.raylib.com) for [Valk](https://valk-lang.dev): windows, input, 2D and 3D
drawing, textures, fonts, models, shaders and audio.

The whole raylib 6.0 API is bound, plus safe ergonomic and zero-copy / buffer-reusing helpers
for math, meshes, shaders, materials, in-memory assets, textures, audio and directory lists.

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
        raylib.begin_drawing()
        raylib.clear_background(raylib.RAYWHITE)
        raylib.begin_mode_3d(camera)
        raylib.draw_cube(.{ y: 0.5 }, 1, 1, 1, raylib.RED)
        raylib.draw_grid(10, 1)
        raylib.end_mode_3d()
        raylib.draw_text("Hello from Valk", 10, 10, 20, raylib.DARKGRAY)
        raylib.end_drawing()
    }
}
```

## Requirements

Valk 0.12.0 or newer.

raylib 6.0 on the system. Every raylib release on
[GitHub](https://github.com/raysan5/raylib/releases/tag/6.0) has the library for each
platform; package managers have it too:

| system | install |
| --- | --- |
| Arch | `pacman -S raylib` |
| macOS | `brew install raylib` |
| Windows | `raylib.dll` next to the program, and `raylibdll.lib` to link against |
| other Linux | `raylib-6.0_linux_amd64.tar.gz` from the release |

When raylib is not installed where the linker looks, point the build at its `lib`
directory, and the program at the shared library when it runs:

```sh
valk build . -L ~/raylib-6.0_linux_amd64/lib -o game
LD_LIBRARY_PATH=~/raylib-6.0_linux_amd64/lib ./game
```

On Windows the package links `raylib.dll` through `raylibdll.lib`; both are in
`raylib-6.0_win64_msvc16.zip`. Build with `-L` pointing at the directory with
`raylibdll.lib`, and keep `raylib.dll` next to the program.

## Install

```
vman install github.com/0xlorenz/valk-raylib
```

## How the API maps

- **Functions** keep raylib's names in snake_case: `InitWindow` is `raylib.init_window`,
  `DrawTextEx` is `raylib.draw_text_ex`, `BeginMode3D` is `raylib.begin_mode_3d`.
- **Structs** keep their names and layout, with snake_case fields: `raylib.Vector3`,
  `raylib.Camera3D`, `raylib.Mesh` (`vertex_count`, `triangle_count`, ...). Every field has a
  default, so `raylib.Vector3{ y: 1 }` is enough. The aliases are there too: `Camera`,
  `Texture2D`, `RenderTexture2D`, `Quaternion`.
- **Strings** are `String`: `raylib.draw_text("Score: " + score, ...)`.
- **Enums** drop their prefix: `KEY_W` is `raylib.KeyboardKey.w`, so with the type known it is
  just `raylib.is_key_down(.w)`. Other enums: `MouseButton`, `GamepadButton`, `GamepadAxis`,
  `MouseCursor`, `CameraMode`, `CameraProjection`, `BlendMode`, `PixelFormat`, `TextureFilter`,
  `TextureWrap`, `MaterialMapIndex`, `ShaderLocationIndex`, `ShaderUniformDataType`,
  `FontType`, `TraceLogLevel`, ... Flags that are combined keep their C names:
  `raylib.set_config_flags(raylib.FLAG_MSAA_4X_HINT | raylib.FLAG_VSYNC_HINT)`.
- **Colors** are values: `raylib.RED`, `raylib.RAYWHITE`, or `raylib.Color.rgb(20, 30, 40)` /
  `raylib.Color.rgba(...)` / `from_hsv` / `from_hex` / `from_hex_rgb` / `from_normalized`,
  with `==`, `alpha`, `equals`, `lerp`, `tint`, `brightness`, `contrast`, `alpha_blend`,
  `normalize`, `to_hsv`, `to_hex`.
- **Functions that change a struct in place** are methods of it: `ImageFlipVertical(&image)`
  is `image.flip_vertical()`, `ImageDrawRectangle(&image, ...)` is `image.draw_rectangle(...)`,
  `ImageKernelConvolution(&image, kernel)` is `image.kernel_convolution(kernel)`,
  `UpdateCamera(&camera, mode)` is `camera.update(.first_person)`, `UploadMesh(&mesh, false)` is
  `mesh.upload(false)`, `SetMaterialTexture(&material, ...)` is `material.set_texture(...)`.
- **Arrays and their count** are one slice view (`local &[T]`): `raylib.draw_line_strip(points, raylib.RED)`
  accepts any `local &[raylib.Vector2]` view (including `Array[raylib.Vector2]`, fixed arrays,
  and sub-slices), and every slice-taking wrapper validates lengths against raylib's 32-bit limits.

## Helpers: Ergonomic & High-Performance APIs

Hot-path operations provide both a simple allocating API and a zero-copy / buffer-reusing
counterpart (`*_in`, `*_into`, dirty-rect and in-place GPU updates):

- **Math, Easing & 3D Splines (`src/math.valk`).**
  - `Vector2` and `Vector3`: `+`, `-`, `*`, `/`, `==`, `zero`, `one`, `new`, `scale`, `multiply`,
    `divide`, `negate`, `invert`, `dot`, `cross`, `perp`/`perpendicular`, `length`, `length_sqr`,
    `distance`, `distance_sqr`, `normalize`, `project`, `reject`, `lerp`, `cubic_hermite`, `clamp`,
    `clamp_length`, `reflect`, `refract`, `min`, `max`, `move_towards`, `angle`, `line_angle`,
    `barycenter`, `unproject`, `almost_equals`, `rotate`, `transform`, `rotate_by_axis_angle`,
    `rotate_by_quaternion`.
  - `Quaternion` (`Vector4`): `+`, `-`, `*`, `/`, `==`, `identity`, `from_axis_angle`,
    `to_axis_angle`, `from_vector3_to_vector3`, `from_euler`, `to_euler`, `to_matrix`,
    `from_matrix`, `multiply`, `conjugate`, `normalize`, `invert`, `transform`, `lerp`, `nlerp`,
    `slerp`, `cubic_hermite_spline`, `rotate_vector3`, `dot`, `length`, `length_sqr`,
    `almost_equals`.
  - `Matrix` & `Transform`: `+`, `-`, `*`, `==`, `identity`, `translate`, `scale`/`scaling`,
    `rotate`, `rotate_x`, `rotate_y`, `rotate_z`, `rotate_xyz`, `rotate_zyx`, `compose`,
    `decompose`, `multiply`, `transpose`, `trace`, `determinant`, `invert`, `look_at`,
    `perspective`, `frustum`, `ortho`, `to_float16`, `Transform.identity`/`to_matrix`/`lerp`.
  - `Rectangle`, `BoundingBox`, `Ray`: `==`, containment/overlap/intersection/union/expand/inset,
    `BoundingBox` `from_center_size`/`center`/`size`/`extents`/`expand`/`merge`/`transform`,
    `Ray` `point_at`/`hit_sphere`/`hit_box`/`hit_mesh`/`hit_triangle`/`hit_quad`/`hit_plane`.
  - Scalar math, 28 easing functions (`ease_in_*`, `ease_out_*`, `ease_in_out_*`), and 3D curves
    (`clamp`, `lerp`, `inverse_lerp`, `remap`, `wrap`, `move_towards`, `smoothstep`,
    `smootherstep`, `damp`, `angle_diff`, `lerp_angle`, `bezier_quadratic_3d`,
    `bezier_cubic_3d`, `catmull_rom_3d`).

- **Cameras (`src/camera.valk`).**
  - `Camera2D`: `screen_to_world`, `world_to_screen`, `matrix`, `visible_bounds`, `zoom_at`,
    `follow`.
  - `Camera3D`: `world_to_screen`, `world_to_screen_ex`, `screen_to_world_ray`,
    `screen_to_world_ray_ex`, `matrix`, `projection_matrix`, `forward`, `right`, `up_unit`,
    `move_forward`, `move_right`, `move_up`, `move_to_target`, `yaw`, `pitch`, `roll`.

- **Resource Lifecycle & Scoped Rendering (`src/resources.valk`).**
  - Safe `.is_valid`, idempotent `.unload()`, and convenience methods on `Image`, `Texture`,
    `RenderTexture`, `Shader`, `Font`, `Mesh`, `Material`, `Model`, `ModelAnimation`,
    `BoneInfo`, `Wave`, `Sound`, `Music`, `AudioStream`, and `AutomationEventList`.
  - Zero-allocation scoped draw blocks (`local fn` callbacks with `defer end_*`): `drawing`,
    `mode_2d`, `mode_3d`, `texture_mode`, `shader_mode`, `blend_mode`, `scissor_mode`,
    `vr_stereo_mode`.

- **Meshes (`src/mesh.valk`).**
  - **`MeshBuilder`** collects vertices in reusable arrays (`reserve`, `vertex`, `triangle`,
    `quad`, `clear`, `build`) with optional `normals`, `texcoords`, and `colors` flags and
    `keep_data: false` to free CPU copies after GPU upload:

    ```rust
    let builder = raylib.MeshBuilder{ normals: false }
    builder.reserve(4, 6)
    let a = builder.vertex(.{ x: 0 }, .{ x: 0, y: 0 }, .{ y: 1 }, raylib.WHITE)
    let b = builder.vertex(.{ z: 1 }, .{ x: 0, y: 1 }, .{ y: 1 }, raylib.WHITE)
    let c = builder.vertex(.{ x: 1, z: 1 }, .{ x: 1, y: 1 }, .{ y: 1 }, raylib.WHITE)
    let d = builder.vertex(.{ x: 1 }, .{ x: 1, y: 0 }, .{ y: 1 }, raylib.WHITE)
    builder.quad(a, b, c, d)
    let model = raylib.load_model_from_mesh(builder.build(true, false, false))
    ```

  - **`mesh_from_slices(positions, texcoords, normals, colors, indices, upload, dynamic, keep_data)`**
    builds a `Mesh` directly from slices with no intermediate builder arrays.
  - **In-place GPU buffer updates (`UpdateMeshBuffer`)**: `mesh.update_vertices`,
    `mesh.update_texcoords`, `mesh.update_normals`, `mesh.update_colors`, `mesh.update_indices`
    (all bounds-checked against vertex/triangle capacity and VBO allocation).

- **Pixels & Textures (`src/helpers.valk`).**
  - Ergonomic: `load_image_colors(image)`, `load_image_palette(image, max_palette_size)`,
    `update_texture(texture, pixels)`, `get_pixel_color(bytes, format)`,
    `set_pixel_color(bytes, color, format)`.
  - Zero-copy / buffer-reusing: `load_image_colors_in(image, out)` (direct `mem.copy_bytes`
    fast path for RGBA images with zero allocations), `load_image_palette_in(image, out)`,
    dirty-rect `update_texture_rec(texture, rec, pixels)`, and format-general
    `update_texture_bytes` / `update_texture_rec_bytes`.

- **In-Memory Assets & Owned Handles (`src/assets.valk`).**
  - Memory loaders: `load_image_from_memory`, `load_image_anim`, `load_image_anim_from_memory`,
    `load_font_size`, `load_font_from_memory`, `load_wave_from_memory`,
    `load_music_stream_from_memory`.
  - Image export: `export_image_to_memory(image, file_type)` plus buffer-reusing
    `export_image_to_memory_into(image, file_type, byte_buffer)` and
    `export_image_to_memory_in(image, file_type, slice)`.
  - Safe owned handles (bounds-checked `.get(i)`, `.length`, `.is_valid`, idempotent `.unload()`):
    `FontGlyphs` (`load_font_data`, `.gen_atlas` / `gen_image_font_atlas`),
    `ModelAnimations` (`load_model_animations`), and `MaterialList` (`load_materials`).

- **Shaders (`src/helpers.valk`).**
  - `shader.location("name")`, `shader.attrib_location("name")`, `shader.get_location(index)`,
    `shader.set_location(index, loc)`.
  - Scalars & samplers: `set_bool`, `set_float`, `set_int`, `set_uint`, `set_ivec2`/`3`/`4`,
    `set_uivec2`/`3`/`4`, `set_vec2`, `set_vec3`, `set_vec4`, `set_color`, `set_matrix`,
    `set_texture`.
  - Uniform arrays (`SetShaderValueV`): `set_floats`, `set_ints`, `set_uints`, `set_vec2s`,
    `set_vec3s`, `set_vec4s`, `set_colors` (stack-buffered zero-alloc fast path for up to 32 colors).

- **Models & Materials (`src/helpers.valk`).**
  - `material.map(map)`, `material.set_color(map, color)`, `material.set_value(map, value)`.
  - `model.mesh_total`, `model.material_total`, `model.mesh(i)`, `model.material(i)`,
    `model.set_texture(texture, map, material)`, `model.set_shader(shader, material)`,
    `model.set_material_color(color, map, material)`, `model.set_material_value(value, map, material)`.

- **Audio (`src/audio.valk`).**
  - Wave sample extraction: `load_wave_samples(wave)` and zero-allocation
    `load_wave_samples_in(wave, out)` (direct copy fast path for 32-bit float waves).
  - Format- and frame-alignment-validated stream & sound updates:
    `update_audio_stream_f32`, `update_audio_stream_i16`, `update_audio_stream_bytes`,
    `update_sound`, `update_sound_f32`, `update_sound_i16`, `update_sound_bytes`.

- **Lists, Collisions, Data & System (`src/helpers.valk`).**
  - `FilePathList`: `.length`, `.get(i)`, `.to_array()`, and reusable `.read_into(out)`.
  - `AutomationEventList`: `load_automation_event_list("")` for an empty list, `.set_active()`,
    `clear_automation_event_list()`, `.length`, `.get(i)`, `.to_array()`, `.read_into(out)`.
  - `check_collision_lines(...)` returns `?Vector2`.
  - `load_random_sequence` / `load_random_sequence_in`, `get_window_handle`,
    `load_file_data` / `load_file_data_into`, `save_file_data`, `load_file_text`,
    `export_data_as_code`, `compress_data` / `compress_data_into`, `decompress_data` /
    `decompress_data_into`, `encode_data_base64` / `decode_data_base64`, `compute_crc32`,
    `compute_md5`, `compute_sha1`, `compute_sha256`.

Things raylib unloads stay yours to unload, exactly once: `unload_texture`, `unload_model`
(which frees its meshes and materials too), `unload_image`, `unload_shader`, and `.unload()`
on owned handles (`FontGlyphs`, `ModelAnimations`, `MaterialList`).

## Not bound

- Callbacks (`SetTraceLogCallback`, the file and audio callbacks) and C varargs (`TraceLog`,
  `TextFormat`). Use `raylib.set_trace_log_level(.warning)` to quiet raylib's log.
- raylib's text and codepoint helpers (`Text*`, `LoadUTF8`, ...): Valk's `String` does all of it.
- Raw `extern` declarations in `src/extern.valk` are package-private so callers stay on safe,
  bounds-checked Valk APIs; open an issue or PR if a raylib function needs a safe wrapper.

## Development

```sh
make test                                  # needs no window
make test-window                           # also draws into a hidden window
make test RAYLIB_LIB=~/raylib-6.0_linux_amd64/lib
make lint
make example
make generate                              # rewrite the generated files, see below
make docs
```

`src/types.valk`, `src/enums.valk`, `src/extern.valk`, `src/functions.valk`,
`src/methods.valk` and `tests/generated-calls.valk` are written by `tools/generate.py` from
`tools/raylib_api.json`, the description raylib ships in `tools/rlparser/output`. For a new
raylib release, replace that file and run `make generate`.

raylib is by Ramon Santamaria and contributors, under the zlib license.

## License

[MIT](LICENSE).
