# College Football Rankings

A personal college football ranking system built with Python, SQL (PostgreSQL) and Power BI. Four ranking engines, each built from scratch, rate every FBS team every week. A blend combines them into one list, and a Power BI report puts the rankings, the disagreements between methods and the week-to-week movement side by side.

**Seasons covered:** 2025, and 2026 through week 14 (conference championships).

![Home page](screenshots/home.png)

## What it does

- Pulls games, team stats, drives and conference membership from the CollegeFootballData.com API and loads them into Postgres.
- Turns the raw tables into SQL views (records, per-drive offense and defense, strength of schedule, Power 4 and Group of 6 tiers).
- Runs four ranking engines for every week and stores the results in one table, so any past week can be looked up later.
- Blends the four engines into a single combined ranking.
- Shows everything in a Power BI report.

## The engines

| Engine | What it measures | What it ignores | Scale | Weak spot |
|---|---|---|---|---|
| **KenPom-style** | Points per drive on offense and defense, adjusted for opponent and home field | The final score and the record | Points per 12 drives | Can rate a team highly in games it lost |
| **Colley** | Wins, losses and who you played | Margin | 0 to 1, average 0.5 | Separates equal records only through opponents |
| **Massey** | Margin of victory (capped at 28) and who you played | How the points were scored | Points above average | Noisy early, and week 1 cannot be solved |
| **Resume** | Record against Power 4 and Group of 6 opponents, plus opponents' records | Margin and efficiency | 0 to 1 | Depends on the tier split |
| **Blend** | The four engines above, 25 percent each | Nothing on its own | Standardized, 0 is average | Starts in week 6 |

**How they are built**

- **KenPom-style** estimates offense, defense and home field by iterating until the ratings stop moving.
- **Colley** solves a linear system with `numpy.linalg.solve`.
- **Massey** is a least squares fit to game margins. Its matrix is singular, so one equation is replaced by the rule that ratings sum to zero.
- **Resume** is an RPI-style score: 3 parts own record, 2 parts opponents' record, 1 part opponents' opponents' record. It is computed once against Power 4 opponents and once against Group of 6 opponents, then averaged by games played in each tier.
- **Blend** standardizes each engine's scores within the week, then averages them.

A separate personal top 40, entered by hand each week, has its own page. It is not part of the blend.

## Where the methods disagree

The engines are meant to disagree, and the Combined page shows where.

- **Notre Dame and BYU, 2026 week 10.** Notre Dame was 2nd in the KenPom-style engine and BYU was 20th, even though BYU won head to head. The gap is on-field efficiency, mostly offense. In a per-drive model, that win is one game of nine.
- **Utah, 2026 week 14.** Utah is 1st in Colley and Resume, 6th in Massey and 10th in the KenPom-style engine. The blend places it 3rd.

![Combined rankings](screenshots/combined.png)

## Design decisions

**Why points per drive instead of points per game?** Points per game rewards a fast offense for simply getting more chances. The display scale is 12 drives, close to the average of about 11.7 per game.

**How are FCS opponents handled?** In the KenPom-style, Colley and Massey engines, all FCS opponents are pooled into one rating, because a few games against each school say little. The KenPom-style engine also counts those games at half weight. The resume composite leaves FCS wins out and counts FCS losses as losses.

**What counts as Power 4?** The SEC, Big Ten, Big 12 and ACC, plus Notre Dame. Everyone else is Group of 6.

**How was the Group of 6 scale chosen?** A 10-2 record against Power 4 teams should count for more than 10-2 against Group of 6 teams, so the Group of 6 score is multiplied by `G6_SCALE` (0.8). That is the value at which the resume composite ranks Group of 6 teams, on average, the same way the other three engines do (0.80 in 2025, about 0.82 in 2026).

**Why is Massey capped at 28 points?** Once a game is decided, extra points say less about quality. The cap changes the ratings very little (0.979 correlation with the uncapped version) while limiting the effect of blowouts.

**Why standardize before blending instead of averaging ranks?** The engines use different scales. Standardizing puts them on one scale and keeps how far apart teams are, which a rank throws away.

**Why equal weights?** Two engines look at efficiency and margin (KenPom-style and Massey) and two look at results (Colley and Resume). Equal weights split the two ideas evenly.

**Why does the blend start in week 6?** Early in the season teams have few games, Massey cannot be solved in week 1 and the resume composite has gaps.

**Why a database instead of a spreadsheet?** Every engine takes an as-of week and reads only games through that week, so past rankings never change when new games arrive.

## The Power BI report

| Page | What it shows |
|---|---|
| **Home** | Buttons to every other page |
| **Combined** | Blend rank beside each engine's rank |
| **Compare Teams** | Several teams by week under one method |
| **Week by Week** | One team by week under every method |
| **Movers** | This week's rank, last week's rank and the change |
| **Blend, KenPom, Colley, Massey, Resume** | One ranking page each |
| **My Top 40** | The personal list |

![Resume rankings](screenshots/resume.png)

![KenPom rankings](screenshots/kenpom.png)

![Week by week](screenshots/week-by-week.png)

![Movers](screenshots/movers.png)

## Data flow

```
CollegeFootballData API
        |
        v
  etl_*.py (requests + pandas)
        |
        v
  PostgreSQL: teams, games, stats, team_conferences
        |
        v
  SQL views: team_games, team_game_stats, team_tier, team_asof_record, ...
        |
        v
  engine_*.py (numpy + pandas)
        |
        v
  engine_results (one row per team, season, week and engine)
        |
        v
  Power BI
```

## Repository layout

```
cfb-rankings/
  etl_games.py          pull and load games, team stats and drives
  etl_conferences.py    pull and load conference membership by season
  etl_rankings.py       load the personal top 40 from a spreadsheet
  load_teams.py         load FBS and FCS teams
  engine_kenpom.py      KenPom-style engine (also holds the shared store_rows)
  engine_colley.py      Colley engine
  engine_massey.py      Massey engine
  engine_resume.py      resume composite engine
  engine_blend.py       blend of the four engines
  sql/
    schema.sql          tables
    views.sql           views, in dependency order
  Power_BI/
    cfb_rankings.pbix   the report
  screenshots/          images used in this README
  requirements.txt
  .env                  not in the repo: CFBD API key and DATABASE_URL
  data/                 not in the repo: raw API files and spreadsheets
```

## Setup

1. Install Python 3 and PostgreSQL. Create a database called `cfb`.
2. Create and activate a virtual environment, then install the requirements:
   ```
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Get a free API key from CollegeFootballData.com and create a `.env` file in the project root:
   ```
   CFBD_API_KEY=your_key_here
   DATABASE_URL=postgresql+psycopg2://user:password@localhost:5432/cfb
   ```
4. Create a `data` folder in the project root.
5. Run `sql/schema.sql`, then `sql/views.sql`, in the `cfb` database.
6. Load teams with `load_teams.py`, then conferences with `load_conferences([season])` from `etl_conferences.py`.
7. For each season, pull and then load the games with the functions in `etl_games.py`:
   ```
   pull_games(season)
   pull_team_stats(season, weeks)
   pull_drives(season)
   load_season(season, weeks)
   ```
   If the load fails on a missing team ID, add that school to `teams` and run it again.
8. Store every week for each engine: `backfill()`, `backfill_colley()`, `backfill_massey()`, `backfill_resume()`, then `backfill_blend()`.
9. Open `Power_BI/cfb_rankings.pbix` and refresh. It connects to PostgreSQL on `localhost`, database `cfb`.

## Weekly refresh

With `N` as the new week, from a Python prompt in the project folder:

```
from etl_games import *
pull_games(2026)
pull_team_stats(2026, [N])
pull_drives(2026)
load_season(2026, range(1, N+1))

from engine_kenpom import *
run_and_store(2026, N)
from engine_colley import *
run_and_store_colley(2026, N)
from engine_massey import *
run_and_store_massey(2026, N)
from engine_resume import *
run_and_store_resume(2026, N)

from engine_blend import *
run_and_store_blend(2026, N)
```

Run the blend last, because it reads the other four engines' results. Then refresh the Power BI report. Every step is safe to re-run.

**Checks:** week `N` should have 2 stats rows per game, and every engine should show 138 teams with a maximum rank of 138.

## Known limitations

- Early-season ratings are noisy, and Massey skips week 1 of each season because the schedule is not yet connected.
- The resume composite has fewer teams in weeks 1 and 2, because FCS wins are left out.
- Team classification (FBS or FCS) reflects the 2026 lists for both seasons. Sacramento State has a noisy 2025 rating for this reason.
- North Dakota State has no 2025 games, so it has no 2025 rating.
- Conference championships and Army-Navy are included. Bowl games and the College Football Playoff are not.
- Week numbers follow the calendar, so the same week number is not the same point in each season.

## Ideas for the next version

- Game predictions.
- A backtest: use ratings through week N to predict week N+1 winners.
- Shrink early-week ratings toward the mean.
- Add tempo and luck columns to the KenPom-style engine.
- Compute `G6_SCALE` each week instead of using a constant.
- Add quality wins and bad losses to the resume composite.
- Track team classification by season.
- A quadrant system in the style of the NET rankings in college basketball.

## Credits

Game, team and conference data come from CollegeFootballData.com. The KenPom-style engine is modeled on the approach used at kenpom.com. The resume composite was inspired by an RPI-style formula shared on social media. Colley and Massey are published rating systems.