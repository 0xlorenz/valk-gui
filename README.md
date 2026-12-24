# valk-gui

A GUI library for [Valk](https://valk-lang.dev), in the style of [GPUI](https://gpui.rs):
your state lives in plain classes, `render` builds a tree of elements every frame, and
elements are styled with chained, Tailwind-like methods. Layout is flexbox. Windows, input,
and presentation run through [SDL3](https://libsdl.org) via [valk-sdl](https://github.com/0xlorenz/valk-sdl),
with a built-in pure-Valk analytical SDF and TrueType renderer so apps work reliably across
Linux, macOS, Windows, and GPU-less VMs without OpenGL 3.3 requirements.

![Dashboard](docs/dashboard.png)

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

## Requirements

Valk 0.12.0 or newer. [valk-sdl](https://github.com/0xlorenz/valk-sdl) bundles prebuilt SDL3
libraries directly (`linux-x64`/`linux-arm64` static `libSDL3.a`, `win-x64` static `SDL3.lib`,
and `macos-x64`/`macos-arm64` universal `libSDL3.dylib`), so no system SDL3 installation is
required when `"libs": true` is enabled on `sdl` in your project's `valk.json`
(`vman install github.com/0xlorenz/valk-sdl --libs`).

## Install

```
vman install github.com/0xlorenz/valk-gui
```

## Elements and styles

Everything is a `gui.Div`. `gui.div()` makes a box, `gui.text("...")` a text (or pass a
`String` to `child`), `gui.img(path)` an image and `gui.canvas(fn)` something you draw yourself.
Every style method returns the element, so they chain:

```rust
gui.div().flex().items_center().gap(8).px(12).h(40)
    .bg(gui.rgb(0x2b2d31)).rounded(8).border(1).border_color(gui.rgb(0x45474f))
    .text_sm().font_medium().text_color(gui.white())
    .child(gui.div().size(16).rounded_full().bg(gui.rgb(0x22c55e)))
    .child("Online")
```

| | |
| --- | --- |
| Direction | `flex()` / `flex_row()` (row), `flex_col()` (column, the default) |
| Alignment | `items_start/center/end/stretch`, `justify_start/center/end/between/around/evenly`, `self_*`, `center()` |
| Flexing | `flex_1()`, `flex_grow()`, `flex_shrink_0()`, `flex_none()`, `flex_basis(px)` |
| Size | `w(px)`, `h(px)`, `size(px)`, `w_full()`, `size_full()`, `w_frac(0.5)`, `min_w`, `max_w`, `min_h`, `max_h` |
| Spacing | `p`, `px`, `py`, `pt`, `pr`, `pb`, `pl`, `m`, `mx`, `my`, `mt`, ..., `gap`, `gap_x`, `gap_y` |
| Position | `absolute()` with `top`, `right`, `bottom`, `left`, `inset`; `deferred()` paints on top of everything |
| Overflow | `overflow_hidden()`, `overflow_y_scroll()`, `overflow_x_scroll()`, `overflow_scroll()` |
| Wrapping | `flex_wrap()`; `grid(columns)` with `col_span(n)` on cells |
| Paint | `bg`, `bg_gradient(from, to, angle)`, `border(w)`, `border_t/r/b/l`, `border_color`, `rounded(r)`, `rounded_t/b/l/r/tl/tr/br/bl(r)`, `rounded_full()`, `shadow_sm/md/lg()`, `opacity`, `cursor_pointer()` |
| Text | `text_color`, `text_size(px)`, `text_xs` ... `text_3xl`, `font_medium/semibold/bold()`, `italic()`, `underline()`, `line_through()`, `line_height`, `text_center()`, `truncate()`, `whitespace_nowrap()`, `font(name)`, `selectable()` |
| Images | `gui.img(path)`, `gui.img_bytes(bytes)`, `gui.img_bytes_view(slice)`, `gui.img_from(img)` with `object_cover()` or `object_contain()`; `rounded` clips them |
| Visibility | `hidden()` (no space), `invisible()` (keeps its space), `tooltip(text)` |

Text styles are inherited by children. Sizes are logical pixels. Colors come from
`gui.rgb(0xRRGGBB)`, `gui.rgba(0xRRGGBBAA)` or `gui.hsla(h, s, l, a)`, and have `opacity`,
`lighten`, `darken` and `mix`.

State-dependent styles take a closure that changes a copy of the style:

```rust
gui.div().bg(gray)
    .hover(fn(s) { s.bg(light_gray) })
    .active(fn(s) { s.bg(dark_gray) })
    .when(selected, fn(d) { d.border(2).border_color(blue) })
```

## State and events

Handlers are closures, so they change your state directly. The window draws a new frame after
every input event, and sleeps in between.

```rust
.on_click(fn(e) { this.count++ })                    // the innermost element with a click handler
.on_mouse_down(fn(e) { ... e.local_x ... e.click_count ... e.button })
.on_drag(fn(e) { ... })                              // moves while the button pressed here is held
.on_scroll(fn(e) { ... e.dy ... })
.on_drop_files(fn(paths) { ... })                    // files dropped on the window
```

Parents receive what their children do not stop: `e.stop_propagation()`.

## Drag and drop

```rust
gui.div().draggable(card.id, fn() gui.Div { return gui.div().child(card.title) })   // optional preview
gui.div().on_drop(fn(payload) { this.move_card(payload, column) })
    .drag_over(fn(s) { s.border_color(blue) })       // while something is held over it
```

`win.dragging()` gives the payload in flight, for example to fade the original.

## Time, animation and background work

```rust
win.after(2.5, fn() { this.toast = "" })                          // once
let timer = win.every(1, fn() { this.tick() })                    // until timer.cancel()
let x = win.transition("panel", open ? 240 : 0, 0.2, .ease_out)   // eases over 0.2 s
let c = win.transition_color("bg", active ? blue : gray, 0.2)     // color transition
let s = win.spring("drawer", open ? 1 : 0)                        // spring physics
win.spawn[String](fn() String { return load() }, fn(result) { this.data = result }) _
```

`spawn` runs its first closure on another thread and the second on the window's thread with the
result; values that cross threads are numbers, strings or `atomic` objects. Call
`win.request_frame()` from `render` to keep drawing, for free-running animations.

## Keyboard and focus

An element takes keyboard focus with a `FocusHandle`. Clicking it focuses it, Tab and Shift+Tab
move between focusable elements, and its key handlers then receive key presses:

```rust
class Editor is gui.Render {
    focus: ?gui.FocusHandle (null)

    fn render(win: gui.Window) gui.Div {
        let focus = this.focus ?? win.focus_handle()
        this.focus = focus
        return gui.div().track_focus(focus)
            .focus(fn(s) { s.border_color(win.theme.accent) })
            .on_key_down(fn(e) {
                if e.key == .s && e.modifiers.secondary : this.save()
            })
            .on_input(fn(text) { this.insert(text) })
    }
}
```

`modifiers.secondary` is Command on macOS and Control elsewhere. The root element receives key
presses when nothing has focus.

Key bindings turn key combinations into named actions, handled by the focused element or one
of its parents; menus and command palettes show them with `win.shortcut(action)`:

```rust
win.bind("secondary-s", "save") _
win.bind("secondary-shift-p", "palette") _
win.unbind("secondary-s")                            // remove a binding
gui.div().on_action("save", fn() { this.save() })
win.dispatch("save")                                 // from code, such as a menu
```

Escape runs the last `on_dismiss` handler in the tree, which closes menus and dialogs.

## Components

`gui.TextInput` (one line, with `read_only`, Unicode `max_length`, `leading_icon`, and `clearable`) and `gui.TextArea` (many lines, with wrapping, line numbers, syntax colors, scrollbars, find & replace, and read-only mode) edit text with selection, word jumps, the clipboard, primary selection paste, and undo. `gui.Select`, `gui.Combobox`, `gui.MultiSelect`, `gui.NumberInput`, `gui.DatePicker`, `gui.ColorPicker`, `gui.Accordion`, `gui.Collapsible`, `gui.Table` (with O(N log N) sorting and synced horizontal scroll), `gui.TreeView` (virtualized with cycle guards), `gui.SplitPane`, `gui.CommandPalette`, `gui.ToastStack`, `gui.Popover`, and `gui.MenuBar` are built in. Keep stateful widgets with your state:

```rust
class Login is gui.Render {
    name: gui.TextInput (gui.TextInput.new("Your name"))

    fn render(win: gui.Window) gui.Div {
        this.name.on_submit = fn(text: String) { println("Hello " + text) }
        return gui.div().p(20).gap(10)
            .child(this.name.render(win))
            .child(gui.button_primary(win, "Continue").on_click(fn(e) { println(this.name.text) }))
    }
}
```

The others are functions that return a `Div` to style further: `button`, `button_primary`, `button_danger`, `button_ghost`, and `icon_button`, `checkbox` (with indeterminate state), `radio`, `switch`, `slider`, `range_slider`, `progress`, `progress_indeterminate`, `spinner`, `tabs`, `segmented`, `breadcrumbs`, `pagination`, `skeleton`, `badge`, `tag`, `kbd`, `avatar`, `card`, and `divider`. `gui.icon(.search)` draws one of 155+ line icons. They take their colors from `win.theme`, which is `gui.Theme.dark()` unless `WindowOptions.theme` or `win.theme` says otherwise.

Menus, popovers and dialogs float above everything:

```rust
// A context menu where the mouse was pressed
.on_mouse_down(fn(e) { if e.button == .right : this.menu.open_at(e.x, e.y) })
.child(this.menu.render(win, gui.menu(win, .{
    gui.MenuItem.new("Copy", fn() { this.copy_text() }).with_icon(.copy).with_shortcut("Ctrl+C"),
    gui.MenuItem.line(),
    gui.MenuItem.new("Delete", fn() { this.delete() }).as_danger()
}, fn() { this.menu.close() })))

// A dialog over a dimmed window
gui.modal(win, gui.dialog(win, "Delete file?", body, .{ cancel_button, delete_button }), fn() { this.open = false })
```

`gui.anchored(x, y)` places any element at a window position and keeps it on screen.

Floating panels are windows inside the window, dragged by their title bar and resized from a
corner; the one pressed last comes to the front:

```rust
let stack = gui.PanelStack{}
stack.add(gui.Panel.new("Notes", fn() gui.Div { return notes.render(win) }).move_to(40, 40).resize(320, 220))
root.child(stack.render(win))
```

`gui.choose_file(win, fn(path) { ... })` / `gui.choose_files(...)` show native file/folder dialogs, `gui.alert(...)` / `gui.confirm(...)` show native OS message boxes, and `gui.notify(title, body, icon, on_click, app_name)` sends native desktop notifications.

![Components](docs/gallery.png)

## Lists and scrolling

`overflow_y_scroll()` scrolls with the wheel and a draggable scrollbar; give the element an `id`
to keep its position when the tree changes shape. For long lists, `uniform_list` only builds the
rows in view:

```rust
gui.uniform_list(win, "files", this.files.length, 28, fn(i) {
    return gui.div().px(8).child(this.files[i])
}).flex_1()
```

## Drawing

A canvas gets a `Painter` and its bounds:

```rust
gui.canvas(fn(p, b) {
    p.fill(b, gui.rgb(0x1e1f22), 6)
    p.line(b.x, b.bottom, b.right, b.y, gui.rgb(0x3b82f6), 2)
    p.circle(b.center.x, b.center.y, 10, gui.white())
    p.text(b.x + 8, b.y + 8, "Chart", gui.white(), 14)
}).size_full()
```

## Fonts

The built-in font is [Inter](https://rsms.me/inter/) in four weights and italic, with TrueType `kern` and OpenType `GPOS` (Format 1 & class-based Format 2) kerning and `CBDT`/`CBLC` multi-strike color emoji support. Characters it
lacks, such as Chinese or Japanese, come from the system's fonts, or from
`WindowOptions.fallback_fonts` (`.ttc` collections are parsed in place). Text wrapping supports CJK characters and long URLs. Hebrew and Arabic are drawn right to left, Arabic letters joined;
`text_right()` aligns such text, and text is stored and edited in logical order. Add your own families (including italic faces) and use them with `font(name)`:

```rust
gui.run(app, .{ fonts: .{ .{ name: "mono", path: "fonts/JetBrainsMono-Regular.ttf" }, .{ name: "mono", path: "fonts/JetBrainsMono-Italic.ttf", italic: true } } }) ! print("Could not open a window\n")
gui.div().font("mono").child("let x = 1")
```

## Simple vs High-Performance APIs

Ergonomic helpers allocate and return convenient values by default, while zero-copy and buffer-reusing counterparts avoid per-frame allocations in hot loops:

| Ergonomic | High-Performance / Zero-Copy |
| --- | --- |
| `gui.render_scene_image(win, scale)` | `gui.render_scene_into(win, out_rgba, w, h, scale)` (reuses caller RGBA slice) |
| `gui.accessibility_nodes_to_json(nodes)` | `gui.accessibility_nodes_to_json_into(nodes, out_buf)` (appends into `ByteBuffer`) |
| `gui.img_bytes(str)` / `gui.svg_bytes(str)` | `gui.img_bytes_view(slice)` / `gui.svg_bytes_view(slice)` (hash-cached `local &[u8]`) |
| `p.polyline(arr, color, w)` / `p.image(b, path)` | `p.polyline_view(slice, color, w)` / `p.image_from(b, img)` |
| `gui.uniform_list(...)` / `gui.virtual_list(...)` | Per-window O(1) delta height tracking, bounded internal image/glyph/scroll caches, `win.invalidate_image(path)` & `gui.invalidate_svg_cache(path)` |

## Testing

`gui.headless(root, width, height)` gives a window without a screen. It lays out and paints into
`win.scene`, and simulates input, so a UI can be tested like any other code:

```rust
test "the counter counts" {
    let app = Counter{}
    let win = gui.headless(app, 480, 320)
    win.click_on("increment")        // the element with .id("increment")
    assert(app.count == 1)
    assert(win.scene.has_text("1"))
    win.press(.tab)
    win.type_text("hello")
}
```

Text is measured as if every character were half the font size wide. `win.advance(seconds)`
moves the clock for timers and animations, and `win.wait_tasks()` waits for `spawn`ed work.

`VALK_GUI_SCREENSHOT=out.png ./app` saves the third frame of any app and exits.

## Examples

`make <name>` builds and runs one:

| | |
| --- | --- |
| `hello` | the counter above |
| `todo` | a task list with filters and a theme switch |
| `gallery` | every component and icon, floating panels, Unicode and right-to-left text, a background task |
| `kanban` | drag cards between columns, card dialogs, context menus, shortcuts |
| `editor` | file tree, tabs, syntax colors, command palette, find in files; `make editor` opens this repository |
| `dashboard` | live charts, animated numbers, a sortable table of 5000 rows |
| `showcase` | canvas drawing, sliders and a long list |
| `widgets` | split panes, data table, tree view, command palette, toasts, markdown, pickers, themes |

See [docs/theming.md](docs/theming.md) for theme presets, semantic tokens, and styling tips, and [docs/api.md](docs/api.md) for the full API reference.

![Kanban](docs/kanban.png)

![Editor](docs/editor.png)

## Platform Notes

- **Software & GPU Rendering:** `RendererMode.auto` (the default) uses the built-in pure-Valk analytical SDF software rasterizer with dirty-rect partial redraws for deterministic output across Linux, macOS, Windows, and headless/GPU-less VMs. Set `WindowOptions.renderer: .gpu` (or `VALK_GUI_GPU=1`) to opt into SDL3's hardware-accelerated backend (Vulkan/OpenGL, Metal, D3D11/12) with a GPU glyph atlas and LRU texture cache, falling back transparently to software for effects like `backdrop_blur` (`VALK_GUI_SOFTWARE=1` forces software mode).
- **Multiple Windows, Menus & Tray:** Use `gui.App` for multi-window apps (full parity with `gui.run`, including frameless hit-testing, IME positioning, dirty-rect redraws, tray polling, hidden windows, opacity, taskbar progress/flash, and `app_id`); `gui.MenuBar` installs into macOS's native top menu bar (`NSMenu`) and renders in-window on Linux and Windows; `gui.TrayIcon` supports left-click `on_click` (native Linux D-Bus `StatusNotifierItem` + `DBusMenu` with SDL3 fallback), dynamic icons (`set_icon`), labels (`set_label`), checkboxes (`add_checkbox`/`set_checked`), enabling/disabling (`set_enabled`), and window hide/show (`win.hide()`/`win.show()`).
- **IME & International Text:** Supports inline IME composition (`EVENT_TEXT_EDITING` + `SDL_SetTextInputArea`), TrueType `kern` and OpenType `GPOS` Format 1 & Format 2 kerning, combining marks, CJK & URL wrapping, Latin & Arabic/Persian shaping, multi-strike `CBDT`/`CBLC` color emoji, and `gui.bidi_map` visual cursor movement.
- **Accessibility & Dev Tools:** Elements expose semantic `Role` / ARIA attributes via `win.accessibility_tree()`, `win.accessibility_json()`, `gui.accessibility_nodes_to_json_into()`, and OS live announcements (`win.announce`). Press `F12` (disable in production with `WindowOptions.allow_inspector: false`) or set `VALK_GUI_INSPECTOR=1` / `VALK_GUI_DEBUG=1` for the interactive layout inspector and FPS overlay.

## Development

```sh
make lint                # lint src with --deny-warnings
make test                # headless tests
make test-window         # opens a hidden window and checks the pixels (works with SDL_VIDEODRIVER=dummy)
make test-win            # the same tests built for Windows, run under Wine
make kanban              # build and run an example (see Examples)
make examples            # build them all
make docs                # regenerate docs/api.md and docs/api-full.md
```

## License

[MIT](LICENSE). The bundled Inter font keeps its [own license](assets/fonts/Inter-LICENSE.txt).
