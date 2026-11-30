# Telemetry Plugin

Euro Truck Simulator 2 and American Truck Simulator load telemetry plugins (the SCS Telemetry SDK). Wheelstar's
plugin sends the game, speed, gear, the steering and pedals as the simulation uses them, the odometer, fuel, wear
and the game's events (jobs, fines, tolls, ferries, trains) to the running Wheelstar. That feeds:

- the live inputs on the wheel page, next to what the wheel itself reports
- the [[Driving Statistics]]
- the jobs on the [[Jobs and Career]] pages

Steam runs the **Windows** build of the games through Proton, so the plugin is a Windows DLL.

## With the package

`istar-wheelstar-ets2-plugin` copies `wheelstar_telemetry.dll` into `<game>/bin/win_x64/plugins/` of every copy of
both games in the Steam libraries (native and Flatpak Steam), for every user, on install and upgrade.

```bash
istar-wheelstar-ets2-plugin status    # what each copy of the games has
istar-wheelstar-ets2-plugin link      # copy it in (a game installed after the package needs this once)
istar-wheelstar-ets2-plugin unlink    # take it out again
```

A **copy**, not a symlink: Proton runs inside the Steam Linux Runtime container, whose `/usr` is not the system's,
so a link into `/usr/share` points nowhere for the game. A DLL the package did not put there (a build of your own)
is left alone.

## From source

Needs mingw-w64 (Fedora: `sudo dnf install mingw64-gcc-c++`):

```bash
python3 Scripts/plugin.py install     # build it and copy it to <game>/bin/win_x64/plugins/
python3 Scripts/plugin.py remove      # take it out again
```

The game folder is `[plugin] game_directory` in `Scripts/project.toml`, or `WHEELSTAR_GAME_DIR`.

## In the game

The game loads plugins **when it starts**. With a plugin present it shows a message about the advanced SDK
features **at every start** - that is normal, confirm it.
Wheelstar shows the telemetry as soon as the simulation runs; three seconds without data and it counts the game as
gone.

## How it talks

UDP on the loopback interface, port **40540** - nothing leaves the machine. Two fixed-size datagrams, defined in
[`plugin/telemetry_packet.h`](https://github.com/Istarlabs/istar-wheelstar/blob/master/plugin/telemetry_packet.h):

| Datagram | Magic | Sent |
|---|---|---|
| `Packet` (88 bytes) | `OVST` | Every simulation frame |
| `Event` (748 bytes) | `OVEV` | Job taken, delivered, cancelled; fine; toll; ferry; train |

Plugin and application are built from one source and speak one protocol version (currently 3); a datagram of
another version is ignored. **Update both together.**

The SCS SDK headers in `third_party/scs-sdk/` are SCS Software's, under their own licence.
