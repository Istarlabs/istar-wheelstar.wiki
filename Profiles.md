# Profiles

![Profiles](https://raw.githubusercontent.com/Istarlabs/istar-wheelstar/master/docs/images/profiles.png)

A profile holds the wheel's settings for one game or one kind of driving. Profiles are TOML files in
`~/.config/istar-wheelstar/profiles/<name>.toml`. They are created, renamed, exported and imported on the
*Profiles* page, switched from the tray icon's menu, and loaded from the [[command line|Command Line and Steam]]
with `-p <name>`.

## Keys

The key names are Oversteer's, so a profile reads the same in both programs. Every key is optional: a missing key
leaves that setting as it is on the wheel.

| Key | Type | Meaning |
|---|---|---|
| `mode` | string | Emulation mode, one of the driver's `alternate_modes` (e.g. `G29`, `DFP`) |
| `range` | int | Rotation range in degrees, 40 up to the wheel's maximum |
| `ff_gain` | int | Overall force feedback gain, 0-100 |
| `autocenter` | int | Autocentre strength, 0-100 |
| `combine_pedals` | int | 0 separate; 1 throttle and brake on one axis; 2 the same with the clutch |
| `spring_level` | int | Spring effect gain, 0-100 |
| `damper_level` | int | Damper effect gain, 0-100 |
| `friction_level` | int | Friction effect gain, 0-100 |
| `ffb_leds` | bool | FFB meter on the wheel's LEDs |
| `ffb_overlay` | bool | FFB clipping meter in the overlay |
| `range_overlay` | string | Range in the overlay: `never`, `always`, or `auto` (only while it is changed with the wheel buttons) |
| `use_buttons` | bool | Wheel buttons change the range (see [[Wheel Buttons and Shortcuts]]) |
| `center_wheel` | bool | Centre the wheel when the profile is applied |
| `start_app_manually` | bool | Companion mode: wait for a click instead of starting the command at once |
| `[button_notes]` | table | Your own labels for the wheel's buttons, by button number |

Example:

```toml
mode = "G29"
range = 540
ff_gain = 80
autocenter = 0
spring_level = 100
damper_level = 100
friction_level = 100
ffb_leds = true
range_overlay = "auto"
use_buttons = true

[button_notes]
4 = "Horn"
5 = "Retarder"
```

A range larger than the wheel's maximum (a profile from another wheel) is clamped to what the wheel can do.

## Oversteer's profiles

On the first start, Oversteer's profiles in `~/.config/oversteer/profiles/*.ini` are converted once. Importing a
profile accepts both formats, `.toml` and Oversteer's `.ini`.

## Changing the mode

Switching the emulation mode makes the wheel reconnect as another USB device. The window waits for it to come back
and applies the remaining settings then. On the command line, run the command a second time once the wheel is back.

## The application's own preferences

Language, permission check, wheel button assignment, window size and position are not part of a profile; they are
KConfig, in `~/.config/istar-wheelstarrc`.
