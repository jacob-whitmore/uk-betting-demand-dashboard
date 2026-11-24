# UK betting & gaming demand dashboard (Google Trends, United Kingdom)

Created by Jacob Whitmore.

## How to view it (private repository)

Every morning GitHub refreshes the data and saves the whole dashboard as one file, **`dashboard.html`**, in this repository.

1. Open `dashboard.html` in this repository.
2. Click the **Download raw file** button (top right of the file view).
3. Double-click the downloaded file. It opens in any browser, needs no install, and works offline.

The top bar shows the date of the data. Download it again for the latest day.

A free, self-updating view of UK search demand for betting and gaming. **United Kingdom only** (Google Trends geo `GB`; the fetcher refuses any other region).

Two dashboards, switched with the **Sportsbook | Gaming** tabs at the top. Every page below exists in both, with its own terms, brands and competitors.

| | Sportsbook | Gaming |
|---|---|---|
| Our brands | Sky Bet, Paddy Power, Betfair | Sky Vegas, Sky Bingo, Sky Casino, Paddy Power Games, Paddy Power Bingo, Betfair Casino, Betfair Bingo |
| Competitors | bet365, William Hill, Ladbrokes, Coral, Betfred, Betway, Midnite, Kwiff, BetVictor, Star Sports | Tombola, Mecca Bingo, Gala Bingo, Foxy Bingo, Jackpotjoy, Buzz Bingo, Heart Bingo, Virgin Games, 888 Casino, Grosvenor Casino, MrQ, LeoVegas, bet365 Casino, Mr Vegas |
| Demand terms | betting, football betting, free bets, bet builder, acca… | online casino, slots, bingo, free spins, casino bonus, roulette, live casino, slot titles… |
| Context | Football fixtures (ESPN), racing, darts, tournaments | TV series on air, major sport weeks, regulation dates |

| Page | What it answers |
|---|---|
| **01 Overview** | Monday-morning view: last complete Mon–Sun week vs previous week, previous-4 average, same week last year and month to date; our brands; share of brand search (Gaming also splits bingo vs casino and slots) |
| **02 Event / Category Demand** | Five years of weekly demand by panel, 90 days daily, and what major sporting events did to demand |
| **03 Weekly Analysis** | Any Mon–Sun week in the last 120 days, day by day, vs previous week and last year |
| **04 Monthly Analysis** | Month to date or completed months vs last year and two years ago |
| **05 Outlook** | 26-week seasonal forecast per term or brand |
| **06 Calendar** | Fixture popularity score (week vs previous week vs same week last year), football matches per week, racing, darts, tournaments, TV series, regulation dates |
| **07 Brand Intelligence** | Our brands vs competitors: scorecard, share of brand search, share within segment (Gaming) |
| **08 TV & Entertainment** | Demand for Strictly, I'm a Celebrity, The Traitors, Big Brother, Love Island and others; game-show formats; specials betting interest. Log social posts against a show and see them marked on its demand chart |
| **09 SEO & Search Intelligence** | Rising and top related searches and every term year on year |
| **10 Search Console (CSV)** | Upload GSC exports per site and compare with Trends |
| **11 Reporting & Exports** | Copy-ready weekly flash per dashboard, CSV exports, data status |

`dashboard.html` is the whole dashboard in **one file** with the data built in. Use it to email or share a snapshot; it is rebuilt on every refresh.

Every chart has a **⤓ PNG** button (white background, title, legend and source line included) for slides and reports.

No paid tools, accounts or server needed: plain HTML plus a small Python script with **no dependencies**.

---

## Why a copy might not be updating

- **The single file (`dashboard.html`) is a snapshot.** It carries the data it was saved with and cannot fetch new data: browsers are not allowed to read Google Trends directly. The top bar shows how old the data is.
- **To get data that updates every day**, the project has to run somewhere: either hosted on GitHub (steps below, a daily job refreshes it and everyone opens one link), or on one computer with Python by running `python3 scripts/fetch_trends.py` each day (see `scripts/macos/`).

## Run your own copy (about 10 minutes, no coding)

1. **Create a GitHub repository** (private or public) and upload everything in this folder to it, keeping the folder structure (`.github/workflows/daily.yml` must keep its path; on a Mac press `Cmd + Shift + .` in Finder to see the hidden `.github` folder before you drag it in).
2. **Allow the workflow to save data**: repository **Settings → Actions → General → Workflow permissions → Read and write permissions → Save**.
4. **Run it once**: **Actions → Daily Google Trends refresh → Run workflow**. Tick *force* the first time.

From then on it refreshes **every morning (around 6am UK time)** by itself.


### Just look at it locally

Double-click `index.html`. The data is in `data/trends.js`, so it works straight from disk, no server needed.

### Refresh on your own computer instead of GitHub

```bash
python3 scripts/fetch_trends.py          # refresh whatever is due
python3 scripts/fetch_trends.py --force  # re-pull everything
```

To run it daily on a Mac, see `scripts/macos/README.md`.

---

## "Will it get blocked by Google Trends?"

Google does not offer an open, free Trends API (its official API is an invite-only alpha), so every free tool uses the same public endpoints the Trends website uses. Those are rate-limited. This project is built to stay well under the limits and to fail safe:

| What it does | Why |
|---|---|
| ~110 Google requests on a normal day (49 year-on-year terms plus 4 daily groups, two requests each), ~60 more about once a week | Year-on-year daily terms and daily groups refresh daily; 5-year weekly groups and related queries every 6 days (`ttl_hours` in `config.json`) |
| One request at a time, random 6–14 s gaps, one cookie session, browser headers | Looks like a person using the site, not a burst |
| Backs off 60 s → 120 s → 240 s on a 429, then gives up on that group | Retrying hard is what gets an IP flagged |
| Circuit breaker: 3 blocked groups in a row = stop calling Google for this run | Protects the IP for tomorrow |
| Random 0–15 min start delay, off-the-hour schedule | Avoids the top-of-hour rush |
| **Never overwrites good data with a failure** | The last good copy is kept and the dashboard shows a "stale" badge naming the group |

**GitHub's servers share IP addresses**, so Google blocks them more often than a home or office connection. If you see stale badges for several days running, use one of these (in order of effort):

1. **Run it on a laptop/desktop** that's on in the morning (`scripts/macos/README.md`). Residential/office IPs are rarely blocked at this volume. Commit and push the `data/` folder, or just open `index.html` locally.
2. **Add a SerpApi key** (paid service that runs Google Trends queries for you): repository **Settings → Secrets and variables → Actions → New repository secret**, name `SERPAPI_KEY`. The script then tries Google first and falls back to SerpApi only when blocked, so it uses few paid credits. It covers the 5-year and daily panels; the year-on-year daily pulls are Google-only. *The SerpApi path follows SerpApi's documented response format but has not been tested against a live key; run the workflow once with the secret set and check `data/status.json`.*
3. **Use a proxy you are allowed to use**: secret `TRENDS_PROXY`, e.g. `http://user:pass@host:port`.
4. **Official Google Trends API**: apply for the alpha at https://developers.google.com/search/apis/trends. It gives consistently scaled data and would replace the stitching below.

Check `data/status.json` (or the badge at the top of the dashboard) to see when each group last refreshed and from which source.

---

## Changing what's tracked

Everything is in **`config.json`**:

- `verticals`: the Sportsbook and Gaming dashboards. For each: `our_brands` (drawn in colour, summed as "our share"), `anchor` (the brand that sits first in every brand group so all brands share one scale), `category_terms` and `brand_terms` (pulled daily with year-on-year history), `related_terms`, and for Gaming `segments` (bingo / casino and slots).
- `tv.yoy_terms`: shows with daily year-on-year data on the TV page.
- `groups`: each group is **one Google Trends request of up to 5 terms**. Terms in a group share one 0–100 scale. Brand groups must all start with the same anchor brand (bet365) so they can be put on one scale.
- `ttl_hours`: how often a group is re-pulled.
- `yoy_daily`: terms pulled one request each, last 120 days plus the same weekdays one and two years earlier on one scale. These power the Overview, Weekly, Monthly and brand scorecard.
- `related.terms`: terms whose related queries and nation split are shown.
- `football_feed`: leagues pulled from ESPN's public scoreboard (no key) for fixtures and results, 120 days back and 60 ahead. Finished days are cached so a normal day needs few calls. The first run makes several hundred small calls.

### Fixture popularity score

Every football match gets a score so weeks can be compared with the week before and with the same week last year (364 days earlier, so weekdays line up):

`match score = competition weight × (0.5 + club A + club B) × 1.25 if it is a rivalry`

European ties with no UK club are multiplied by 0.3. A week's score is the sum of its matches. Liverpool v Manchester United in the Premier League scores 1.0 × (0.5 + 1 + 1) × 1.25 = 3.13.

Competition weights, club tiers (big club 1.0, well-supported club 0.5, European giant 0.5, other UK club 0.2, others 0.05), home-nation weights and the rivalry list are all in `config.json` under `fixture_popularity`. Edit them there and rebuild. Internationals count only when a home nation plays. The score is a judgement-based guide to expected UK interest, not a measured audience: it does not know kick-off slots, cup rounds or what is at stake. `football_feed.compare_years_back` controls how many earlier seasons are pulled for the comparison.

Fixtures are in **`data/fixtures.json`** (name, type, tier 1/2, start, optional end). Add league fixtures, boxing cards or campaigns you want marked. Run `python3 scripts/fetch_trends.py --build-only` after editing either file so `data/*.js` is rebuilt (the daily workflow does this for you).

---

## Logging social content against TV shows

On **TV & Entertainment**, pick a show, the platform, the date the post went live and paste its link. The post is marked on the show's daily demand chart and the table shows search interest on the day, against the same day last year, and the three days from the post against the seven days before. Posts stay in your browser. To share them with everyone, press **Copy all as JSON** and save it as `data/social.json`. This is timing evidence, not proof a post caused the change.

TV series dates live in `data/fixtures.json` with `"type": "tv"`; `"approx": true` marks dates not confirmed by the broadcaster.

## Adding Google Search Console data

Two ways, both on the **Search Console (CSV)** page:

1. **Just for you:** drag the CSVs onto the upload box. They stay in your browser (nothing is sent anywhere) and survive reloads on that device.
2. **For everyone:** commit them to `data/gsc/<property>/`, e.g. `data/gsc/skybet/Dates.csv`. Property folders: `skybet`, `paddypower`, `betfair`, `skyvegas`, `skybingo`, `skycasino`, `ppgames`, `ppbingo`, `betfaircasino`, `betfairbingo`, `other`. The daily workflow, or `python3 scripts/fetch_trends.py --build-only`, bundles them into `data/gsc.js`. Anything committed is visible to everyone who can open the dashboard.

Export from Search Console → Performance → Search results → **Country = United Kingdom** → date range up to 16 months (13+ needed for year-on-year) → Export → Download CSV, then unzip. Brand query patterns and the Trends brand each property is compared with are in `config.json` → `search_console`.

## How to read it (important)

- **Google Trends is relative interest, not volume**: a term's share of all UK Google searches, scaled 0–100 inside one request. A falling index can sit alongside flat absolute searches when total search grows. Check Search Console or Keyword Planner for absolute numbers.
- **Compare within a chart, not across panels.** Each panel is its own request with its own scale. Brands are joined through bet365.
- **Insufficient signal**: low-volume terms come back from Google with zero days. A week with two or more zero days, or an average under 3, is shown as "too sparse to compare" and left out of the averages (e.g. "bet builder" and "horse racing betting" daily).
- **The latest week/day is partial** and is left out of all comparisons.
- **Ambiguous terms**: "coral", "boxing" (Boxing Day), "world cup" (other sports) carry non-betting searches.
- **The forecast** is seasonal: the same weeks in the last two years, scaled by how the last 8 weeks compare to the same weeks in prior years (capped at ×0.5–×2). The shaded band is the range those two years imply. The back-test figure shows how far a forecast made 26 weeks ago was from what happened. It does not know about fixtures that move year to year.
- **Rising queries about sites "not on GamStop"** are flagged as a compliance/safer-gambling signal. They are unlicensed-operator demand, not a traffic target.

---

## Files

```
index.html                      the dashboard (Chart.js from cdnjs)
config.json                     terms, brands, refresh intervals
data/trends.json                all Google Trends data (source of truth)
data/trends.js, fixtures.js     the same data wrapped for the page (generated; fixtures.js includes matches)
data/fixtures.json              racing, darts, rugby, tournaments, market events (edit by hand)
data/matches.json               football fixtures and results (ESPN feed, generated)
data/status.json                last success / error per group
data/gsc/<property>/*.csv       optional shared Search Console exports
data/gsc.js                     those CSVs wrapped for the page (generated)
scripts/fetch_trends.py         fetcher (standard-library Python 3.9+)
scripts/macos/                  run it daily on a Mac instead of GitHub
.github/workflows/daily.yml     daily GitHub Action: fetch → commit → save dashboard.html
```

## Fixture sources (checked 23 Nov 2026)

Premier League season dates and 2026/27 festive schedule (premierleague.com, Sky Sports); UEFA Champions League 2026/27 calendar (uefa.com); Cheltenham Festival and Grand National 2026/2027 (The Jockey Club); PDC World Championship 2026/27 (Alexandra Palace, Sky Sports); Six Nations 2027 (IRFU); Royal Ascot 2027 (ascot.com); gambling duty changes (HM Treasury Budget 2025 measures). Fixtures move: re-check before planning around them.
