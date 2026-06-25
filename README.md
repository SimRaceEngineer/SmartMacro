# SmartMacro for SimHub — create macros directly in SimHub

[![Support on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/simrace)

**Build your macros directly in SimHub and trigger them straight from your Control Mapper functions** — one press fires a whole sequence of car adjustments.

SmartMacro is a SimHub plugin that lets you press a single button on your wheel and have it execute a configurable sequence of virtual button or keyboard presses — perfect for compound car adjustments like "shift brake bias back 4 clicks + ABS down 3 clicks + TC up 3 clicks for a slow corner" with one tap.

---

## Features

### 🆕 Trigger from your SimHub Control Mapper functions
- Bind a macro to a **Control Mapper role by name** (e.g. "F1 DRY ENTRY") — pick it from a dropdown, no button-hunting
- **Fn-latch combos fire straight from the wheel** (e.g. `FN10 + button`): SmartMacro reproduces SimHub's Fn latch, so your combos work **even beyond vJoy's 128-button limit**
- **Multi-wheel** — the same role fires the macro from any wheel that maps it, each with its own Fn buttons
- Or bind each macro as a native SimHub action (`SmartMacro.Macro1.Fire`, …) directly in Control Mapper

### 🎯 Multi-step macros
- Define a sequence of vJoy button presses (or keyboard keys) on a single trigger
- Per-step repeat count + delay
- Multiple triggers per macro (bind the same macro to several wheels)
- Live fire counter shows progress in real time

### 🎚️ Macro Slots (cycle through macros on one button)
- Group several macros under one slot (e.g. "Slow corner entry — GT3 / LMP / Hypercar")
- One Next / Previous button cycles through the slot's macro list
- The current selection is exposed as a SimHub property — display it on your dash
- Slot triggers can be bound directly via SimHub actions (`SmartMacro.Slot0.Fire`, `.Next`, `.Prev`) for wheel-independent setups

### 🏁 Stand Config (snapshot + restore)
- Record your reference baseline at pit exit (Brake Bias, ABS level, TC level, etc.)
- A single button later walks the live values back to the recorded baseline
- Reads live values directly from SimHub properties — no manual counting

### Multi-wheel support
- Polls every connected DirectInput device (physical wheels AND vJoy / Bridge / ViGEm virtual joysticks)
- Per-button loop guard prevents SmartMacro from triggering itself when sharing a vJoy device for both input and output
- Optional "modifier hold" (e.g. Fn + button) on every binding

### Dashboard integration
- Each slot publishes: current macro name, short tag, fire count, last fired, total options
- Useful properties for Dash Studio: `SmartMacro.Slot0.CurrentMacroTag`, `SmartMacro.Slot0.FireCount`, ...

---

## Installation

1. Download the latest `SmartMacro.dll` from the [Releases](../../releases) page
2. Copy it into your SimHub installation folder:
   `C:\Program Files (x86)\SimHub\` (or wherever your SimHub is installed)
3. Restart SimHub
4. The plugin shows up under **Additional plugins → SmartMacro**, enable it
5. Open the SmartMacro page from the left menu to configure

> Requires SimHub 9.x and .NET Framework 4.8.
> vJoy driver required if you want to use vJoy as macro output.

---

## Quick start

1. **Create a macro**: click **+ Add Macro**, pick the vJoy button to repeat (auto-named from your Control Mapper Output Mapping), set repeat count and delay
2. **Add a trigger**: click **🎯 Learn** under TRIGGERS, then press the wheel button you want to fire the macro
3. **Test it**: click **▶ Test (fire full macro)** to verify the press count is visible in vJoy Monitor
4. **Use it in-game**: pressing the bound wheel button now fires the macro

For slot-based cycling and Stand Config, see the dedicated sections inside the plugin UI (each section has a chevron to expand/collapse).

---

## SimHub properties exposed

Per slot (0–15):

| Property | Type | Description |
|---|---|---|
| `SmartMacro.Slot{i}.Name` | string | Slot name |
| `SmartMacro.Slot{i}.CurrentMacro` | string | Full name of currently selected macro |
| `SmartMacro.Slot{i}.CurrentMacroTag` | string | Short tag (or full name if no tag set) |
| `SmartMacro.Slot{i}.CurrentIndex` | int | 1-based index in the slot's macro list |
| `SmartMacro.Slot{i}.OptionCount` | int | Total macros in the slot |
| `SmartMacro.Slot{i}.FireCount` | int | How many times the slot has fired |
| `SmartMacro.Slot{i}.LastFired` | string | `MacroName @ HH:mm:ss` of the last fire |

## SimHub actions exposed

Per slot (0–15) — bindable from Control Mapper output or SimHub Controls panel:

| Action | Effect |
|---|---|
| `SmartMacro.Slot{i}.Fire` | Fire the currently selected macro |
| `SmartMacro.Slot{i}.Next` | Cycle to the next macro in the slot |
| `SmartMacro.Slot{i}.Prev` | Cycle to the previous macro |

---

## License

All Rights Reserved. The binary is provided as-is for personal use. Redistribution or reverse engineering is not authorized.

## Support

Open an issue on this repo for bug reports or feature suggestions.

If SmartMacro saves you time on the wheel, you can support development here:

[![Support on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/simrace)
