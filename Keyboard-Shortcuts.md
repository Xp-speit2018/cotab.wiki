# Keyboard Shortcuts

Default keyboard shortcut mappings for CoTab. Each shortcut invokes an **action** — see [Actions](Actions) for full descriptions and behaviour details.

Shortcuts use **platform-adaptive modifiers**: on macOS the primary modifier is **⌘ Cmd**, while on Windows / Linux it is **Ctrl**.

> **Legend**
>
> | Symbol | macOS     | Windows / Linux |
> |--------|-----------|-----------------|
> | Mod    | ⌘ Cmd     | Ctrl            |
> | Opt    | ⌥ Option  | Alt             |
> | Shift  | ⇧ Shift   | Shift           |
> | Del    | ⌫ Delete  | Backspace       |

---

## Playback

| Action | Default Shortcut | Notes |
|--------|-----------------|-------|
| Toggle Playing | `Space` | Calls [Set Playing](Actions#playback) with negated value |

## Navigation

| Action | Default Shortcut |
|--------|-----------------|
| [Next Beat](Actions#navigation) | `→` |
| [Previous Beat](Actions#navigation) | `←` |
| [Move Up](Actions#navigation) | `↑` |
| [Move Down](Actions#navigation) | `↓` |
| [Next Bar](Actions#navigation) | `Mod+→` |
| [Previous Bar](Actions#navigation) | `Mod+←` |
| [Next Visible Staff](Actions#navigation) | `Mod+↓` |
| [Previous Visible Staff](Actions#navigation) | `Mod+↑` |

## Editing

Some shortcuts provide **toggle** or **cycle** behaviour as a convenience on top of the `set` actions — see [Actions](Actions) for details.

### Beat

| Action | Default Shortcut | Notes |
|--------|-----------------|-------|
| [Place Note](Actions#beat) | `0`–`9` / `1` | **Tab**: digits accumulate as fret number; **Notation** (e.g. piano): `1` places note at current grid position (clef-aware); **Percussion**: see mapping below |
| Toggle Rest | `R` | Calls [Set Rest](Actions#beat) with negated value |
| [Insert Rest Before](Actions#beat) | `Shift+[` | |
| [Insert Rest After](Actions#beat) | `Shift+]` | |
| [Delete Note](Actions#beat) | `Del` | |
| Cycle Duration | `-` / `+` | Calls [Set Duration](Actions#beat) with prev/next value |
| Cycle Dot Modifier | `.` | Calls [Set Dots](Actions#beat): cycles 0 → 1 → 2 → 0 |

**Default percussion articulation mapping:**

When the active track is percussion, `0`–`9` map to specific articulations:

| Key | Articulation |
|-----|-------------|
| `1` | Kick Drum |
| `2` | Snare Drum |
| `3` – `5` | Hi-Hat (closed), Hi-Hat (open), Hi-Hat (pedal) |
| `6` – `8` | Tom High (hit), Tom Medium (hit), Tom Low (hit) |
| `9`, `0` | Crash Medium (hit), Crash High (hit) |

Other articulations can be set through the sidebar.

### Bar

| Action | Default Shortcut |
|--------|-----------------|
| [Insert Bar Before](Actions#bar) | `Mod+Alt+[` |
| [Insert Bar After](Actions#bar) | `Mod+Alt+]` |
| [Delete Bar](Actions#bar) | `Mod+Del` |

### Track

| Action | Default Shortcut | Notes |
|--------|-----------------|-------|
| [Add Track](Actions#track) | `Mod+Alt+T` | Opens preset selection dialog |
| [Delete Track](Actions#track) | `Mod+Shift+Del` | |

## History & Clipboard

| Action | Default Shortcut | Notes |
|--------|-----------------|-------|
| [Undo](Actions#history--clipboard) | `Mod+Z` | Coming soon |
| [Redo](Actions#history--clipboard) | `Mod+Shift+Z` | Coming soon |
| [Copy](Actions#history--clipboard) | `Mod+C` | Coming soon |
| [Paste](Actions#history--clipboard) | `Mod+V` | Coming soon |
| [Cut](Actions#history--clipboard) | `Mod+X` | Coming soon |

## View

| Action | Default Shortcut | Notes |
|--------|-----------------|-------|
| Toggle Sidebar | `Mod+B` | Calls [Set Sidebar Visible](Actions#view) with negated value |

---

## Customisation

Shortcuts are fully customisable through the **Keyboard Shortcuts** panel (toolbar keyboard icon or `Mod+K`):

- **Remap** any shortcut by clicking its key badge and pressing a new combination.
- **Unbind** a shortcut or **reset** it to the default.
- **Reset All** restores every binding to factory defaults.
- **Percussion digit mapping** — configure which articulation each digit key (0–9) triggers on percussion tracks.

Bindings persist in `localStorage`. Certain browser-reserved combinations (e.g. `Mod+T`, `Mod+W`) are disallowed; others that overlap with browser defaults (e.g. `Mod+Z` for undo) are overridden with a warning badge in the panel.

### Browser shortcut conflicts

| Type | Behaviour |
|------|-----------|
| **Hard conflict** (e.g. `Mod+T`, `Mod+N`, `Mod+W`) | Disallowed — the browser intercepts these before the page can handle them. Alternative defaults use `Mod+Alt` variants. |
| **Soft override** (e.g. `Mod+Z`, `Mod+C`, `Space`) | Allowed with a warning badge — CoTab captures the event and the browser default is suppressed. |
