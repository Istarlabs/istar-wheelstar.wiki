# Command Line and Steam

```bash
istar-wheelstar                               # the window
istar-wheelstar --list                        # connected wheels
istar-wheelstar --range 540 --ff-gain 80      # apply and exit
istar-wheelstar -p rally -g -- game --args    # load a profile, start the game, quit with it
```

## Options

| Option | Meaning |
|---|---|
| `--list` | List the connected wheels and exit |
| `--device <path>` | Which wheel (`/dev/input/eventN`); default: the first one |
| `-p`, `--profile <name>` | Load a [[profile|Profiles]] |
| `-g`, `--gui` | Open the window even though settings or a command were given |
| `--mode <mode>` | Emulation mode |
| `--range <degrees>` | Rotation range |
| `--combine-pedals <0-2>` | Combine pedals |
| `--autocenter <0-100>` | Autocentre strength |
| `--ff-gain <0-100>` | Force feedback gain |
| `--spring-level`, `--damper-level`, `--friction-level <0-100>` | Effect gains |
| `--ffb-leds` / `--no-ffb-leds` | FFB meter on the LEDs |
| `--center-wheel` / `--no-center-wheel` | Centre the wheel first |
| `--start-manually` / `--no-start-manually` | Companion mode: wait for a click before starting the command |
| `--debug` | Debug output |
| `-h`, `--help` / `-v`, `--version` | |

Options given together with `-p` override the profile's values. Settings or a command without `-g` mean *apply
and exit*, no window. With neither, the window opens. `--device` and `--debug` alone do not count as settings.

## Companion mode

Everything after the first positional argument is the **command**, options included, so a game's own options are
not mistaken for Wheelstar's. Wheelstar applies the profile, starts the command, and quits when it ends.

## Steam launch options

```
istar-wheelstar -p myprofile -g -- %command%
```

for the package (`/usr/bin`). A build installed into `~/.local` needs the full path:

```
~/.local/bin/istar-wheelstar -p myprofile -g -- %command%
```

A Plasma session (and Steam started from it) does not have `~/.local/bin` in its `PATH`.

## One instance per session

Wheelstar runs once per session. A second launch - a game started from Steam while the window is open - hands its
profile, settings and command to the running window and raises it, instead of a second process driving the same
wheel.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Done |
| 1 | No wheel, no permission, unknown profile, or the command could not be started |
| 2 | An option that takes a number got something else |
