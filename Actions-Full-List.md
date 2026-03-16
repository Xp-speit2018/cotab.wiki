# Actions — Full List

> **Auto-generated** — do not edit manually. Last updated: 2026-03-16

See [Actions](Actions) for a conceptual overview of the action system.

## Summary

| Category | Actions | CRDT Sync |
|----------|--------:|-----------|
| `edit.bar` | 3 | Yes |
| `edit.beat` | 24 | Yes |
| `edit.history` | 2 | Yes |
| `edit.note` | 16 | Yes |
| `edit.score` | 4 | Yes |
| `edit.staff` | 3 | Yes |
| `edit.track` | 6 | Yes |
| `navigation` | 8 | No |
| `playback` | 2 | No |
| `view` | 4 | No |
| **Total** | **72** | |

## `edit.bar` (CRDT)

| Action ID | Name | Description | Parameters |
|-----------|------|-------------|------------|
| `edit.bar.delete` | delete | — | *(none)* |
| `edit.bar.insertAfter` | insertAfter | — | *(none)* |
| `edit.bar.insertBefore` | insertBefore | — | *(none)* |

## `edit.beat` (CRDT)

| Action ID | Name | Description | Parameters |
|-----------|------|-------------|------------|
| `edit.beat.deleteNote` | deleteNote | — | *(none)* |
| `edit.beat.insertRestAfter` | insertRestAfter | — | `duration: number` |
| `edit.beat.insertRestBefore` | insertRestBefore | — | `duration: number` |
| `edit.beat.placeNote` | placeNote | — | `targetValue: number` |
| `edit.beat.setBrushType` | setBrushType | — | `value: number` |
| `edit.beat.setCrescendo` | setCrescendo | — | `value: number` |
| `edit.beat.setDeadSlapped` | setDeadSlapped | — | `value: boolean` |
| `edit.beat.setDots` | setDots | — | `value: number` |
| `edit.beat.setDuration` | setDuration | — | `value: number` |
| `edit.beat.setDynamics` | setDynamics | — | `value: number` |
| `edit.beat.setFade` | setFade | — | `value: number` |
| `edit.beat.setGolpe` | setGolpe | — | `value: number` |
| `edit.beat.setLegatoOrigin` | setLegatoOrigin | — | `value: boolean` |
| `edit.beat.setPickStroke` | setPickStroke | — | `value: number` |
| `edit.beat.setPop` | setPop | — | `value: boolean` |
| `edit.beat.setRest` | setRest | — | `value: boolean` |
| `edit.beat.setSlap` | setSlap | — | `value: boolean` |
| `edit.beat.setSlashed` | setSlashed | — | `value: boolean` |
| `edit.beat.setTap` | setTap | — | `value: boolean` |
| `edit.beat.setVibrato` | setVibrato | — | `value: number` |
| `edit.beat.setWahPedal` | setWahPedal | — | `value: number` |
| `edit.beat.setWhammyBarType` | setWhammyBarType | — | `value: number` |
| `edit.beat.toggleEmpty` | toggleEmpty | — | *(none)* |
| `edit.beat.togglePercussionArticulation` | togglePercussionArticulation | — | `gp7Id: number` |

## `edit.history` (CRDT)

| Action ID | Name | Description | Parameters |
|-----------|------|-------------|------------|
| `edit.redo` | redo | — | *(none)* |
| `edit.undo` | undo | — | *(none)* |

## `edit.note` (CRDT)

| Action ID | Name | Description | Parameters |
|-----------|------|-------------|------------|
| `edit.note.setAccent` | setAccent | — | `value: number` |
| `edit.note.setBendType` | setBendType | — | `value: number` |
| `edit.note.setDead` | setDead | — | `value: boolean` |
| `edit.note.setGhost` | setGhost | — | `value: boolean` |
| `edit.note.setHammerPull` | setHammerPull | — | `value: boolean` |
| `edit.note.setHarmonicType` | setHarmonicType | — | `value: number` |
| `edit.note.setLeftHandTapped` | setLeftHandTapped | — | `value: boolean` |
| `edit.note.setLetRing` | setLetRing | — | `value: boolean` |
| `edit.note.setOrnament` | setOrnament | — | `value: number` |
| `edit.note.setPalmMute` | setPalmMute | — | `value: boolean` |
| `edit.note.setSlideInType` | setSlideInType | — | `value: number` |
| `edit.note.setSlideOut` | setSlideOut | — | `value: number` |
| `edit.note.setStaccato` | setStaccato | — | `value: boolean` |
| `edit.note.setTie` | setTie | — | `value: boolean` |
| `edit.note.setTrill` | setTrill | — | `trillValue: number`, `trillSpeed: number` |
| `edit.note.setVibrato` | setVibrato | — | `value: number` |

## `edit.score` (CRDT)

| Action ID | Name | Description | Parameters |
|-----------|------|-------------|------------|
| `edit.score.setArtist` | setArtist | — | `value: string` |
| `edit.score.setMetadata` | setMetadata | — | `field: string`, `value: string` |
| `edit.score.setTempo` | setTempo | — | `tempo: number` |
| `edit.score.setTitle` | setTitle | — | `value: string` |

## `edit.staff` (CRDT)

| Action ID | Name | Description | Parameters |
|-----------|------|-------------|------------|
| `edit.staff.setCapo` | setCapo | — | `trackIndex: number`, `staffIndex: number`, `capo: number` |
| `edit.staff.setTransposition` | setTransposition | — | `trackIndex: number`, `staffIndex: number`, `semitones: number` |
| `edit.staff.setTuning` | setTuning | — | `trackIndex: number`, `staffIndex: number`, `tuningValues: string` |

## `edit.track` (CRDT)

| Action ID | Name | Description | Parameters |
|-----------|------|-------------|------------|
| `edit.track.add` | add | — | `presetId: string` |
| `edit.track.delete` | delete | — | `trackIndex: number` |
| `edit.track.setName` | setName | — | `trackIndex: number`, `name: string` |
| `edit.track.setProgram` | setProgram | — | `trackIndex: number`, `program: number` |
| `edit.track.setShortName` | setShortName | — | `trackIndex: number`, `shortName: string` |
| `edit.track.setVisible` | setVisible | — | `trackIndex: number`, `visible: boolean` |

## `navigation`

| Action ID | Name | Description | Parameters |
|-----------|------|-------------|------------|
| `nav.moveDown` | moveDown | — | *(none)* |
| `nav.moveUp` | moveUp | — | *(none)* |
| `nav.nextBar` | nextBar | — | *(none)* |
| `nav.nextBeat` | nextBeat | — | *(none)* |
| `nav.nextStaff` | nextStaff | — | *(none)* |
| `nav.prevBar` | prevBar | — | *(none)* |
| `nav.prevBeat` | prevBeat | — | *(none)* |
| `nav.prevStaff` | prevStaff | — | *(none)* |

## `playback`

| Action ID | Name | Description | Parameters |
|-----------|------|-------------|------------|
| `playback.setPlaying` | setPlaying | — | `value: boolean` |
| `playback.stop` | stop | — | *(none)* |

## `view`

| Action ID | Name | Description | Parameters |
|-----------|------|-------------|------------|
| `view.setEditorMode` | setEditorMode | — | `mode: enum(essentials, advanced)` |
| `view.setShowSnapGrid` | setShowSnapGrid | — | `show: boolean` |
| `view.setSidebarVisible` | setSidebarVisible | — | `value: boolean` |
| `view.setZoom` | setZoom | — | `zoom: number` |
