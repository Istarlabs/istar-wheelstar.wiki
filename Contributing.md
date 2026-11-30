# Contributing

Issues and pull requests: <https://github.com/Istarlabs/istar-wheelstar>. Wheel reports are especially welcome -
only the G923 (PlayStation/PC) is tested.

## Layout

| Folder | Content |
|---|---|
| `src/device` | Wheel detection, sysfs settings, the known models |
| `src/settings` | Profiles (TOML, Oversteer's INI) |
| `src/hardwaretest` | The three FFB tests and their signal analysis |
| `src/telemetry` | UDP receiver for the plugin |
| `src/statistics` | Drive summaries, jobs, the database (SQLite / PostgreSQL) |
| `src/savegame` | Wheelstar's side of istar-truckdata |
| `src/ui` | Controllers exposed to QML (`Wheelstar.telemetry`, `Wheelstar.statistics`, ...) |
| `src/qml` | Kirigami pages |
| `plugin` | The Windows telemetry DLL (mingw-w64) and the wire format both sides share |
| `external` | istar-truckdata, istar-common (git submodules) |
| `po` | Translations |
| `tests` | Unit tests |

## Build and test

```bash
python3 Scripts/cpp.py build
python3 Scripts/cpp.py test
```

`.clang-format` and `.clang-tidy` are in the repository root. See [[Installation]] for the dependencies.

## Translations

The English text is the `i18n()` argument; the catalogue `po/istar-wheelstar.pot` is generated from the source,
never edited by hand.

```bash
python3 Scripts/i18n.py status    # how far each language is
python3 Scripts/i18n.py extract   # regenerate the .pot from the source
python3 Scripts/i18n.py update    # merge it into po/<lang>/istar-wheelstar.po
```

Oversteer's translations (ca, de, es, fi, gl, hu, pl, ru, tr) were taken over where the English text is the same.
About 170 of the roughly 410 strings are Oversteer's; the rest (statistics, jobs, career, preferences) are new and
translated into **German** only so far. Translations into other languages are welcome: edit
`po/<lang>/istar-wheelstar.po` and open a pull request.

## Licence

GPL-3.0-or-later, as Oversteer. istar-truckdata is LGPL-3.0-or-later, istar-common MIT, the SCS SDK headers are
under SCS Software's licence.
