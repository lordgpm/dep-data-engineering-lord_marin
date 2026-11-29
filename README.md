# Project: Temporal Dynamics of Connection-Seeking in PH r4r Subreddits

## The Problem
Urban isolation is difficult to quantify. By analyzing the timestamps and intent (e.g., friendship, dating, late-night hookups) of r4r posts, this project identifies **"Peak Loneliness Hours."** Solving this helps answer:
* Are there specific hours, days, or weather conditions (e.g., rainy weekends) that trigger spikes in people seeking connection?
* This data can inform when community builders, event organizers, or mental health resources (like hotlines) should scale up availability.

## The Question
Which cities in Metro Manila exhibit the highest volume of digital connection-seeking posts per capita, and what types of social intent (friendship vs. romance) dominate each local area?

## The Audience
* Urban Planners and LGU Health Boards: To identify which specific high-density cities are experiencing structural isolation, allowing them to target local mental health initiatives or public social spaces. It could also lead to LGUs taking note of areas where there are more posts looking for hookups as it could help them start or expand safe sex programs.

* Commercial Developers & Community Builders: Co-working spaces, board game cafes, and lifestyle brands can use this to identify untapped local demand for spaces that facilitate casual, platonic human interaction ("friendliest cities").

## Data Sources
1. **Primary Data:** * **Reddit API (via PRAW):** Historical and streaming post data from local subreddits. 
   * **Location/URL:** https://www.reddit.com/dev/api/
   * *Coverage & Scope (Subreddit Targets):*
      * [*phr4r_2*](https://www.reddit.com/r/phr4r_2/) for category of *All*
      * [*phr4friends*](https://www.reddit.com/r/PhR4Friends/) for category of *Platonic*
      * [*phr4dating*](https://www.reddit.com/r/PhR4Dating/) for category of *Romantic*
      * [*dirtyphpr4r*](https://www.reddit.com/r/dirtyphpr4r/) for category of *Sexual*
   * *Extracted fields:* Timestamps (UTC), Title (for demographic/intent parsing), and Post Body.
   * *Timeframe:*  The project will only get properly-formatted r4r posts as data from the last year (July 2025 to July 2026)
   * **Limitations:** City-level data relies on voluntary location mentions in titles or post bodies; only about 36% of posts name a city. The official Reddit API also caps listing endpoints to the 1,000 most recent posts.
2. **Backup Data:** 
   * [**PullPush API**](https://pullpush.io/) for public API of archived Reddit posts
   * [**Arctic Shift**](https://arctic-shift.photon-reddit.com/) public API and download tools for archived Reddit posts.
   * **Role:** Used if PRAW API access is rate-limited, revoked, or fails to fetch older historical posts.
3. **Reference Data:**
   * [**PSGC (Philippine Standard Geographic Code), 2Q 2026**](https://psa.gov.ph/classification/psgc/) — official PSA publication listing all regions, provinces, cities, and municipalities. Used to canonicalize city names for location extraction (see `data/reference/metro_manila_gazetteer.csv`).
4. **Supplementary Data (Optional Context):**
   * [**Openweather API:**](https://openweathermap.org/api) Historical weather data to correlate rain/typhoons with post volume.
   * [**PH Holiday Calendar:**](https://www.officialgazette.gov.ph/nationwide-holidays/) To flag long weekends or holidays (e.g., Valentine's Day, Christmas).

## Week 5 - API Fundamentals & Request Handling
Completed enhancements to the data ingestion pipeline:
- Updated scripts/ingest.py to collect from all 4 subreddits (phr4r_2, phr4friends, phr4dating, dirtyphpr4r)
- Implemented proper error handling and rate limiting
- Added pagination support for retrieving larger datasets
- Ensured raw data is saved consistently to /data/raw/

## Week 8 - Transformation & SQL Analysis (M3)

### Data source actually used
Because the official Reddit API caps listings at the 1,000 most recent posts, the
historical corpus was pulled from the **Arctic Shift** archive
(https://arctic-shift.photon-reddit.com/), the documented backup source. Raw
exports (JSON/JSONL) stay out of the repo because they contain usernames and post
text, and the JSONL archives exceed GitHub's 100 MB limit. Keep them in
`data/raw/` locally; that folder is gitignored.

### Transformation (`scripts/transform.py`)
A deterministic, reproducible pipeline that turns raw exports into a clean,
analysis-ready dataset:
- Drops stickied/removed moderator posts, records missing id/title/date, deleted
  authors, and empty bodies.
- Deduplicates by `post_id` (Arctic Shift and PRAW exports overlap).
- Parses `seeker_age`, `seeker_gender`, `target_gender`, and `intent_tag` (X4Y)
  from titles via regex; missing tags are kept but flagged.
- Extracts the `city` via gazetteer-based geoparsing: aliases from
  `data/reference/metro_manila_gazetteer.csv` (canonical names from the PSGC
  2Q 2026 publication) are matched against `title + selftext` with
  word-boundary regex; blank when no city is mentioned.
- Converts `created_utc` to Asia/Manila (UTC+8) and derives `date_manila`,
  `hour_manila`, `day_of_week`, `year`, `month`.
- Maps each subreddit to an intent `category` (all/platonic/romantic/sexual).

Outputs:
- `data/processed/posts_clean.csv` — the shareable clean dataset (211,528 rows).
  It drops `title`, `selftext`, and `author` so it does not expose Reddit users
  or post text. Download the anonymized copy from Google Drive:
  https://drive.google.com/file/d/1TviGW2b6Kzbss_e4mwB3Ns4kdiNi4vE8/view?usp=drive_link
- `data/processed/posts_clean_full.csv` — the same rows with `title`, `selftext`,
  and `author`. This stays local and is gitignored; do not share or commit it.
- `data/processed/cleaning_log.md` — every cleaning decision, row counts per
  step, and validation checks. Same input always produces the same output.

### Processed schema (`posts_clean.csv`)
The shareable CSV has `post_id`, `subreddit`, `category`, `created_utc`,
Manila-local time fields (`created_datetime_manila`, `date_manila`,
`hour_manila`, `day_of_week`, `year`, `month`), engagement metrics (`score`,
`num_comments`), title-parsed fields (`seeker_age`, `seeker_gender`,
`target_gender`, `intent_tag`), and `city` (gazetteer-based geoparsing of title +
selftext). The full local CSV adds `title`, `selftext`, and `author`. Neither CSV
is tracked in git; both can be rebuilt with `scripts/transform.py`.

### SQL analysis (`scripts/analysis.sql` + `scripts/run_sql.py`)
`scripts/run_sql.py` loads the clean CSV into an in-memory SQLite `posts` table
and runs every query in `scripts/analysis.sql`, printing results as tables. It
uses only the Python standard library (no extra dependencies).

```bash
python3 scripts/transform.py   # build the clean dataset + cleaning log
python3 scripts/run_sql.py     # run the Week 8 analysis queries
```

Queries cover: volume by intent category, peak loneliness hours (Asia/Manila),
volume by day of week, Metro Manila cities ranked by volume with intent mix,
intent mix by hour, seeker gender split by intent, monthly trend, and the age
profile of connection seekers.

## Week 13-16 - Analysis & Insights (M4)

The analysis is in `notebooks/04_insights.ipynb`. Charts are saved in `output/figures/`.

**Added in M4 (I missed these in M3):**
- `data/reference/metro_manila_population.csv`: 2024 POPCEN population for the 16 NCR cities, with PSGC codes, from the [PSA PSGC cities table](https://psa.gov.ph/classification/psgc/cities). Used for the per-capita numbers. Pateros is left out (a municipality, not in that table, and only 3 posts).
- `data/reference/manila_daily_weather.csv`, pulled by `scripts/fetch_weather.py` from Open-Meteo (no API key). Used for the rain question.

**Analysis window:** Aug 2025 to Aug 2026. The archive is too thin before Aug 2025 to compare.

**Findings:**
- Posting peaks late at night. About 27% of posts are between 10 PM and 2 AM.
- Makati has the most posts per capita. Pasay leans toward sexual posts.
- Per capita, Makati's rate is about 3.9x Manila's and 4.9x Quezon City's. For community builders, that gap makes Makati the best first test for a late-night social space even though Manila and Quezon City reach more people.
- Rainy days have slightly fewer posts (about 530 vs 558 a day). Weekends have more (about 582 vs 517).
- Temperature shows no clear effect once you compare days within the same month.
- Men make up about 62% of posts. Women get more upvotes in every category and more comments where comments can be compared.

**Re-running:**

The M4 notebook needs `data/processed/posts_clean.csv`, which is not tracked in
git. Download the anonymized copy from the Drive link above and put it in
`data/processed/` first. If you want to rebuild it from raw exports instead, put
the raw JSON/JSONL files in `data/raw/` and run `python3 scripts/transform.py`.

```bash
pip install -r requirements.txt
python3 scripts/fetch_weather.py
jupyter nbconvert --to notebook --execute --inplace notebooks/04_insights.ipynb
```

### City matching note

The matcher scans `title + selftext`, lowercases the text, and returns the first
city alias it finds. Aliases are checked longest-first, so "Quezon City" wins over
"QC". "Metro Manila" is removed before matching because it names the region, not
a city, so a post that only says "Metro Manila" gets a blank `city` and is left
out of the city charts. A post that names two cities gets the first one mentioned,
not both; for example, "Makati or Taguig" is tagged Makati.

## Phase 5 - Path B: Advanced EDA & KPIs (M5)

I am taking Path B. The project question is descriptive, so this phase extends
the city and intent analysis instead of forcing a predictive model.

- `notebooks/05_segments.ipynb` compares cities, age bands, and months. It saves
  `fig6`-`fig12` in `output/figures/` and the aggregate KPI tables in
  `output/tables/` (committed so downstream steps can reuse them without a rerun).
- `reports/m5_stakeholder_brief.md` is the one-page brief for community builders
  and LGU health teams.

**KPIs:** posts per 100,000 residents, late-night share (10 PM to 2 AM), platonic
posts per 100,000, and sexual posts per 100,000. City KPIs use city-tagged posts
in the 16 NCR cities; the monthly late-night trend and age-band intent shares use
all posts and are labeled accordingly. The city table also shows general r4r and
romantic rates. The four categories are subreddits, not a text-level intent
classifier, so I compare them separately instead of pooling them into one intent
share. Definitions and caveats are in the notebook.

**Run after the M4 notebook (optional if reusing committed outputs):**

```bash
jupyter nbconvert --to notebook --execute --inplace notebooks/05_segments.ipynb
```

**Main findings:** On city-tagged posts, Makati has the highest per-capita volume
and the highest platonic and sexual posts per 100,000 in every month. Pasay has
the most sexual-skewed mix; Muntinlupa and Taguig have the highest platonic
shares. Across the 12 full months, NCR city-tagged platonic posts per 100,000
stay flat (~4-5/month) while sexual posts per 100,000 climb from ~2 to ~12/month.
Under-30 posters lean platonic while 35+ leans sexual (all age-tagged posts).
Late-night share is stable at about 26-28% (all posts).

The notebook also compares city-tagged and untagged posts. Untagged posts are
more late-night and more platonic, so the city results are a city-only view, not
a description of all posts.

## Live Dashboard (M6)

The project is deployed to GitHub Pages:
https://lordgpm.github.io/dep-data-engineering-lord_marin/

`dashboard/index.html` is a single static page that presents the question, the
KPIs, and the charts for someone who has not seen the project before. The
figures it uses are copied into `dashboard/assets/` because the Pages workflow
(`.github/workflows/pages.yml`) only uploads the `dashboard/` folder. Any push
to `main` that touches `dashboard/` redeploys the site automatically.

A short demo script is in `reports/demo_script.md`.

## Setup Instructions
To set up the data ingestion environment:

1. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

2. **Configure Reddit API credentials**:
   - Copy the example environment file: `cp .env.example .env`
   - Fill in your Reddit API credentials in the `.env` file:
     - `REDDIT_CLIENT_ID`: Your Reddit app client ID
     - `REDDIT_CLIENT_SECRET`: Your Reddit app client secret
     - `REDDIT_USER_AGENT`: A unique user agent string for your app

## Running the Ingestion Script
To run the data ingestion script:

```bash
python scripts/ingest.py
```

This will:
- Fetch posts from all 4 subreddits (phr4r_2, phr4friends, phr4dating, dirtyphpr4r)
- Save individual subreddit data to `/data/raw/`
- Create a combined dataset in `/data/raw/`
- Display progress information during execution

