# **nfl-ngs-data** <a href='https://py.sportsdataverse.org'><img alt="sportsdataverse-py logo" src='https://raw.githubusercontent.com/sportsdataverse/sportsdataverse-py/main/docs/static/img/sdv-py-logo.png' align="right" width="20%" min-width="100px"/></a>

**NFL Next Gen Stats as 16 season-by-season tables, from weekly passing, rushing and receiving stats to player tracking on highlight plays.**

<!-- badges: start -->

[![daily build](https://img.shields.io/github/actions/workflow/status/sportsdataverse/nfl-ngs-data/daily_ngs.yml?branch=main&label=daily%20build&logo=github&style=for-the-badge)](https://github.com/sportsdataverse/nfl-ngs-data/actions/workflows/daily_ngs.yml?query=branch%3Amain)
[![tests](https://img.shields.io/github/actions/workflow/status/sportsdataverse/nfl-ngs-data/tests.yml?branch=main&label=tests&logo=github&style=for-the-badge)](https://github.com/sportsdataverse/nfl-ngs-data/actions/workflows/tests.yml?query=branch%3Amain)
[![orphan scripts](https://img.shields.io/github/actions/workflow/status/sportsdataverse/nfl-ngs-data/orphan_scripts.yml?branch=main&label=orphan%20scripts&logo=github&style=for-the-badge)](https://github.com/sportsdataverse/nfl-ngs-data/actions/workflows/orphan_scripts.yml?query=branch%3Amain)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-blue.svg?style=for-the-badge)](https://github.com/sportsdataverse/nfl-ngs-data/blob/main/LICENSE)
[![Contributors](https://img.shields.io/github/contributors/sportsdataverse/nfl-ngs-data?style=for-the-badge)](https://github.com/sportsdataverse/nfl-ngs-data/graphs/contributors)
[![GitHub stars](https://img.shields.io/github/stars/sportsdataverse/nfl-ngs-data?logo=github&style=for-the-badge)](https://github.com/sportsdataverse/nfl-ngs-data)
[![X Follow](https://img.shields.io/twitter/follow/SportsDataverse?color=blue&label=%40SportsDataverse&logo=x&style=for-the-badge)](https://x.com/SportsDataverse)

<!-- badges: end -->

This repository turns the JSON saved in [`nfl-ngs-raw`](https://github.com/sportsdataverse/nfl-ngs-raw) into tables and
publishes them as [release files](https://github.com/sportsdataverse/sportsdataverse-data/releases). The source is
the public Next Gen Stats web API, which is undocumented and can change without notice.

## **Pipeline diagram**

```mermaid
flowchart LR
  A[nextgenstats.nfl.com/api] --> B[nfl-ngs-raw<br/>ngs/ JSON tree]
  B -->|raw.githubusercontent.com<br/>one file at a time, cached| C[nfl-ngs-data<br/>python/ngs_data_build]
  C -->|release upload| D[sportsdataverse-data<br/>16 nfl_ngs_* releases]
  D --> E[sportsdataverse-py<br/>load_nfl_ngs]
```

The build never clones the raw repository or lists its folders. It reads the raw schedule file, works out which
files should exist, and fetches those.

## **What it produces**

| Release tag | `dataset=` | One row per | Seasons |
|---|---|---|---|
| [`nfl_ngs_schedules`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_schedules) | `schedules` | game | 2009 to current |
| [`nfl_ngs_teams`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_teams) | `teams` | team and season | 2013 to current |
| [`nfl_ngs_passing`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_passing) | `passing` | player, season type and week | 2016 to current |
| [`nfl_ngs_rushing`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_rushing) | `rushing` | player, season type and week | 2016 to current |
| [`nfl_ngs_receiving`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_receiving) | `receiving` | player, season type and week | 2016 to current |
| [`nfl_ngs_statboard_leaders`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_statboard_leaders) | `statboard_leaders` | season type, category and rank, season totals | 2016 to current |
| [`nfl_ngs_leaders`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_leaders) | `leaders` | season type, leaderboard, scope, week and rank | 2016 to current |
| [`nfl_ngs_gamecenter_passers`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_gamecenter_passers) | `gamecenter_passers` | game and team | 2009 to current |
| [`nfl_ngs_gamecenter_rushers`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_gamecenter_rushers) | `gamecenter_rushers` | game, team and rank | 2015 to current |
| [`nfl_ngs_gamecenter_receivers`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_gamecenter_receivers) | `gamecenter_receivers` | game, team and rank | 2015 to current |
| [`nfl_ngs_gamecenter_pass_rushers`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_gamecenter_pass_rushers) | `gamecenter_pass_rushers` | game, team and rank | 2016 to current |
| [`nfl_ngs_gamecenter_leaders`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_gamecenter_leaders) | `gamecenter_leaders` | game, category and team | 2016 to current |
| [`nfl_ngs_highlights`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_highlights) | `highlights` | highlight play | 2018 to current |
| [`nfl_ngs_highlight_participation`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_highlight_participation) | `highlight_participation` | player on the field in a highlight play | 2018 to current |
| [`nfl_ngs_highlight_events`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_highlight_events) | `highlight_events` | tracked event in a highlight play | 2018 to current |
| [`nfl_ngs_highlight_tracking`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_highlight_tracking) | `highlight_tracking` | player (or the ball) and sample in a highlight play | 2018 to current |

- Files are `{name}_{season}.parquet` and `.csv`, for example `ngs_passing_2025.parquet`. Schedules are the exception:
  `ngs_schedule_{season}`, with no final s. Highlight tracking is
  parquet only and lives on the release, not in this repository, because of its size.
- Each release also has a `ngs_{dataset}_in_data_repo.csv` file with one row per published season.
- Seasons are the starting year: 2025 is the 2025-26 season.
- In the weekly passing, rushing and receiving tables, `week = 0` with `scope = "season"` is the season total.
- `leaders` puts all seven leaderboards in one table (completion, expected rushing yards and yards after catch over
  expected, two for distance, speed, time to sack). Its `play_game_id` and `play_play_id` columns identify the play.
- Tracking covers only plays Next Gen Stats tags as highlights, about 150 in a typical regular-season
  week since 2021 and fewer than 30 in 2018 and 2019. In
  `highlight_tracking` and `highlight_events`, `frame_id` counts each play's samples from 1, so join the two
  tables on `game_id`, `play_id` and `frame_id`.
- Column names are the API's own, in snake_case, with nested fields joined by their parent's name
  (`player.gsisId` becomes `player_gsis_id`). Ids are text except `game_id`, `play_id` and `game_key`.

## **Usage**

### **Load the data in Python**

```python
from sportsdataverse.nfl import load_nfl_ngs

passing = load_nfl_ngs([2025], dataset="passing")
tracking = load_nfl_ngs([2025], dataset="highlight_tracking")
```

`load_nfl_ngs()` returns a polars data frame, or a pandas one with `return_as_pandas=True`. It is different from
`load_nfl_nextgen_stats()`, which reads nflverse's copy of the passing, rushing and receiving tables.

### **Read a file directly**

```r
url <- paste0(
  "https://github.com/sportsdataverse/sportsdataverse-data/releases/download/",
  "nfl_ngs_passing/ngs_passing_2025.csv"
)
passing <- read.csv(url, colClasses = c(team_id = "character"))  # ids such as 0200 keep their zero
```

### **Rebuild it**

```sh
uv sync --dev

# one dataset and season, written under ngs/, nothing published
PYTHONPATH=python .venv/bin/python -m ngs_data_build --dataset passing -s 2024 -e 2024

# the same, printing what would be uploaded
PYTHONPATH=python .venv/bin/python -m ngs_data_build --dataset passing -s 2024 -e 2024 --dry-run

# every dataset for a season: publishes, commits and pushes
bash scripts/daily_ngs_data_processor.sh -s 2025 -e 2025
```

`daily_ngs_data_processor.sh` is what the daily workflow runs. `--no-publish` and `--dry-run` skip the release
upload, but the script **still commits and pushes** the built files.

| Setting | Default | What it does |
|---|---|---|
| `NFL_NGS_RAW_ROOT` | `raw.githubusercontent.com` copy of `nfl-ngs-raw` | Where to read the raw files; a local checkout works too |
| `NFL_NGS_CACHE` | `.ngs_raw_cache/` | Where fetched raw files are kept between runs |

## **Repository layout**

<!-- BEGIN GENERATED: layout -->

```
nfl-ngs-data/
├── logs/   # per-run logs (gitignored where large)
├── ngs/
│   ├── gamecenter_leaders/
│   ├── gamecenter_pass_rushers/
│   ├── gamecenter_passers/
│   ├── gamecenter_receivers/
│   ├── gamecenter_rushers/
│   ├── highlight_events/
│   ├── highlight_participation/
│   ├── highlights/
│   └── … 7 more
├── python/   # Python pipeline stages, numbered in build order
│   ├── ngs_data_build/
│   ├── ngs_01_schedules_creation.py
│   ├── ngs_02_teams_creation.py
│   ├── ngs_03_passing_creation.py
│   ├── ngs_04_rushing_creation.py
│   ├── ngs_05_receiving_creation.py
│   ├── ngs_06_statboard_leaders_creation.py
│   ├── ngs_07_leaders_creation.py
│   ├── ngs_08_gamecenter_passers_creation.py
│   ├── ngs_09_gamecenter_rushers_creation.py
│   ├── ngs_10_gamecenter_receivers_creation.py
│   ├── ngs_11_gamecenter_pass_rushers_creation.py
│   ├── ngs_12_gamecenter_leaders_creation.py
│   ├── ngs_13_highlights_creation.py
│   ├── ngs_14_highlight_participation_creation.py
│   ├── ngs_15_highlight_events_creation.py
│   └── ngs_16_highlight_tracking_creation.py
├── scripts/   # bash drivers (the daily/weekly entry points)
│   ├── _venv.sh
│   └── daily_ngs_data_processor.sh
└── tests/   # test suite
    ├── test_highlights.py
    └── test_ngs_data_build.py
```

<!-- END GENERATED: layout -->

## **Reports & explainers**

<!-- BEGIN GENERATED: reports -->

| Report | What it is | Last updated |
|---|---|---|
| _none yet_ | — | — |

<!-- END GENERATED: reports -->

## **Automation & status**

`daily_ngs.yml` builds the current season every day from August to February. It also runs after each push to
`nfl-ngs-raw`, for the seasons named in that push, and by hand for a range of seasons.

<!-- BEGIN GENERATED: status -->

| workflow | schedule | last run |
|---|---|---|
| [![daily_ngs.yml](https://github.com/sportsdataverse/nfl-ngs-data/actions/workflows/daily_ngs.yml/badge.svg)](https://github.com/sportsdataverse/nfl-ngs-data/actions/workflows/daily_ngs.yml) | daily 12:45 UTC in Aug; daily 12:45 UTC in Sep-Dec; daily 12:45 UTC in Jan-Feb | 2026-12-25 |
| [![orphan_scripts.yml](https://github.com/sportsdataverse/nfl-ngs-data/actions/workflows/orphan_scripts.yml/badge.svg)](https://github.com/sportsdataverse/nfl-ngs-data/actions/workflows/orphan_scripts.yml) | on push / PR / dispatch | 2026-12-11 |
| [![tests.yml](https://github.com/sportsdataverse/nfl-ngs-data/actions/workflows/tests.yml/badge.svg)](https://github.com/sportsdataverse/nfl-ngs-data/actions/workflows/tests.yml) | on push / PR / dispatch | 2026-12-11 |

| release tag | assets | size | last publish |
|---|---:|---:|---|
| [`nfl_ngs_schedules`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_schedules) | 41 | 1.7 MB | 2026-12-25 |
| [`nfl_ngs_teams`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_teams) | 33 | 0.3 MB | 2026-10-12 |
| [`nfl_ngs_passing`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_passing) | 27 | 5.1 MB | 2026-12-25 |
| [`nfl_ngs_rushing`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_rushing) | 27 | 3.6 MB | 2026-12-25 |
| [`nfl_ngs_receiving`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_receiving) | 27 | 8.9 MB | 2026-12-25 |
| [`nfl_ngs_statboard_leaders`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_statboard_leaders) | 27 | 0.5 MB | 2026-12-25 |
| [`nfl_ngs_leaders`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_leaders) | 27 | 26.6 MB | 2026-12-25 |
| [`nfl_ngs_gamecenter_passers`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_gamecenter_passers) | 41 | 2.2 MB | 2026-12-25 |
| [`nfl_ngs_gamecenter_rushers`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_gamecenter_rushers) | 29 | 15.2 MB | 2026-12-25 |
| [`nfl_ngs_gamecenter_receivers`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_gamecenter_receivers) | 29 | 10.3 MB | 2026-12-25 |
| [`nfl_ngs_gamecenter_pass_rushers`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_gamecenter_pass_rushers) | 27 | 7.6 MB | 2026-12-25 |
| [`nfl_ngs_gamecenter_leaders`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_gamecenter_leaders) | 27 | 5.2 MB | 2026-12-25 |
| [`nfl_ngs_highlights`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_highlights) | 23 | 7.1 MB | 2026-12-25 |
| [`nfl_ngs_highlight_participation`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_highlight_participation) | 23 | 158.8 MB | 2026-12-25 |
| [`nfl_ngs_highlight_events`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_highlight_events) | 23 | 14.4 MB | 2026-12-25 |
| [`nfl_ngs_highlight_tracking`](https://github.com/sportsdataverse/sportsdataverse-data/releases/tag/nfl_ngs_highlight_tracking) | 14 | 1,014.9 MB | 2026-12-25 |

<!-- END GENERATED: status -->

## **Consumers**

`sportsdataverse-py` reads all 16 releases through one function, `load_nfl_ngs()`; pick the table with `dataset=`.
No R package has a loader for them yet, so read the CSV files directly.

Related repositories:

- [nfl-ngs-raw (saves the raw JSON)](https://github.com/sportsdataverse/nfl-ngs-raw)
- [sportsdataverse-data (holds the release files)](https://github.com/sportsdataverse/sportsdataverse-data)
- [sportsdataverse-py (Python package that loads them)](https://github.com/sportsdataverse/sportsdataverse-py)

## **Stage inventory**

Every numbered stage in `python/`, one per dataset, in build order:

- `python/ngs_01_schedules_creation.py`
- `python/ngs_02_teams_creation.py`
- `python/ngs_03_passing_creation.py`
- `python/ngs_04_rushing_creation.py`
- `python/ngs_05_receiving_creation.py`
- `python/ngs_06_statboard_leaders_creation.py`
- `python/ngs_07_leaders_creation.py`
- `python/ngs_08_gamecenter_passers_creation.py`
- `python/ngs_09_gamecenter_rushers_creation.py`
- `python/ngs_10_gamecenter_receivers_creation.py`
- `python/ngs_11_gamecenter_pass_rushers_creation.py`
- `python/ngs_12_gamecenter_leaders_creation.py`
- `python/ngs_13_highlights_creation.py`
- `python/ngs_14_highlight_participation_creation.py`
- `python/ngs_15_highlight_events_creation.py`
- `python/ngs_16_highlight_tracking_creation.py`

## **Maintainer setup**

```sh
uv sync --dev
uv run pytest -q                 # offline
uv run ruff check python tests
(for f in scripts/*.sh; do bash -n "$f" || exit 1; done)
```

- Publishing needs `GH_TOKEN` locally, or the `SDV_GH_TOKEN` secret in GitHub Actions.
- To add a dataset, add a builder to `SEASON_BUILDERS` in `python/ngs_data_build/reshapers.py`, a row to `REGISTRY`
  and `PKG_FUNCTION` in `config.py`, and a numbered script in `python/`.
- Never rename a release tag: the Python loader looks for these names.
- Keep `NGS Data Update (Start: YYYY End: YYYY)` as the season commit subject.

## **The SportsDataverse**

`nfl-ngs-data` is part of the [SportsDataverse](https://sportsdataverse.org/), a set of
open-source packages for sports data. It builds the `nfl_ngs_*` datasets that the Python package loads.

| Package | Sport / Scope |
|---|---|
| [**cfbfastR**](https://cfbfastR.sportsdataverse.org/) | College football |
| [**hoopR**](https://hoopR.sportsdataverse.org/) | Men's basketball (NBA and NCAA) |
| [**wehoop**](https://wehoop.sportsdataverse.org/) | Women's basketball (WNBA and NCAA) |
| [**fastRhockey**](https://fastRhockey.sportsdataverse.org/) | Hockey (NHL and PWHL) |
| [**baseballr**](https://billpetti.github.io/baseballr/) | Baseball (MLB, MiLB, NCAA) |
| [**softballR**](https://github.com/sportsdataverse/softballR) | College softball |
| [**oddsapiR**](https://oddsapiR.sportsdataverse.org/) | Sports betting odds |
| [**recruitR**](https://recruitR.sportsdataverse.org/) | College football recruiting |
| [**usfootballR**](https://usfootballR.sportsdataverse.org/) | US soccer |
| [**cfbseedR**](https://cfbseedR.sportsdataverse.org/) · [**cfb4th**](https://cfb4th.sportsdataverse.org/) | CFB playoff simulation · fourth-down decisions |
| [**cfbplotR**](https://cfbplotR.sportsdataverse.org/) · [**sdvplotR**](https://sdvplotR.sportsdataverse.org/) · [**sportyR**](https://sportyR.sportsdataverse.org/) | Logos, colors, tables · playing surfaces |
| [**sportsdataverse-R**](https://r.sportsdataverse.org/) | Umbrella R metapackage |
| [**sportsdataverse-py**](https://py.sportsdataverse.org/) · [**sportsdataverse.js**](https://js.sportsdataverse.org/) | Python and Node.js |

See the full ecosystem at [sportsdataverse.org](https://sportsdataverse.org/).

## **Follow the [SportsDataverse](https://x.com/SportsDataverse) on X and star this repo**

[![X Follow](https://img.shields.io/twitter/follow/SportsDataverse?color=blue&label=%40SportsDataverse&logo=x&style=for-the-badge)](https://x.com/SportsDataverse)

[![GitHub stars](https://img.shields.io/github/stars/sportsdataverse/nfl-ngs-data.svg?color=eee&logo=github&style=for-the-badge&label=Star%20nfl--ngs--data&maxAge=2592000)](https://github.com/sportsdataverse/nfl-ngs-data)

## **Our Authors**

- [Saiem Gilani](https://x.com/saiemgilani)
  <a href="https://x.com/saiemgilani" target="blank"><img src="https://img.shields.io/twitter/follow/saiemgilani?color=blue&label=%40saiemgilani&logo=x&style=for-the-badge" alt="@saiemgilani" /></a>
  <a href="https://github.com/saiemgilani" target="blank"><img src="https://img.shields.io/github/followers/saiemgilani?color=eee&logo=Github&style=for-the-badge" alt="@saiemgilani" /></a>

## **Citations**

To cite this data in publications, please use:

```bibtex
@misc{nfl_ngs_data,
  author = {Gilani, Saiem},
  title = {nfl-ngs-data: NFL Next Gen Stats data for the SportsDataverse},
  url = {https://github.com/sportsdataverse/nfl-ngs-data},
  year = {2026}
}
```

## **License**

The data in this repository and its releases is licensed under the [Creative Commons Attribution 4.0 International license (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/); see [LICENSE](LICENSE). You may share and adapt SportsDataverse's part of it for any purpose, including commercially, as long as you give credit. Suggested credit: "Data: SportsDataverse (sportsdataverse.org), CC BY 4.0."

The license covers SportsDataverse's rights in the data: how it was collected, cleaned, joined and modeled. It doesn't grant rights a source holds itself, such as league or team names and logos or a provider's own terms, and it doesn't cover betting lines or odds that appear in the data.

How this applies to private research, commercial use and upstream providers' terms: see [DATA-USE.md](https://github.com/sportsdataverse/sportsdataverse-data/blob/main/DATA-USE.md).
