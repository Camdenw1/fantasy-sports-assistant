# Fantasy Sports Assistant

[**Try the 2026 draft board**](https://camden-weber.vercel.app/draft-board-2026.html) · [Project write-up](https://camden-weber.vercel.app/projects/fantasy-football)

![2026 fantasy football draft board showing best available players, value picks, and rankings](https://github.com/user-attachments/assets/22560399-7a71-4ca7-ac24-91414d59ed92)

I built this Python draft model for leagues with custom scoring. It rescores player projections for half-PPR, tight end premiums, and yardage bonuses, then blends the resulting ranks with an expert board and public draft-market signals. In the demo, the **Edge** column highlights where the model ranks a player earlier or later than those outside signals. The demo is a 2026 preseason archive.

A personal hub for fantasy leagues across platforms, with the longer-term goal of
showing sports bets in the same place. The intended home screen should answer
what needs attention across leagues, then let Camden reach the relevant lineup,
waiver, matchup, draft, or bet without opening every app to find it.

**Current state:** the 2026 draft board has Sleeper and Dad league profiles.
The red scorecard workspace uses locally bundled NFL team marks and can read all fantasy leagues returned for a Sleeper username
and show ESPN/CBS league snapshots in one Home view. The redesigned workspace
has separate Home, Leagues, and Lineup screens, plus a refreshed draft archive. The broader product
plans remain under `docs/product/`. Lineup changes and bet placement are not
implemented.

The draft board combines public draft timing, an expert board, custom projection
models, and injury context captured at the September 7 cutoff. It is a preseason
archive, not a current rest-of-season ranking.

### First live dashboard slice

On Camden's Mac, the dashboard is installed as a **local service**. It starts at
login and restarts if its process exits. Open http://127.0.0.1:8765/.

~~~bash
python3 scripts/dashboard-service.py status
~~~

To install the service on another Mac, run `python3 scripts/dashboard-service.py install`.
Remove automatic startup with `python3 scripts/dashboard-service.py uninstall`.
Logs and dated report snapshots stay in gitignored `app/.cache/`. The service
listens only on localhost. If the repository or Python installation moves,
reinstall the service so its saved paths are updated.

For a temporary session on any supported computer:

~~~bash
python3 app/server.py
~~~

Open http://127.0.0.1:8765 and enter a Sleeper username. Home loads every
discovered Sleeper fantasy league and combines lineup fixes and injury rechecks.
Choose a league to compare current and recommended starters. **Leagues** contains
platform setup and imports:

- **Sleeper:** discovered fantasy leagues refresh together. After a successful read,
  the browser and server retain the last lineup report with its original timestamps, so a
  failed refresh does not leave Home empty. Refresh jobs run in the background;
  concurrent requests share one calculation, and fresh reports are reused for 60 seconds. Stale and incomplete inputs stay flagged.
- **ESPN:** paste a public football league/team URL and choose your team number.
  The local server reads roster, team, and settings views without credentials.
  Review the imported roster and week before saving a snapshot. This adapter is
  tested with fixtures; Camden's supplied ESPN league requires sign-in, so its roster has not been imported.
- **CBS / private ESPN:** copy a roster table with labelled Slot/Pos, Player, and
  Status columns, or paste `slot | player | status` rows. Preview before saving.
  Missing statuses remain Unknown. BN/BE/Bench/IR/Reserve slots are excluded from
  starter alerts. CBS also accepts its native roster overview CSV export, with starter/bench totals checked.
- **Sleeper Pick'em:** can be listed as a snapshot; its picks do not populate here.

Snapshots are saved only in this browser and must be updated after roster or
injury changes. They flag obvious lineup needs but do not calculate start/sit
swaps. Imported ESPN snapshots also do not refresh automatically yet. Saved
snapshots from a different week are flagged and excluded from Home's action cards.

The server runs the existing start/sit engine and
fetches public Sleeper league data, ESPN public projections and the NFL
scoreboard. The page does not submit lineup changes. Its saved example is a
historical injury scenario, clearly labelled as such. The server binds only to
this computer; the installed Mac service manages its lifetime.

The full Sleeper player dump stays in the gitignored prototype cache. Its
timestamp and the live roster fetch time are shown in the page. Missing
projections and stale injury data are flagged; missing roster projections
withhold the projected totals and prevent confident upgrade cards. The 2026
draft board remains reachable from the local view.

```
draft-board-2026.html   presentation — hand-edited, never overwritten
board-data.js           generated — overwritten every refresh
rankings.csv            generated — same data, spreadsheet form
CLAUDE.md               project context for Claude Code
REFRESH.md              runbook: "Read REFRESH.md and do a full refresh"
refresh/                inputs + build chain
docs/product/           proposed product, UX, design, and dashboard behavior
prototypes/dashboard/   static home-screen mockup with fictional data
prototypes/draft-board/ league-neutral scoring and settings experiments
prototypes/start-sit/  read-only Sleeper start/sit experiment
```

## Use

Open `draft-board-2026.html` in any browser. Tap a row to cross a player off, or
hit the **+** next to a name to put him on your own team. State persists in
localStorage, so closing the tab mid-draft is safe; **Draft sync & settings → Reset draft picks** clears it after confirmation.
Filter by position to switch the tier bands from overall to positional.

Use **Rank for → Sleeper league / Dad's league** at the top to switch scoring and
roster logic. Drafted players and My Team are shared between views, so switching
never loses draft state.

### Dad's league profile

The alternate profile models the supplied weekly passing/rushing/receiving yard
buckets, position-specific reception tiers, distance-based TDs, kicker and DST
rules, two unrestricted flexes, and eight bench spots. Weekly buckets use 40,000
simulated games per player. No projection feed supplies touchdown length, so those
points use a documented league-average distance distribution. The profile is
calibrated for the confirmed **10-team**, 18-round league.

Three panels sit above the board:

- **Best available** — top of the board plus the best player left at each skill position
- **Value coming up** — where your rank most disagrees with the room, limited to
  players actually in range of your next pick and capped at two per position. A
  +37 edge on someone going 90 picks from now isn't a decision you get to make,
  and without the position cap the TE premium turns this into a tight-end list.
- **My team** — your picks slotted into the real roster, with a bye-week clash warning

Type your **next pick** number and the *Lasts* column fills in: the chance each
player survives to that pick, from FFC's real ADP dispersion. Sort by it to find
who you must take now versus who will still be there.

### Sleeper live sync

Paste your Sleeper **draft id** and your **slot** (1–12), then hit Sync. The board
polls Sleeper's public picks endpoint every five seconds, crosses off everyone
taken, routes your own picks into *My team*, and recomputes your next pick from
the snake order. No auth, no setup. It gives up after three consecutive failures
rather than hammering the API, and you can always fall back to tapping rows.

The draft id is the long number in your Sleeper draft URL.

## Rebuild

Install the data dependencies once:

```bash
python3 -m pip install -r requirements.txt
```

Then rebuild from the project root:

```bash
python3 refresh/build.py
```

Takes about fifteen seconds and generates both ranking profiles. Every source is cached independently for six hours in
`refresh/pubranks_cache.json` (gitignored). A failure uses that source's last known
good copy without making it look newly fetched. The build aborts before overwriting
if core coverage, injuries, source freshness, player identity, or K/DST floors fail.

## Columns

| | |
|---|---|
| **#** | blended rank — 50% custom model in the Sleeper view, 65% in Dad's view |
| **Lasts** | chance he's still there at your next pick, from FFC's real ADP mean and dispersion |
| **Market** | FFC/Yahoo half-PPR ADP lane, weighted 2 / 1 |
| **Expert** | RotoBaller's free, expert-authored half-PPR overall Top 100 |
| **Model** | where the projection alone ranks him, ignoring every public board — the half of this that isn't aggregated ADP |
| **Edge** | outside anchor minus blended rank; positive means a potential discount |

In Dad's view, **Market** instead uses the median of FFC, Yahoo, and FantasyCalc
half-PPR signals. This prevents a single platform outlier from defining the
headline market number; the Sleeper view keeps its format-exact FFC-led weighting.

Badges: **SLEEPER** = 25+ slots later on FFC's half-PPR ADP than he ranks here,
outside the top 75. **VALUE** = 18+ slots of edge. **FADE** = 18+ the other way.

### Kickers and defenses

They're in the pool and scored properly, but the model deliberately discounts
them. Raw value-over-replacement says the best defense is ~38 points clear of a
replacement one — true on paper, and misleading. Kicker scoring is close to noise
year over year, and both positions get streamed off waivers all season, so most of
that projected edge is not something you can draft against.

So their VOR is scaled to the share worth planning around (K 0.15, DST 0.30), which
moves them late in the **Model** column itself rather than hiding a model that still
wanted a kicker in round 5. On top of that, no defense appears before **pick 145**
and no kicker before **pick 169** — rounds 13 and 15 of a 16-round, 192-pick draft.
Only the top 12 of each are placed there, interleaved with bench fliers, since only
one per team is ever drafted.

Dad's 10-team, 18-round profile keeps the same round strategy: DST cannot appear
before pick 141 (round 15) and K before 161 (round 17). Only the top 10 of each
are inserted into the draftable range.

Full methodology is behind the "How this works" button on the board itself.

## Refresh schedule

The GitHub Actions workflow has a hard cutoff of 2026-09-07 19:40:09 UTC. Scheduled
and manual runs after that instant are clean no-ops. The generated 2026 board is
therefore an archived draft snapshot, not an in-season data feed.

## Data sources

All rankings come from free, public, no-auth endpoints, fetched at build time by
`refresh/sources.py`. Nothing here is scraped from behind a paywall.

| Source | What it gives | Endpoint |
|---|---|---|
| [Fantasy Football Calculator](https://fantasyfootballcalculator.com) | Real **half-PPR, 12-team ADP** from thousands of public mock drafts — the only source whose format matches this league exactly, so it anchors the blend | `/api/v1/adp/half-ppr` |
| [RotoBaller](https://www.rotoballer.com/nfl-fantasy-football-rankings-tiered-ppr/265860/rankings?spreadsheet=half-ppr&league=Overall) | Free, expert-authored **half-PPR overall Top 100** — the editorial expert lane | structured JSON-LD on the public rankings page |
| **FantasyCalc** | Market value at `ppr=0.5&numQbs=1&numTeams=12` — sentiment and 30-day trend, not ADP | `api.fantasycalc.com/values/current` |
| ESPN | PPR ADP context (`ownership.averageDraftPosition`); displayed in details but excluded from the half-PPR blend | `lm-api-reads.fantasy.espn.com` |
| **Sleeper (injuries)** | **Live injury status** — IR / PUP / Out / Doubtful / Questionable plus body part, updated constantly | `api.sleeper.app/v1/players/nfl` |
| Yahoo | Public draft-analysis average pick | `pub-api-ro.fantasysports.yahoo.com` |

The outside anchor deliberately keeps unlike signals separate: **55% half-PPR
market ADP, 30% expert rank, 15% FantasyCalc sentiment**. ESPN is PPR context only.
The final rank blends that anchor 50/50 with the league-specific model.

### Projections

The stat projections are a **three-source consensus**: the hand-entered baseline in
`players.py`, averaged with ESPN's and Sleeper's own season projections. 219 of 220
players carry two or more sources.

This replaced a single hand-entered source, which was the model's biggest weakness —
every ranking inherited its errors. It also carried **integer touchdown counts**: 28
players sat at exactly 7 receiving TDs. A touchdown is 6 points, so that rounding
alone moved players several slots. The consensus has 70 distinct TD values instead
of 18.

Sleeper's feed also carries `fum_lost`, so the league's **−2 per lost fumble** is
modelled for the first time, and projected interceptions replaced a hand-kept table.

A feed whose line implies a different *role* for a player — a projected starter
listed as a deep backup — is rejected rather than averaged in.

### Injuries

Live from Sleeper's player feed on every build. Injured players get a badge, and
IR / PUP / Out / Doubtful / Sus are struck through and **excluded from the value
panel** — cheap for a reason is not the same as cheap.

The build also cross-checks that feed against the hand-set `avail` in
`players.py`. For a feed-confirmed inactive player whose availability is still
at least 0.95, `proj.py` caps it automatically and prints the change. Lower
hand-set values are preserved.

Two sources were tried and rejected rather than padding the count. **Sleeper**
publishes no ADP at all — `search_rank` is search popularity, and their GraphQL has
no ADP field either (every draft query needs a `draft_id`). **MyFantasyLeague** has
a real ADP endpoint but no way to exclude superflex drafts, and their pool is full
of them: measured against FFC, MFL's QBs went an average of 38 slots earlier (Josh
Allen 3rd overall vs FFC's 33rd) while RBs and WRs went later. That would have
wrecked QB ranking in a 1QB league.

Season stat projections and the betting-market layer are point-in-time snapshots
in `refresh/players.py` and `refresh/market.py`. Green/red flag notes are
hand-written. Coverage is uneven by design: a player unranked by one source shows
`NR` and is simply excluded from that player's average, and Sleeper covers the
full pool so every player keeps at least one column.

## Working with Claude and Codex

`AGENTS.md` (Codex) and `CLAUDE.md` (Claude Code) carry the same project rules.
Read the current code and Git status at the start of a task; these files preserve
intent but can lag implementation. Use a focused branch for each change, review
the diff and tests, then merge it before the other assistant starts a dependent
change. If work overlaps, use separate worktrees and integrate through Git rather
than editing the same checkout at once. Keep unfinished files visible in the
handoff; do not reset or overwrite another assistant's uncommitted work.

The existing board's key boundary is generated data in `board-data.js` versus
hand-edited presentation in `draft-board-2026.html`. A data refresh must not
regenerate the HTML. This boundary applies whichever assistant makes the change.

## Current iteration and checks

See [the September 29 handoff](docs/product/iteration-2026-09-29.md) for the
redesign, import progress, source review, and next player-ranking milestone.

~~~bash
python3 -m unittest discover -s app/tests
node app/tests/roster-import.test.js
node app/tests/season-ui.test.js
node app/tests/workspace-ui.test.js
~~~

## Reliability and offline behavior

After loading the dashboard once, supported browsers cache the interface, draft
archive, and team marks. An outage preserves navigation and saved reports; the
page explicitly reports refresh failure. Offline mode cannot discover new leagues,
import a public ESPN roster, or produce fresh recommendations. Browser cache
clearing or first use still requires the local service. Stale data keeps its
original date; it never becomes “fresh” because it was read from cache.

Incomplete roster projections or an outdated recommendation model withhold the
suggested lineup column. The optimizer uses injury-adjusted expected points and
never credits a player with a hypothetical substitute already used elsewhere in
the lineup. This fixes a specific double-counting bug; predictive accuracy still
requires backtesting.

Design reference and project choices: [design brief](docs/product/design-brief.md).
Verification and handoff: [reliability iteration](docs/product/iteration-2026-09-30.md).

### Current rest-of-season player view

Open **Players** in the dashboard, or `http://127.0.0.1:8765/players.html`.
This uses current Sleeper/RotoWire weekly projections for the remaining **full
weeks through Week 17**, excluding the current week. Skill positions only.
Choose General half-PPR, Camden’s 12-team scoring, Dad’s 10-team weekly buckets,
or a connected Sleeper league. Position lists order by ROS points; custom-profile
Flex lists order by points above league starter replacement, including flex demand.
The current week, kickers, defenses, and draft ADP are excluded.

Connect your Sleeper username in **Leagues**, then choose that league in Players
for **My players**, **Available**, and a conservative **Roster outlook**. It
protects current starters, reserve players, and the best projected legal core.
Pickup/drop comparisons require a same-position bench upgrade of at least 15 ROS
points and 20%, with the expected starter improvement explained. These are
read-only comparisons, not transactions or trade values; check news and league
waiver rules before acting. ESPN/CBS assisted imports remain separate and do not
provide league-wide waiver ownership.

Unknown nonzero scoring rules fail explicitly. Yardage bonuses use expected
exclusive tier payouts; Dad’s yard/reception buckets and distance-based TD values
use distribution assumptions, not thresholds applied to average yards. These
parameters remain unbacktested. Configured statistics absent from the projection
feed are disclosed under **How these rankings work**, rather than estimated.
No additional injury multiplier is applied to the provider’s projected games.

Background projection reads are shared across profiles for one hour and preserve
their original read dates. Connected ownership refreshes every five minutes while
the page is open. Failed or incomplete updates retain the last complete snapshot;
suggestions pause on refresh failure, ownership older than 30 minutes, projection
reads older than a day, provider revisions older than 72 hours, missing roster
players, or unexplained missing player weeks. Every remaining week must provide
at least 150 real skill-player projection rows; ADP placeholders are rejected.
API endpoints are undocumented and may change. Server/browser snapshots and
ownership stay in ignored local storage; no personal league data is checked in.

Claude’s positional ranks, k-means tiers, schedule context, and five-day movement
comparison are preserved. Movement history is separated by season and scoring
profile. Schedule never changes rank. The frozen September 7 draft board remains
accessible through the archive link.

Verification and handoff: [league-aware season iteration](docs/product/iteration-league-season.md).

The project’s subtle accents use red (`#980F26`) with translucent fills and markers: selected navigation, position tabs, buttons, and small context marks.

### Everyday navigation and setup

Home shows league counts, lineup actions, injury designations, visible data checks,
bench/reserve injury reminders, matchup context, and links to lineup review and
ROS planning. Lineup includes starters, the full current bench and reserve players;
missing projections remain Unknown. Saved reports without a bench ask for refresh.
Connected ROS rosters have a translucent red row, left marker and My team badge.

In Leagues, choose a platform first. Sleeper needs one username; it finds all
current football leagues automatically and returns Home after rosters load.
Public ESPN needs a team/league URL; choose your team by name if needed, and the
roster saves directly with starters and bench. CBS and private ESPN use a guided
roster paste with automatic preview, default name/current week, and optional
fields folded away. These are browser-local snapshots, not authenticated sync.
CBS also accepts its native roster overview CSV export. The signed-in CBS page was
verified and Camden’s 10 starters and eight bench players were saved locally. CSV
exports omit injuries, so those statuses remain Unknown. Pick’em is a league
listing only; picks are not imported.
