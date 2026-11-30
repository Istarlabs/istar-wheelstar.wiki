# Permissions

The driver's settings live in sysfs (`range`, `gain`, `autocenter`, `alternate_modes`, `combine_pedals`,
`spring_level`, `damper_level`, `friction_level`, `ffb_leds`, `peak_ffb_level`, the LEDs) and belong to root. The
udev rule `99-logitech-wheel-perms.rules` (Oversteer's file, unchanged) makes them writable when a known wheel is
plugged in.

| Installed as | The rule |
|---|---|
| RPM package | In `/usr/lib/udev/rules.d/` - nothing to do |
| From source | The program notices the files are not writable and offers to copy the rule from `data/udev/` into `/etc/udev/rules.d` through `pkexec` |

The check can be turned off in the preferences (`CheckPermissions` in `~/.config/istar-wheelstarrc`).

By hand:

```bash
sudo cp data/udev/99-logitech-wheel-perms.rules /etc/udev/rules.d/
sudo udevadm control --reload && sudo udevadm trigger
```

Then unplug and replug the wheel.
