# Driving Statistics

![Statistics page](https://raw.githubusercontent.com/Istarlabs/istar-wheelstar/master/docs/images/statistics.png)

With the [[Telemetry Plugin]] installed, Wheelstar keeps **one summary per drive**: duration, distance, maximum
speed, steering corrections, steering position over time, throttle and brake use, hard brakes, time per gear.

- **No samples** are stored, only these aggregates.
- A drive **shorter than 30 seconds** is not kept.

## Where it is kept

By default a local SQLite file: `~/.local/share/istar-wheelstar/statistics.sqlite`.

PostgreSQL instead, in `~/.config/istar-wheelstarrc`:

```ini
[Database]
DatabaseDriver=QPSQL
DatabaseHost=db.example.invalid
DatabasePort=5432
DatabaseName=wheelstar
DatabaseUser=wheelstar
```

- The password is **not** stored there: libpq reads it from `~/.pgpass`.
- Qt's driver is needed (Fedora: `qt6-qtbase-postgresql`).
- The tables are created on first use; columns added by later versions are added on their own.
- A drive that cannot be written (server out of reach) waits in
  `~/.local/share/istar-wheelstar/pending-sessions/` and is written the next time.

## Tables

| Table | Content |
|---|---|
| `sessions` | One row per drive, unique per game and start |
| `jobs` | Jobs from the telemetry and the save game, one row per delivery (see [[Jobs and Career]]) |
| `game_events` | Fines, tolls, ferries, trains |
| `repairs` | The repairs from the save game's profit log |
| `game_locale`, `game_locale_sources`, view `game_names` | The names of cities, companies and cargoes from the game's archives |

The rows are per game (ETS2 / ATS), not per game profile. Details:
[`docs/save-game-format.md`](https://github.com/Istarlabs/istar-wheelstar/blob/master/docs/save-game-format.md) and
[`docs/game-archives.md`](https://github.com/Istarlabs/istar-wheelstar/blob/master/docs/game-archives.md).
