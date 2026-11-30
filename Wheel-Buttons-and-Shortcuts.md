# Wheel Buttons and Shortcuts

![Tools page](https://raw.githubusercontent.com/Istarlabs/istar-wheelstar/master/docs/images/tools.png)

## Range from the wheel

With *use buttons* on (`use_buttons` in the profile), the wheel's own buttons change the rotation range while
driving. Set them up on the *Tools* page:

- **Toggle buttons**: a combination held together to grab the wheel away from the game, and to release it again.
- **Range buttons**: one each for 270°, 360°, 540°, 900°, +10°, -10°, +90° and -90°; any of them may stay unassigned.

The assignment is kept in `~/.config/istar-wheelstarrc`, group `[WheelButtons]`. Stopping the setup halfway keeps
the previous assignment.

## Overlay

An always-on-top window with the current range (`range_overlay`: never / always / auto) and an FFB clipping meter
(`ffb_overlay`). On Wayland, staying on top is the compositor's call - see [[Troubleshooting]].

The FFB meter can also be shown on the wheel's LEDs (`ffb_leds`), on wheels that have them.

## Global shortcuts

Three actions work while a game has the focus. They come **without keys** - assign them in *System Settings >
Keyboard > Shortcuts > Wheelstar*:

| Action | What it does |
|---|---|
| Apply the settings to the wheel again | A game that opens the wheel resets some settings (SDL turns autocentre off); this puts them back |
| Next profile | Loads the next profile in the list, wrapping round |
| Previous profile | Loads the previous one |

A notification says what happened, as the window is not in view then.

## Tray icon

Closing the window keeps Wheelstar running in the system tray. A click brings the window back, the context menu
switches profiles, and the icon turns with the real wheel.

## Notifications

Plasma notifications when a wheel is plugged in or out and when the companion command fails. They can be
configured in *System Settings > Notifications > Applications > Wheelstar*.
