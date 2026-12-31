# ZAH Flight Board Archive

[![Board readings](https://github.com/airpor-ir/zah-archive/actions/workflows/poll.yml/badge.svg?branch=main)](https://github.com/airpor-ir/zah-archive/actions/workflows/poll.yml)
[![Last reading](https://img.shields.io/github/last-commit/airpor-ir/zah-archive?path=readings&label=last%20reading)](https://github.com/airpor-ir/zah-archive/commits/main/readings)
[![All airports on Hugging Face](https://img.shields.io/badge/Hugging%20Face-all%20airports-FFD21E?logo=huggingface)](https://huggingface.co/datasets/P14H/iran-flight-boards)
[![All airports on Kaggle](https://img.shields.io/badge/Kaggle-all%20airports-20BEFF?logo=kaggle)](https://www.kaggle.com/datasets/erfanzadeh/iran-flight-boards)
[![Board data: CC BY 4.0](https://img.shields.io/badge/board%20data-CC%20BY%204.0-lightgrey)](#license)
[![Code: MIT](https://img.shields.io/badge/code-MIT-blue)](LICENSE)

This repository archives the flight board of Zahedan International Airport (ZAH, OIZH), Iran, as published at
[https://fids.airport.ir/109/](https://fids.airport.ir/109/). A GitHub Actions workflow reads the board every 10 minutes and commits every change.

The board only shows the flights of these days and keeps no history: there is no way to ask it for an earlier day. This
repository is that history.

It is one of the [archives of Iran's airports](https://github.com/airpor-ir). They share their code, which is in
[airpor-ir/archiver](https://github.com/airpor-ir/archiver), and their file formats. The archive of Imam Khomeini
Airport is [erfnzdeh/ika-archive](https://github.com/erfnzdeh/ika-archive), at [airpor.ir](https://airpor.ir/).

**RSS:** [feed.xml](https://airpor-ir.github.io/zah-archive/feed.xml) has every delay, cancellation and time change, and
[feeds/listed.xml](https://airpor-ir.github.io/zah-archive/feeds/listed.xml) every newly listed flight. [feeds/live.xml](https://airpor-ir.github.io/zah-archive/feeds/live.xml) has one
item for each disrupted flight that changes with the flight, for bots that edit their posts. There is also a feed for
each flight number, airline and airport; [feeds/index.json](https://airpor-ir.github.io/zah-archive/feeds/index.json) lists them. The feeds appear with
the first flight on the board.

## Structure

```text
├── gregorian
│   └── {year}
│       └── {month}
│           ├── full -> every day in that month
│           └── {day}
├── jalali -> the same files under their Jalali dates
├── readings
│   ├── gregorian/{year}/{month}/{day} -> every reading made on that day
│   └── jalali/{year}/{month}/{day}
└── aircraft
    ├── gregorian/{year}/{month}/{day} -> the aircraft of that day's flights
    └── jalali/{year}/{month}/{day}
```

A directory appears with its first file: an airport without flights so far only has `readings`.

### `{year}/{month}/{day}` file model

A day file holds the flights **scheduled** on that day. A flight delayed past midnight stays in the day it was
scheduled for.

```text
{
  "arrivals": {
    "{id}": {
      "flight_number": <string>,           // ICAO-style, e.g. "IRM1051"
      "airline": {"en": <string>, "fa": <string>},
      "airport": {"en": <string>, "fa": <string>},   // where the flight comes from
      "flight_type": <string>,             // "domestic" or "international"
      "scheduled": <datetime>,
      "estimated": <datetime>,
      "actual": <datetime>,
      "dispatch_status": {"en": <string>, "fa": <string>},  // "On Time", "Delayed", "Cancelled", "Arrived", "Departed"
      "remark": {"en": <string>, "fa": <string>},           // "Check-in Now", "Boarding", "Baggage Claim", ...
      "board_status": {"en": <string>, "fa": <string>},     // the status as the board words it
      "belt": <string>,                    // baggage belt
      "board_registration": <string>,      // the tail number, if the board shows one
      "board_aircraft": <string>,          // the aircraft type, as the board writes it
      "first_seen": <timestamp>,
      "last_seen": <timestamp>,            // null while the flight is on the board
      "gone_at": <timestamp>,              // null while the flight is on the board
      "history": [<change>, ...]
    }
  },
  "departures": {
    "{id}": {
      ...the same fields, without "belt", and "airport" is the destination, plus:
      "gate": <string>,
      "check_in_text": <string>,           // check-in counters, e.g. "5-6"
      "id_control": <string>               // the ID control lanes
    }
  }
}
```

- Every `<datetime>` is Tehran local time without an offset: `2026-12-30T15:00:00`. The board gives the estimated and
  actual times without a date; they get the one nearest to the scheduled time.
- `first_seen`, `last_seen` and `gone_at` are readings of the board, as Tehran time with its offset:
  `2026-12-30T15:01:19+03:30`. At the first reading that no longer shows a flight, `gone_at` is set to that reading and
  `last_seen` to the reading before it.
- An empty value, or one this board does not have, is `null`.

### History

Each time a reading differs from the stored state of a flight, the difference is appended to its `history`:

```json
{
  "at": "2026-12-30T15:41:02+03:30",
  "changes": {
    "estimated": [null, "2026-12-30T16:25:00"],
    "dispatch_status": [{"en": "On Time", "fa": "طبق برنامه"}, {"en": "Delayed", "fa": "تاخیردارد"}]
  }
}
```

Each change is `[old, new]`, so the state of a flight at any reading can be rebuilt. A flight that comes back to the
board after it was marked as gone gets a change that sets `last_seen` and `gone_at` back to `null`.

### Readings

`readings/{calendar}/{year}/{month}/{day}` lists every successful reading made on that day, oldest first, one JSON
object per line: `{"at": "2026-12-30T15:04:28+03:30", "arrivals": 23, "departures": 12}`. It shows how often the board
was really read, and its last line how fresh the archive is.

A reading that shows less than half of the flights of the one before it is not trusted to mark the missing flights
as gone, since the site may have answered with part of the board. The next reading decides.

### Aircraft

`aircraft/{calendar}/{year}/{month}/{day}` has the same keys as the day file and says which aircraft flew a flight:

```text
"{id}": {
  "flight_number": <string>,
  "registration": <string>,                // the tail number, e.g. "EP-MOH"
  "type": <string>,                        // ICAO type code; null if unknown
  "icao24": <string>,                      // the transponder's address; null if unknown
  "tracked_from": <timestamp>,             // when it was heard with this flight number; null if a board named it
  "tracked_to": <timestamp>,
  "sources": [<string>]                    // "board THR", "adsb.lol", "flightradar24"
}
```

- **Mehrabad's board** names the aircraft of nearly every flight that is done, so flights to and from Tehran are known
  from there. The two boards' records of a flight are matched by number, airports and times.
- **[adsb.lol](https://www.adsb.lol/)** and **[Flightradar24](https://www.flightradar24.com/)** heard some of the others.
  They are read once a day for all archives by [airpor-ir/archiver](https://github.com/airpor-ir/archiver).
- A flight that is missing was not named by either. Nothing is guessed from the schedule or the return flight.

## Files

Every night (after 00:10 Tehran time) the daily workflow publishes these release files, if there were flights:

- `flights.csv`: one row per flight, in its last state
- `changes.csv`: one row per changed value (`direction, id, date, flight_number, at, field, from, to`)
- `aircraft.csv`: one row per flight whose aircraft is known (`direction, id, date, flight_number, registration,
  aircraft_type, icao24, tracked_from, tracked_to, sources`; several `sources` are separated by `;`). It is a file of its
  own because it has [other licenses](#license)
- `{calendar}_all.min.json`, `{calendar}_31days.min.json` and `{calendar}_7days.min.json`: every day, the last 31 days and
  the last 7 days, keyed by date

All airports in one table, as CSV and Parquet: the
[dataset](https://github.com/airpor-ir/archiver/tree/main/dataset) of all archives, which is also on
[Hugging Face](https://huggingface.co/datasets/P14H/iran-flight-boards) and
[Kaggle](https://www.kaggle.com/datasets/erfanzadeh/iran-flight-boards).

`{calendar}` is `gregorian` or `jalali`. Only the 10 newest releases are kept, so always ask for the latest one:

```bash
curl -Ls https://github.com/airpor-ir/zah-archive/releases/latest/download/flights.csv
```

The same files are on the `data` branch, which always has a single commit:

```text
https://raw.githubusercontent.com/airpor-ir/zah-archive/data/flights.csv
https://cdn.jsdelivr.net/gh/airpor-ir/zah-archive@data/gregorian_7days.min.json
```

## Usage

```bash
# == Bash + jq: a day's delayed departures ==
curl -s https://raw.githubusercontent.com/airpor-ir/zah-archive/main/gregorian/2026/12/31 |
  jq '.departures[] | select(.dispatch_status.en == "Delayed") | {flight_number, airport: .airport.en, scheduled, estimated}'
```

```python
# == pandas: every flight so far ==
import pandas as pd

flights = pd.read_csv('https://github.com/airpor-ir/zah-archive/releases/latest/download/flights.csv',
                      parse_dates=['scheduled', 'estimated', 'actual'])
flights['delay'] = flights['actual'] - flights['scheduled']
```

## Backups

`backup.yml` keeps copies of the archive outside GitHub:

| Where | When | What | Needs |
|---|---|---|---|
| [Software Heritage](https://archive.softwareheritage.org/browse/origin/?origin_url=https://github.com/airpor-ir/zah-archive) | weekly | the git repository with its full history | nothing |
| [Internet Archive](https://archive.org/search?query=identifier%3Airan-flight-boards-%2A) | weekly | all archives in one item, `iran-flight-boards-{YYYYMMDD}`, with a git bundle of each | nothing here; [airpor-ir/archiver](https://github.com/airpor-ir/archiver) sends it |
| Zenodo | monthly | a snapshot as a new version of one record | the `ZENODO_TOKEN` secret and the `ZENODO_DEPOSITION_ID` variable |

A snapshot holds `zah-archive.zip` (the repository), `zah-archive.bundle` (a git bundle with the full history), the release
files, `SHA256SUMS` and `snapshot.json`. A target whose secrets are not set is skipped with a warning on the run's
summary page. For Zenodo, run the workflow by hand once with target `zenodo` and `zenodo_create` ticked; it prints the id
to save as `ZENODO_DEPOSITION_ID`.

## Caveats

- **Readings are 10 minutes apart at best.** A change that comes and goes between two readings is not recorded.
- **A missed day cannot be filled in.** The board cannot be read back in time.
- **The data is what the board shows.** Nothing is corrected, except as said here.
- **The board is a window** from about 12 hours back to 18 hours ahead. A flight stays on it for hours after it is done,
  so `gone_at` does not say when it left.
- **The day before is cleared after midnight.** A flight that is still delayed then leaves the board without a
  final status, so its last status here can be `Delayed` or `On Time` although it flew.
- **Dates come from the weekday.** The board's own date column is wrong for tomorrow's flights and for international
  ones, so a flight's date is worked out from the weekday the board shows next to its scheduled time.
- **The board does not number its flights**, so `id` is the flight number, with `-2`, `-3` and so on for further
  flights with the same number on one day.
- **The board is in Persian only.** English names are the archive's translations. `board_status` has the board's own
  words, and `dispatch_status` and `remark` are read from it. While the board shows
  only a stage, such as check-in, `dispatch_status` is `null`. A name without a translation has `null` for `en`.
- `board_registration` and `board_aircraft` are as the board shows them. Mehrabad's are good. Other airports often leave
  them empty or fill in the wrong aircraft, so use the files under `aircraft/` instead.
- The board has no gates and no baggage belts for most flights.

## Development

The workflows here call those of [airpor-ir/archiver](https://github.com/airpor-ir/archiver), which has the code, its
tests and how to run it. This README and the workflows are written from its templates, so change them there.

## License

- **Code:** MIT.
- **Flight board data:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The flights are published by the airport;
  the license covers this compilation of them, by Pourya Erfanzadeh, and gives no rights that belong to the airport.
- **Aircraft data** (the `aircraft` directory and `aircraft.csv`): **not CC BY**. It has the terms of its `sources`:
  [adsb.lol](https://www.adsb.lol/) is under the [Open Database License](https://opendatacommons.org/licenses/odbl/1-0/),
  [Flightradar24](https://www.flightradar24.com/) has its own terms, and `board THR` is from Mehrabad's board.

This project is not affiliated with the airport.
