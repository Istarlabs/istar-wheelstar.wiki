# Jobs and Career

| | |
|---|---|
| ![Jobs](https://raw.githubusercontent.com/Istarlabs/istar-wheelstar/master/docs/images/jobs.png) | ![Routes](https://raw.githubusercontent.com/Istarlabs/istar-wheelstar/master/docs/images/routes.png) |
| **Jobs**: truck and bus, with the details of each | **Routes**: the same jobs grouped by route, with distance and revenue |
| ![Career](https://raw.githubusercontent.com/Istarlabs/istar-wheelstar/master/docs/images/career.png) | |
| **Career**: experience, money, distances, records, and every offence the game noticed, fined and was paid for | |

## Where the data comes from

| Source | What |
|---|---|
| [[Telemetry Plugin]] | Jobs as they are taken and delivered, fines, tolls, ferries, trains - live, while driving |
| The **save game** | The delivery log and the bus job log, the career, the company, the profit log (repairs) |
| The game's **archives** | The names of cities, countries, companies and cargoes in every language the game has |

Save games and archives are read by [istar-truckdata](https://github.com/Istarlabs/istar-truckdata) from your own
installation in the Steam libraries - no game data is shipped with Wheelstar.

## One job, one row

A delivery recorded by the telemetry and the same delivery read from the save game are one row: jobs are told apart
by game, in-game end time, companies and cargo, and two records up to 60 in-game minutes apart count as the same
job.

## Names in your language

City, company and cargo names follow the application's language: first the game's own translation, then the name
the telemetry recorded, then the thing's native name. The archives are read again only after an update of the game
or a DLC (about half a second at start).

## Repairs

The game's profit log keeps repairs for a few in-game days only. Each time Wheelstar reads the save game (the career
and company pages do), it keeps the repairs it finds, so the company page's *Finances* can add them up. Opening the
career every few in-game days misses none.

## Export

The career page exports the whole save game as a **readable text dump** or as **JSON**.
