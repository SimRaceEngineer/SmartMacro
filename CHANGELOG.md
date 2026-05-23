# Changelog

All notable changes to SmartMacro are documented in this file.

## [1.0.0] — 2026-05-23

Initial public release.

### Macros
- Multi-step macro definitions (vJoy or keyboard output)
- Multiple triggers per macro (one macro, multiple wheels)
- Optional modifier "hold" button on every trigger
- Per-macro short tag for dashboard display
- Drag-and-drop reordering, duplicate, enable/disable, collapse cards
- Stable internal IDs so slot/dashboard bindings survive renames

### Macro Slots
- Group macros under a single slot with cycle order
- Trigger / Next / Previous bindings (each supports multiple wheel bindings)
- Live "Current macro" display per slot
- Fire counter with last-fired timestamp
- Bindable directly from SimHub Control Mapper / Controls panel via exposed actions

### Stand Config (Pit Reset)
- Snapshot the current BB / ABS / TC values at pit exit
- Single-button restore walks live values back to the recorded baseline
- Reads live values from SimHub properties (BrakeBias, ABSLevel, TCLevel, custom)
- Auto-fill for LMU defaults; output vJoy buttons auto-detected from Control Mapper

### Input handling
- 120 Hz background polling (works even with no game running)
- Handles up to 400 buttons per device (DirectInput / vJoy extended)
- Per-button loop guard when sharing vJoy devices for both input and output
- Auto-filter virtual devices when "vJoy input" mode is enabled
- Wheel button + Fn modifier combos supported

### Dashboard / SimHub integration
- Slot properties: name, current macro, tag, index, count, fire count, last fired
- Slot actions: Fire / Next / Prev
- SimHub property browser inside the Stand Config setup

### UI
- Dark theme with lime accent
- Collapsible sections (Stand Config, Macro Slots) — state persisted
- Scroll position preserved across edits
