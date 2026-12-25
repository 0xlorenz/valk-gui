# valk-gui

Build fast, cross-platform desktop UIs in Valk — GPUI-inspired chained flexbox styling, analytical SDF & TrueType rendering, built-in components, themes, and headless testing.

**[Documentation](https://0xlorenz.github.io/valk-gui/) · [Step-by-Step Guide](https://0xlorenz.github.io/valk-gui/tutorial.html) · [Component Gallery](https://0xlorenz.github.io/valk-gui/gallery.html) · [API Reference](docs/api.md)**

![valk-gui dashboard preview](docs/dashboard.png)

## Install

Requires Valk 0.12.0 or newer. [valk-sdl](https://github.com/0xlorenz/valk-sdl) bundles prebuilt SDL3 libraries for Linux, macOS, and Windows, so no system SDL3 installation is required when `"libs": true` is enabled (`vman install github.com/0xlorenz/valk-sdl --libs`).

```sh
vman install github.com/0xlorenz/valk-gui
```

## Quick start

```rust
use gui

class Counter is gui.Render {
    count: int (0)

    fn render(win: gui.Window) gui.Div {
        return gui.div().size_full().center().gap(16).text_xl()
            .child("Hello, Valk!")
            .child(gui.div().flex().items_center().gap(12)
                .child(gui.button(win, "−").w(40).on_click(fn(e) { this.count-- }))
                .child(gui.div().w(60).text_center().child("%{this.count}"))
                .child(gui.button_primary(win, "+").id("increment").w(40).on_click(fn(e) { this.count++ })))
    }
}

fn main() {
    gui.run(Counter{}, .{ title: "Hello", width: 480, height: 320 }) ! print("Could not open a window\n")
}
```

Want to walk through layouts, forms, modals, animations, and testing? Follow the **[Step-by-Step Guide](https://0xlorenz.github.io/valk-gui/tutorial.html)**.

## Highlights

- **GPUI-style elements & flexbox** — Keep state in plain classes, build trees of `gui.Div` elements in `render(win)`, and style with Tailwind-like chained methods (`.flex()`, `.grid()`, `.hover()`, `.active()`, `.focus_visible()`, `.when()`).
- **Deterministic SDF + optional GPU rendering** — Built-in pure-Valk analytical SDF and TrueType renderer with dirty-rect partial redraws works reliably on Linux, macOS, Windows, and GPU-less VMs, with optional SDL3 GPU acceleration (`renderer: .gpu`).
- **Batteries-included components** — `TextInput`, `TextArea`, `Select`, `Combobox`, `MultiSelect`, `NumberInput`, `DatePicker`, `ColorPicker`, `Table`, `TreeView`, `SplitPane`, `CommandPalette`, `ToastStack`, `Popover`, `MenuBar`, `PanelStack`, `uniform_list`, `canvas`, `markdown`, and 155+ line icons. See the **[Component Gallery](https://0xlorenz.github.io/valk-gui/gallery.html)**.
- **6 built-in themes & international text** — `dark`, `light`, `nord`, `dracula`, `catppuccin`, and `high_contrast` with OS theme sync, bundled Inter font, OpenType kerning, CJK/RTL/Arabic shaping, color emoji, and IME composition. See [docs/theming.md](docs/theming.md).
- **Rich desktop integration** — Drag-and-drop, smooth transitions & springs, background `win.spawn()`, multi-window `gui.App`, native macOS menu bar & system tray, native file/message dialogs, notifications, accessibility tree, and an `F12` layout inspector.
- **Headless testing** — Drive layout, clicks, typing, timers, and spawned tasks in CI without opening a window via `gui.headless()`.

## Headless testing

```rust
test "the counter counts" {
    let app = Counter{}
    let win = gui.headless(app, 480, 320)
    win.click_on("increment")        // element with .id("increment")
    assert(app.count == 1)
    assert(win.scene.has_text("1"))
    win.press(.tab)
    win.type_text("hello")
}
```

<details>
<summary><strong>Ergonomic vs. zero-copy APIs</strong></summary>

`valk-gui` offers ergonomic helpers alongside buffer-reusing and zero-copy APIs for hot paths:

| Ergonomic | High-Performance / Zero-Copy |
| :--- | :--- |
| `gui.render_scene_image(win, scale)` | `gui.render_scene_into(win, out_rgba, w, h, scale)` (reuses caller RGBA slice) |
| `gui.accessibility_nodes_to_json(nodes)` | `gui.accessibility_nodes_to_json_into(nodes, out_buf)` (appends into `ByteBuffer`) |
| `gui.img_bytes(str)` / `gui.svg_bytes(str)` | `gui.img_bytes_view(slice)` / `gui.svg_bytes_view(slice)` (hash-cached `local &[u8]`) |
| `p.polyline(arr, color, w)` / `p.image(b, path)` | `p.polyline_view(slice, color, w)` / `p.image_from(b, img)` |
| `gui.uniform_list(...)` / `gui.virtual_list(...)` | O(1) delta height tracking, bounded caches, `win.invalidate_image(path)` & `gui.invalidate_svg_cache(path)` |

</details>

## Run the included examples

```sh
make dashboard    # live charts, animated numbers, sortable 5,000-row table
make gallery      # built-in components, icons, floating panels, background tasks
make kanban       # drag-and-drop board, dialogs, context menus, shortcuts
make editor       # file tree, tabs, syntax colors, command palette
make todo         # task list with filters and theme toggle
make showcase     # sine-wave canvas, sliders, 10,000-row virtualized list
make widgets      # split panes, data table, tree view, pickers, markdown, toasts
```

Save a screenshot of any app headlessly with `VALK_GUI_SCREENSHOT=out.png ./debug/dashboard`.

## Development

```sh
make lint          # Lint src with --deny-warnings
make test          # Run headless unit tests
make test-window   # Open a hidden window and verify rendered pixels
make test-win      # Run Windows builds under Wine
make examples      # Build all examples
make docs          # Regenerate docs/api.md and docs/api-full.md
make site-serve    # Preview docs locally at http://localhost:8000
```

## License

[MIT](LICENSE). The bundled Inter font keeps its [own license](assets/fonts/Inter-LICENSE.txt).
