# Wheelstar

A steering wheel manager for Linux with a KDE look: a C++26 / Qt 6 / Kirigami port of
[Oversteer](https://github.com/berarma/oversteer) by Bernat Arlandis, for **Logitech wheels** on the
[new-lg4ff](https://github.com/berarma/new-lg4ff) driver - plus driving statistics, jobs and career for
**Euro Truck Simulator 2** and **American Truck Simulator**.

![The wheel page](https://raw.githubusercontent.com/Istarlabs/istar-wheelstar/master/docs/images/controls.png)

It configures what the wheel's driver exposes - it is not a driver.

## Getting started

1. [[Installation]] - packages or a build from source
2. [[Permissions]] - why the program may ask for `pkexec` once
3. [[Supported Wheels]] - which models are known, and which one is tested
4. [[Profiles]] - settings per game, Oversteer's profiles imported
5. [[Command Line and Steam]] - apply a profile and start a game from Steam's launch options

## The wheel

- [[Profiles]] - the TOML format and every key
- [[Wheel Buttons and Shortcuts]] - range from the wheel, overlay, global shortcuts, tray icon
- [[Hardware Tests]] - minimum force, linearity, step response

## Truck simulators

- [[Telemetry Plugin]] - the DLL that sends the game's telemetry to Wheelstar
- [[Driving Statistics]] - what is kept per drive, SQLite or PostgreSQL
- [[Jobs and Career]] - jobs, routes, career, company, repairs from the save game

## More

- [[Troubleshooting]]
- [[Contributing]] - code layout, tests, translations

The [README](https://github.com/Istarlabs/istar-wheelstar/blob/master/README.md) has all screenshots and the list
of what differs from Oversteer.
