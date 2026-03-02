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
| [Place Note](Actions#beat) | `0`–`9` | Target value depends on track type |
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
| [Insert Bar Before](Actions#bar) | `Mod+Shift+[` |
| [Insert Bar After](Actions#bar) | `Mod+Shift+]` |
| [Delete Bar](Actions#bar) | `Mod+Del` |

### Track

| Action | Default Shortcut |
|--------|-----------------|
| [Add Track](Actions#track) | `Mod+Shift+T` |
| [Delete Track](Actions#track) | `Mod+Shift+Del` |

## History & Clipboard

| Action | Default Shortcut |
|--------|-----------------|
| [Undo](Actions#history--clipboard) | `Mod+Z` |
| [Redo](Actions#history--clipboard) | `Mod+Shift+Z` |
| [Copy](Actions#history--clipboard) | `Mod+C` |
| [Paste](Actions#history--clipboard) | `Mod+V` |
| [Cut](Actions#history--clipboard) | `Mod+X` |

## View

| Action | Default Shortcut | Notes |
|--------|-----------------|-------|
| Toggle Sidebar | `Mod+B` | Calls [Set Sidebar Visible](Actions#view) with negated value |

---

## Customisation (Planned)

In a future release, users will be able to:

- Remap any shortcut via a settings panel.
- Export and import shortcut profiles (JSON).
- Reset individual or all shortcuts to defaults.
