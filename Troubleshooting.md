# Troubleshooting

### The settings are greyed out / "You don't have the required permissions"

The udev rule is missing. See [[Permissions]]; replug the wheel afterwards.

### The wheel is not listed

- `istar-wheelstar --list` - is it there at all?
- Is it one of the [[Supported Wheels]]? Other vendors are not supported.
- Is the [new-lg4ff](https://github.com/berarma/new-lg4ff) driver installed and loaded?

### A game resets autocentre or other settings

Some games (SDL) change settings when they open the wheel. Use the global shortcut *Apply the settings to the
wheel again* (see [[Wheel Buttons and Shortcuts]]).

### The overlay is not on top (Wayland)

On Wayland the compositor decides. In KDE Plasma add a window rule: *System Settings > Window Management > Window
Rules*, window class `istar-wheelstar`, *Keep above other windows*.

### Steam launch options do nothing

A build in `~/.local` is not in Steam's `PATH`: use `~/.local/bin/istar-wheelstar ...`. See
[[Command Line and Steam]].

### No telemetry from ETS2/ATS

1. `istar-wheelstar-ets2-plugin status` - is the DLL in `bin/win_x64/plugins/`, and up to date?
2. Was the game started **after** installing it? Plugins load at game start.
3. Plugin and application must be the **same version**; upgrade both.
4. *old link* in `status`: a symlink from an older install, which the game cannot follow inside Proton - run `link`.

### Statistics are not written to PostgreSQL

- `qt6-qtbase-postgresql` installed?
- Password in `~/.pgpass`?
- Drives that could not be written wait in `~/.local/share/istar-wheelstar/pending-sessions/` and are retried.

### Debug output

```bash
istar-wheelstar --debug
```

Crashes go to DrKonqi, KDE's crash handler.
