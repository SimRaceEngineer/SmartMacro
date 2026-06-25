# Changelog

All notable changes to SmartMacro are documented in this file.

## [1.3.0] — 2026-06-25

- **Multi-wheel roles.** A trigger bound to a Control Mapper role (e.g. "F1 DRY ENTRY") now fires from **any wheel that maps the same role**, each honouring its own Fn buttons/latch groups — no need to add a trigger per wheel. Matching is additive, so a wheel mapped/connected later is recognised immediately with no re-binding.
- **Robust device matching.** A trigger matches its wheel by GUID **or product name**, and the Fn-latch is read on the live polling device — so triggers keep working after a SimHub restart / wheel reconnect even when DirectInput reassigns the device's InstanceGuid (which previously made an Fn-combo trigger silently stop firing).
- Trimmed the per-press diagnostic logging now that Fn-latch firing is confirmed; kept the Fn-map / latch / fire / "blocked" lines in `%AppData%\SmartMacro\diag.log` for support.

## [1.2.1] — 2026-06-25

- Diagnostics for Fn-latch triggers now go to the SimHub log (`[SmartMacro] …`): Fn-map build result per device, latch changes, and "button matched but blocked" reasons — so a non-firing combo can be traced. Fn-map matching also tries the device InstanceName, not just ProductName.

## [1.2.0] — 2026-06-25

### Fn-latch combos fire straight from the wheel
- SmartMacro now reads the **input** side of the Control Mapper config (physical button + Fn) and **replicates the Fn-latch itself**, so a "FN10 + button 13" combo fires the macro directly from the wheel — no vJoy round-trip. This is what makes roles above vJoy's 128-button limit (e.g. "F1 DRY ENTRY" = #244) actually work as triggers.
- The **"pick Control Mapper role…"** dropdown now binds the role's *physical* input when it exists (wheel button + Fn latch group), falling back to the vJoy output button only when there's no physical mapping. Trigger shows e.g. `F1 DRY ENTRY · Mustang GT3 by VPG btn13 + FN10 latch g2  ✓ direct`.
- Latch groups are tracked per device+group from `PressType` (≥10 → latching group = PressType−9; momentary Fn = must be held).

## [1.1.0] — 2026-06-25

### Control Mapper role recognition
- Triggers now show their **SimHub Control Mapper function name** (e.g. "F1 DRY ENTRY") instead of a bare "vJoy button N", resolved live from the Output Mapping (`ControlMapperPlugin.GeneralSettingsV2.json`).
- New **"pick Control Mapper role…" dropdown** on every macro trigger: choose a function by name (type the first letters to jump to it) instead of pressing the button. Binds the macro straight to that vJoy button. Slot bindings show role names too.
- Trigger labels use the 1-indexed button number that matches Control Mapper (button + 1), and flag buttons above 128 with a "⚠ vJoy can't deliver this" warning.

### Direct SimHub action per macro
- Each macro is now exposed as a bindable SimHub action **`Macro{N}.Fire`** (N = position). Bind any Control Mapper input — including an Fn-latch + button combo — directly to it, with no vJoy round-trip. This is the only reliable path for roles numbered above vJoy's 128-button hard limit (e.g. "F1 DRY ENTRY" = #244). Each macro card shows its action name.

### Fixes
- Control Mapper config path is resolved across SimHub / SimHub2 install layouts.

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
