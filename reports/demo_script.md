# Demo script: connection-seeking in Metro Manila r4r posts

Target length: 5 to 10 minutes. The live page is
https://lordgpm.github.io/dep-data-engineering-lord_marin/ — scroll it while
talking instead of using slides.

## 1. The question (1 min)

- Urban isolation is hard to measure. I used public r4r posts as a proxy:
  people literally writing "looking for" posts, with timestamps and city tags.
- Question: which Metro Manila cities post the most per resident, when do they
  post, and what kind of connection are they after?
- Audience: community builders and LGU health teams deciding where to pilot
  social spaces or outreach.

## 2. Data and pipeline (1-2 min)

- Four subreddits: phr4r_2 (general), phr4friends (platonic), phr4dating
  (romantic), dirtyphpr4r (sexual). Categories are subreddits, not a classifier.
- Official Reddit API caps at 1,000 recent posts, so the historical corpus came
  from the Arctic Shift archive. Aug 2025 to Aug 2026, 197,082 posts after
  cleaning.
- Pipeline: ingest, transform (Manila time, title tags, gazetteer city match),
  SQL checks, two notebooks. Deterministic: same inputs, same outputs.
- Privacy: raw exports with usernames and post text stay local; the committed
  dataset and tables are anonymized aggregates.

## 3. Findings (3 min, scroll the page)

- Timing: about 27% of posts land between 10 PM and 2 AM, and the monthly
  late-night share stays in a 26-28% band. Stable enough to schedule around.
  Rain does not increase posting; weekends matter more.
- Cities: Makati is about 2,894 posts per 100k residents, 3.9x Manila and 4.9x
  Quezon City. It leads every month, so it is not a one-month spike.
- Intent: Pasay is the most sexual-skewed city (36.1% of its posts), but
  Makati still has the bigger sexual market per resident (400 vs 155).
  Muntinlupa and Taguig lean platonic.
- Trend: platonic posts per 100k are flat at 4-5 a month; sexual posts per 100k
  climbed from about 2 to about 12 over the year.
- Who: under-30 posts lean platonic, 35+ leans sexual. Men post more overall,
  women get more upvotes.

## 4. Caveats (1 min)

- Only 36% of posts name a city. Untagged posts are more late-night and more
  platonic, so the city view understates both.
- First city wins when a post names two. Small cities can swing on a few
  hundred posts.
- Descriptive rates, not causation. Reddit posters are not a representative
  sample.

## 5. So what (1 min)

- Pilot a general social space in Makati; sexual-skewed outreach in Pasay;
  friendship programming in Muntinlupa and Taguig.
- If one city first: Makati for overall demand, Pasay for a sexual-skewed
  audience.
- Next steps would be validation against actual event attendance, and a
  classifier for post-level intent instead of subreddit labels.

## Likely questions

- Why per 100k instead of raw counts? City sizes differ by 20x; raw counts
  just rank population.
- Why split tagged and untagged? They behave differently, and pooling them
  would hide how much the city view leaves out.
- Is the sexual trend real or a subreddit artifact? It shows up in all five
  focus cities separately, not just in the pooled NCR rate.
- What about Pateros? A municipality, not in the PSGC cities table, and only
  3 posts; left out.
