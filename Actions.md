# Actions

An **action** is any discrete operation the user (or the system) can trigger in CoTab. Actions are the single source of truth for _what_ the editor can do — they are invocation-agnostic. This page lists representative actions at each level to build a mental model. A comprehensive reference of all properties and their accepted values can be found in [Actions Full List](Actions-Full-List).
 
An action can be invoked by:

- **Keyboard shortcut** — see [Keyboard Shortcuts](Keyboard-Shortcuts)
- **Context menu** (right-click)
- **Toolbar / sidebar button**
- **Programmatic call** (API / plugin)

Each action has a unique **ID** (e.g. `playback.playPause`) used internally and in shortcut configuration files.

---

## Playback

| Action ID | Name | Description |
|-----------|------|-------------|
| `playback.setPlaying` | Set Playing | Set playback state (boolean). |
| `playback.stop` | Stop | Stop playback and reset to the cursor position. No default shortcut. |

---

## Navigation

| Action ID | Name | Description |
|-----------|------|-------------|
| `nav.nextBeat` | Next Beat | Move cursor to the next beat in the current staff. |
| `nav.moveUp` | Move Up | Move cursor up one string (tablature) or staff line (notation). |
| `nav.prevStaff` | Previous Visible Staff | Move cursor to the previous visible staff. |

---

## Editing

Editing actions are organized by the AlphaTab data model hierarchy:

**Score → Track → Staff → Bar → Voice → Beat → Note**

Each level exposes properties that are either **read-only** (`get`) or **read-write** (`get` + `set`). Action IDs follow the pattern `edit.<level>.get<Property>` and `edit.<level>.set<Property>`. The `set` action always takes an explicit target value — regardless of the value type (boolean, enum, or number).

> **Note on toggle and cycle:** Some invocation methods provide convenience behaviours on top of `set`:
> - A **toggle** button calls `set` with the negated current value (e.g. `setGhost(!current)`).
> - A **cycle** shortcut calls `set` with the next value in a sequence (e.g. step through durations with `+`/`-`).
>
> These are invocation-layer conveniences. The underlying action is always `set` with an explicit value.

### Score

| Action ID | Name | Access | Description |
|-----------|------|--------|-------------|
| `edit.score.setTitle` | Set Title | read-write | Set the score title. |
| `edit.score.getTrackCount` | Get Track Count | read-only | Number of tracks in the score. |

### Track

| Action ID | Name | Access | Description |
|-----------|------|--------|-------------|
| `edit.track.add` | Add Track | — | Add a new track to the score. |
| `edit.track.setVisible` | Set Visible | read-write | Show or hide the track. |
| `edit.track.getIsPercussion` | Get Is Percussion | read-only | Whether the track is a percussion track. |

### Staff

| Action ID | Name | Access | Description |
|-----------|------|--------|-------------|
| `edit.staff.setCapo` | Set Capo | read-write | Set the capo fret position. |
| `edit.staff.getStringCount` | Get String Count | read-only | Number of strings on the staff. |

### Bar

| Action ID | Name | Access | Description |
|-----------|------|--------|-------------|
| `edit.bar.insertBefore` | Insert Bar Before | — | Insert an empty bar before the current bar. |
| `edit.bar.delete` | Delete Bar | — | Delete the current bar. Fails if the bar contains notes. |
| `edit.bar.setRepeatCount` | Set Repeat Count | read-write | Set the repeat count. |

### Voice

| Action ID | Name | Access | Description |
|-----------|------|--------|-------------|
| `edit.voice.getIsEmpty` | Get Is Empty | read-only | Whether the voice contains any beats. |
| `edit.voice.getBeatCount` | Get Beat Count | read-only | Number of beats in the voice. |

### Beat

| Action ID | Name | Access | Description |
|-----------|------|--------|-------------|
| `edit.beat.placeNote` | Place Note | — | Place a note at the current cursor position. Accepts a target value whose meaning depends on the track type (see below). |
| `edit.beat.insertRestAfter` | Insert Rest After | — | Insert a rest beat after the current position. |
| `edit.beat.setDuration` | Set Duration | read-write | Set beat duration: Whole, Half, Quarter, Eighth, Sixteenth, ThirtySecond, or SixtyFourth. |
| `edit.beat.setDots` | Set Dots | read-write | Set dot modifier: 0 (none), 1 (dotted), or 2 (double-dotted). |

**Place Note** accepts a _target value_ interpreted by the track type:

| Track type | Target value | Effect |
|------------|-------------|--------|
| String (tab) | Fret number | Places the fret on the current string and beat. Multi-digit frets (e.g. `13`) are supported. |
| Percussion | Articulation index | Places the mapped articulation on the current beat. |
| Staff (notation) | Staff line position | Places a note on the given staff line and beat. |

> **Articulation exclusivity:** Groups of articulations that share a physical instrument (e.g. closed/open hi-hat) or a staff line are _not_ mutually exclusive at the data level. This is consistent with AlphaTab and the `.gp` format. Users are responsible for semantic correctness.

### Note

| Action ID | Name | Access | Description |
|-----------|------|--------|-------------|
| `edit.note.setTie` | Set Tie | read-write | Set tie on the selected note (boolean). |
| `edit.note.setHarmonicType` | Set Harmonic Type | read-write | Set harmonic type. |
| `edit.note.getFret` | Get Fret | read-only | The fret number of the note. |

---

## History & Clipboard

| Action ID | Name | Description |
|-----------|------|-------------|
| `edit.undo` | Undo | Undo the last action. |
| `edit.redo` | Redo | Redo the last undone action. |
| `edit.copy` | Copy | Copy the current selection. |
| `edit.paste` | Paste | Paste the clipboard content at the cursor. |
| `edit.cut` | Cut | Cut the current selection to the clipboard. |

---

## View

| Action ID | Name | Description |
|-----------|------|-------------|
| `view.setSidebarVisible` | Set Sidebar Visible | Set sidebar visibility (boolean). |
| `view.setEditorMode` | Set Editor Mode | Set editor palette mode: Essentials or Advanced. |
<!-- | `view.toggleFps` | Toggle FPS Monitor | Show or hide the FPS diagnostics overlay. | -->

---

## File (Planned)

| Action ID | Name | Description |
|-----------|------|-------------|
| `file.open` | Open File | Open a score file from disk. |
