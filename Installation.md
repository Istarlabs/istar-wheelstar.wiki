# Installation

## Packages (Fedora)

`python3 Scripts/rpm.py build` builds two RPMs into `~/.cache/devscripts/rpm`:

| Package | Content |
|---|---|
| `istar-wheelstar` | The program, with the udev rule in `/usr/lib/udev/rules.d` - a packaged install needs no `pkexec` step |
| `istar-wheelstar-ets2-plugin` | The [[Telemetry Plugin]] for Euro Truck Simulator 2 / American Truck Simulator (optional) |

```bash
sudo dnf install ~/.cache/devscripts/rpm/istar-wheelstar-*.rpm
```

## From source

The save games and game archives are read by [istar-truckdata](https://github.com/Istarlabs/istar-truckdata), the
set-up shared by the Istarlabs KDE applications comes from [istar-common](https://github.com/Istarlabs/istar-common).
Both are git submodules:

```bash
git clone --recurse-submodules https://github.com/Istarlabs/istar-wheelstar.git
# in a clone made without them:
git submodule update --init --recursive
```

Dependencies on Fedora:

```bash
sudo dnf install cmake extra-cmake-modules gcc-c++ qt6-qtbase-devel qt6-qtdeclarative-devel \
    kf6-ki18n-devel kf6-kcoreaddons-devel kf6-kconfig-devel kf6-kcrash-devel kf6-kdbusaddons-devel \
    kf6-knotifications-devel kf6-kwindowsystem-devel kf6-kirigami-devel kf6-kirigami-addons-devel \
    kf6-kquickcharts-devel kf6-qqc2-desktop-style tomlplusplus-devel systemd-devel openssl-devel
```

A compiler with **C++26** support is needed (GCC 15 or newer). Optional:

- `qt6-qtbase-postgresql` - to keep the [[Driving Statistics]] in PostgreSQL
- `mingw64-gcc-c++` - to build the [[Telemetry Plugin]]

Build and install:

```bash
python3 Scripts/cpp.py build      # configure and build
python3 Scripts/cpp.py test       # the unit tests
python3 Scripts/cpp.py run        # start it from the build directory
python3 Scripts/cpp.py install    # into ~/.local
```

Plain CMake works just as well:

```bash
cmake -B build -DCMAKE_INSTALL_PREFIX=~/.local && cmake --build build && cmake --install build
```

## Switching from a source build to the package

A build in `~/.local` stays in front of the package. `python3 Scripts/cpp.py uninstall` removes it, and
`python3 Scripts/plugin.py remove` a plugin DLL copied by hand.

## After installing

- Plug in the wheel and start **Wheelstar** from the application menu.
- If the settings are greyed out or the program offers to install a udev rule, see [[Permissions]].
- For ETS2/ATS, install the [[Telemetry Plugin]].
