# UK Betting Demand Dashboard (V2, sportsbook)

Created by Jacob Whitmore.

A topic-level view of UK betting search demand from Google Trends, built to answer the Monday-morning questions: how is demand moving, how are the brands doing, and how strong were the fixtures. It refreshes itself on GitHub and needs no Claude usage to run.

## How to view it

Every refresh saves the whole dashboard as one file, **`dashboard.html`**, in this repository.

1. Open `dashboard.html` in this repository.
2. Click **Download raw file** (top right of the file view).
3. Double-click the downloaded file. It opens in any browser, needs no install, and works offline.

The top bar shows when the data was refreshed. Download it again for newer data.

## Refreshing a downloaded copy

Every downloaded dashboard has a **⟳ Get latest data** button (top right). It loads the newest daily refresh from the public data file at `https://raw.githubusercontent.com/jacob-whitmore/uk-betting-demand-data/main/latest.json`, and it also checks automatically each time the file is opened. The code and settings stay in this private repository; only the numbers are public. Works in Chrome and Edge; it needs an internet connection, otherwise the dashboard shows the data built into the file.

The daily job publishes that file using a repository secret called `DATA_REPO_TOKEN` (a fine-grained GitHub token with Contents read and write on `uk-betting-demand-data` only). If the token expires, create a new one and replace the secret.

## How to refresh it

- **Automatically:** every day at about 6am UK time.
- **On demand:** Actions → **Daily Google Trends refresh** → **Run workflow**. Leave *force* unticked for a normal refresh; tick it to re-pull everything.

A normal refresh takes 15 to 30 minutes because it waits between Google requests so it is not blocked.

## What is on each tab

| Tab | What it answers |
|---|---|
| 01 Overview | UK betting search demand (five topics combined) vs last year, previous week and previous 4 weeks; Brand Demand (Google Trends) for the 11 operators; topic table; individual queries. Toggle: last completed week or month to date |
| 02 Weekly Analysis | Any completed Monday–Sunday week by topic: day by day vs previous 4 weeks and last year; all queries in the topic for that week; fixture popularity and the full fixture list |
| 03 Monthly Analysis | 24-month monthly average per topic (latest bar is month to date), daily month to date vs last year, and the queries in the topic |
| 04 Event Demand | Fixture popularity score by day and competition, weekly or monthly, vs the previous period and last year; most popular fixtures; other key events |
| 05 Outlook | 26-week seasonal forecast per topic, with a method note and back-test |
| 06 Brand Intelligence | Brand Demand (Google Trends) for the 11 operators on one scale (1, 2 or 5 years), scorecard, and brand-related queries |
| 07 Rising Queries | Rising and breakout related queries per topic (last 12 months vs the previous 12), and tracked queries rising or falling year on year |
| 08 Reporting & Exports | Plain-text weekly flash to paste into email or Teams, CSV exports, data status |

Every module has an **i** icon explaining its source and how to read it. Every chart has **Copy PNG** and **⤓ PNG** buttons.

## What is tracked (`config.json`)

**Topics** are Google Trends topic entities, not single search terms, so they include every way people search for the subject:

| Topic | Google Trends topic | Queries shown beneath it |
|---|---|---|
| Football Betting | Soccer betting | football betting, football odds, football tips, bet builder, acca, correct score |
| Premier League | Premier League (football league) | premier league odds / predictions / betting / tips |
| Champions League | UEFA Champions League | champions league odds / predictions / betting |
| Europa League | UEFA Europa League | europa league odds / predictions |
| EFL | English Football League | championship odds, championship predictions, league one predictions |

**Brands** (the 11 operators): Bet365, William Hill, Paddy Power, Ladbrokes, Sky Bet, Coral, Betfred, Betfair, Betway, Unibet, Midnite. Our brands: Paddy Power, Betfair, Sky Bet. They are put on one scale through three Google Trends requests that all include Bet365.

To add a query, add it to a topic's `queries` list. To add a topic, find its topic ID on Google Trends (pick the entry marked "Topic" in the search box; the ID is in the page address after `q=`) and add a new entry plus a matching `topic_<id>` group.

**Fixtures** come from ESPN's public scoreboard: Premier League, Champions League, Europa League, Championship, League One, League Two, FA Cup, Carabao Cup, Scottish Premiership and home-nation internationals. Other events (racing, darts, tournaments) are in `data/fixtures.json`.

## Fixture popularity score

`match score = competition weight × (0.5 + club A + club B) × 1.25 if it is a rivalry`

European ties with no UK club are multiplied by 0.3. A week's (or month's) score is the sum of its matches. Weights, club tiers and rivalries are in `config.json` under `fixture_popularity`. It is a judgement-based guide to expected UK interest, not a measured audience.

## How to read it

- **Google Trends is relative interest, not volume.** A term's share of all UK searches, scaled 0–100 inside one request.
- **Compare % changes, not levels, across topics and queries.** Each is on its own scale.
- **UK betting search demand** combines the five topics with equal weight: each is indexed to its own last-year average (= 100), then averaged.
- **Brand Demand (Google Trends) is not Share of Search.** Share of Search is a separate metric from Google's own data that Trends cannot produce.
- **Too sparse:** low-volume queries come back from Google with zero days. A week with two or more zero days, or an average under 3, is not compared.
- **Weeks run Monday to Sunday.** Last year means the same weekdays 364 days earlier.

## Google rate limits

The fetcher pauses 6–14 seconds between requests, backs off when Google returns "too many requests", stops after three blocked requests in a row, and never overwrites good data with a failure (the dashboard marks stale data). A normal day is about 34 daily pulls (5 topics, 18 queries, 11 brands); the 5-year weekly series and related queries refresh every 6 days.

## Files

| File | What it is |
|---|---|
| `dashboard.html` | The whole dashboard in one file, rebuilt on every refresh |
| `index.html` | The dashboard page (uses `data/*.js`) |
| `config.json` | Topics, queries, brands, fixtures, refresh intervals |
| `data/trends.json` | All Google Trends data (source of truth) |
| `data/matches.json` | Football fixtures and results (ESPN) |
| `data/fixtures.json` | Other sporting events (edit by hand) |
| `data/status.json` | Last success / error per dataset |
| `scripts/fetch_trends.py` | The fetcher (standard-library Python, no installs) |
| `.github/workflows/daily.yml` | The daily refresh job |

## Backlog (not in V2)

- **Google Search Console integration:** last 7 days brand / non-brand clicks vs last year and month to date, driving queries and target URLs, separate brand regex per brand, subdomain and domain level to spot cannibalisation (especially Betfair after the migration).
- **Horse racing / Cheltenham topic** for H1 planning.
- **Gaming dashboard:** agree metrics and topics with the gaming team first; may be a separate dashboard.
