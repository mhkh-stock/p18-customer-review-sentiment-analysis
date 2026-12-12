# P18 — Customer Review Sentiment Analysis: Full Documentation

I am Muhammad Hashir. I built this project as a sample delivery for a service I offer online store owners: read what customers actually wrote, score how they feel, and say in numbers which product, category, and channel draw the complaints, what the complaints are about, and what to fix first.

This document explains the whole project in order. It covers the problem, the data, the build, the scoring method, the calculations, the checks, and the limits. Every number in this document comes from the code or the sample data in this repo. I checked each number before writing it.

One warning first. The store in this sample, "BazaarHub.pk", is fictional. All 780 reviews are SAMPLE data. I generated them with a script in this repo. No real store, customer, or order is involved. The analysis method is the real product here. The numbers only prove that the method works.

## 1. Overview

This project turns a file of customer reviews into a sentiment report.

The input is one CSV file. Each row is one review, with its date, product, category, channel, star rating, and the review text itself. The outputs are:

- A 2-page PDF report with the headline, category and channel tables, a monthly trend, a sentiment-vs-stars cross-tab, complaint themes, and 3 recommendations.
- An Excel workbook with 7 sheets and live formulas, so the owner can re-run it on next month's reviews.
- A markdown findings report and a machine-readable JSON summary with every figure.
- Six processed CSV files: all reviews scored, plus summaries by category, channel, month, product, and complaint theme.
- A SQLite database and 7 SQL queries that reproduce the same report in SQL.

The sample covers 6 months, Thursday 1 January to Tuesday 30 June 2026, which is 181 days. There are 780 reviews across 15 products, 5 categories, and 3 channels.

The key design choice is transparency. Sentiment is scored by an open lexicon in `src/sentiment.py`: two plain word lists, 63 positive words and 69 negative words, plus 21 negation words. There is no API and no machine-learning model. A client can read the lists, argue with them, and edit them. Every score can be traced back to the exact words that produced it. That traceability is the point of the service, and section 7 explains the scoring in full.

The second design choice is that the same logic exists three ways, and the three must agree. The Python in `src/analyze.py`, the SQL in `sql/analysis_queries.sql`, and the workbook's live formulas all compute the same totals from the same raw file. `src/checks.py` runs 170 checks across all of them. A mistake in any one path shows up as a failure.

Every number in the outputs is recomputed from the raw CSV by the scripts. Nothing is typed into the report by hand. The store name, the period label, and some recommendation wording are written into the scripts for the sample, and section 12 states that plainly.

The tools are plain on purpose:

- Python 3.12 with openpyxl 3.1.2 for the workbook, reportlab 5.0.1 for the PDF, and matplotlib 3.8.4 for the chart, pinned in `requirements.txt`.
- SQLite through Python's built-in `sqlite3` module. No database server.
- CSV data from a store's review export. The scripts never log in to any store, marketplace, or social account.

There is no server, no paid service, and no external API in this project.

## 2. Business problem

A store owner watches the average star rating. The average cannot tell them whether customers are happy with the product and angry about the delivery, or the other way round.

So the owner guesses. The guess usually fixes the wrong thing: a discount on a product whose real problem is damaged parcels, or new packaging for a product customers simply dislike. Meanwhile the answer sits in the review text nobody has time to read. A store with 780 reviews in 6 months cannot read them all and count what they say by hand.

Star ratings alone also mislead. In this sample, 5 five-star reviews carry negative text and 5 one-star reviews carry positive text. An owner who only watches stars never sees those customers.

The business question behind this project is:

> "What do my customers actually think?"

That gave me five requirements for the build:

1. **Score the words, not just the stars.** Every review gets a sentiment from its text, and the report compares text against stars instead of hiding the disagreement.
2. **Show where the complaints sit.** Sentiment by category, by channel, and by product, because "fix what" is a product and channel decision before it is anything else.
3. **Count what the complaints are about.** Complaint themes counted from the text itself, so "damaged product" is a measured count, not an impression.
4. **Show the trend.** Month by month, so the owner can see whether fixes are working.
5. **End with fixes in priority order.** Three recommendations, each with its number attached. A data dump with no order is not advice.

One more requirement sits under all five: the client must be able to see why every review scored the way it did. That is why the method is an open word list and not a black-box model.

## 3. What it delivers

The deliverables are a 2-page PDF report and a live Excel workbook, backed by a markdown report, a JSON summary, six processed CSV files, and a SQLite database with SQL queries.

An honest note on where the files live. The PDF, the workbook, the chart image, and the database are binary files. They are built by the scripts and they exist in my local copy, but they are not committed to this GitHub repo. The repo carries the raw data, the processed CSV files, the markdown report, the JSON summary, and every script needed to rebuild the rest. Section 10 gives the rebuild steps, and section 13 lists exactly what is in the repo and what is local-only.

**The PDF report** (`outputs/sentiment_report.pdf`, built locally, 2 pages, A4) carries, in order:

- **Headline.** 780 reviews at an average of 3.37 stars. 408 are positive (52.31%), 155 neutral (19.87%), and 217 negative (27.82%). Stars and text agree in 89.87% of reviews.
- **Sentiment by category table.** Electronics is the worst category at 39.18% negative; Grocery is the best at 22.86%. Worst product: AirBuds Pro at 46.27% negative. Best: Basmati Rice 5kg at 15.0%.
- **Sentiment by channel table.** Daraz is the most negative channel at 32.96% negative, against 20.65% on WhatsApp / Instagram.
- **Month-by-month table and chart.** Negative sentiment moved −8.82 points from January (33.98%) to June (25.16%).
- **Sentiment-vs-stars cross-tab.** Including the 5 five-star reviews with negative text and the 5 one-star reviews with positive text.
- **Complaint themes table.** Damaged product leads with 121 reviews. 203 reviews mention at least one theme.
- **3 recommendations**, each built from the computed numbers.
- **Method note.** The lexicon method and its limits, stated in the report itself.

**The Excel workbook** (`outputs/customer_review_sentiment_report_SAMPLE.xlsx`, built locally) has 7 sheets: Dashboard, Reviews, Sentiment by Category, Sentiment by Channel, Monthly Trend, Themes, and Method. Every KPI and summary number is a live formula over the Reviews sheet. The Dashboard also has a monthly negative-% chart and best/worst month cells. Section 8 describes each sheet.

**The markdown report** (`outputs/sentiment_report.md`, in this repo) holds the same findings as text tables, including the worst-5 products table that the PDF only summarises in one line.

**The JSON summary** (`outputs/summary.json`, in this repo) holds every figure in machine-readable form: the mix, categories, channels, months, products, cross-tab, themes, and the 3 actions. The PDF is built from this file.

**The processed CSV files** (`data/processed/`, in this repo) hold all 780 reviews with their score and sentiment attached, plus one summary file each for category, channel, month, product, and theme.

**Checks.** `src/checks.py` runs 170 checks over the raw data, the JSON, the processed CSV files, the SQL, the workbook formulas, a LibreOffice recalculation of the workbook, and the PDF. All 170 pass on the sample. Section 9 lists what they cover.

**Package note.** `PACKAGE-NOTE.md` describes how I sell this as a service, with three tiers. That file is about the offer, not the build, so I only mention it here and in the file list.

What this project does not deliver is just as clear. It does not collect or scrape reviews. It does not reply to reviewers or manage reputation. It is not a machine-learning model, and it never claims to be. Section 12 covers these limits in full.

## 4. Data

The data file is `data/raw/reviews_SAMPLE.csv`. It is in this repo. It holds 780 SAMPLE reviews for the fictional store BazaarHub.pk, dated 1 January to 30 June 2026. The reviews fall on 178 distinct days inside the 181-day window.

I generated the file with `src/generate_data.py`. The script uses random seed 20261114. Re-running it reproduces the identical CSV. I verified this in a clean copy: the regenerated file is byte-identical to the one in the repo. Anyone can regenerate the data and get the same numbers I report here.

The generator is built to behave the way a real store's reviews usually behave, so the analysis has a realistic shape to find. The design, stated openly:

- **15 products in 5 categories**, 3 products each. Electronics: AirBuds Pro, Smart Watch X2, Power Bank 10000mAh. Fashion: Cotton Lawn Suit, Men's Kurta, Classic Sneakers. Home & Kitchen: Non-Stick Cookware Set, LED Table Lamp, Storage Organizer Box. Beauty: Glow Face Serum, Herbal Shampoo, Matte Lipstick Set. Grocery: Basmati Rice 5kg, Desi Ghee 1kg, Green Tea Pack.
- **3 channels** with fixed weights: Website 45%, Daraz 35%, WhatsApp / Instagram 20%.
- **Sentiment differs by product on purpose.** AirBuds Pro carries a +22-point negativity shift, so it is the problem product. Glow Face Serum and Basmati Rice 5kg carry negative shifts, so they are liked.
- **Sentiment differs by channel on purpose.** Daraz carries a +8-point negativity shift, because marketplace delivery draws complaints. WhatsApp / Instagram carries −8 points.
- **Sentiment improves by month on purpose.** The negative share falls 2 points a month, as if the store is fixing its delivery. Review volume also grows through the half year.
- **Review text comes from sentence pools.** 18 positive sentences, 20 negative, 12 neutral. Each review is 2 sentences drawn from one pool. There are 479 distinct review texts among the 780 rows, so texts repeat, as short real reviews also repeat.
- **Stars mostly follow the text.** Positive text gets 4 or 5 stars, negative gets 1 or 2, neutral mostly gets 3. About 5% of reviews deliberately get stars that contradict their text, because real files contain those and the report must count them.

I state the generator's shape openly for a reason. The sample is designed so AirBuds Pro, Electronics, and Daraz come out worst, and so the trend improves. The analysis then finds that pattern. On a real client's export, the pattern will be whatever their data says, and the same code will report it. The method is the product. The pattern in the sample is illustrative, not evidence about any real store.

One more honesty point about the sample. The sentence pools use words from the same lexicon that scores them. So the sample proves the pipeline counts correctly. It does not prove the lexicon reads real customer language with any particular accuracy. Section 12 repeats this, because it matters.

The CSV has 8 columns:

| Column | Meaning |
|---|---|
| `review_id` | Review key, RB-0001 to RB-0780, in date order. Unique. |
| `date` | Review date, `YYYY-MM-DD`. |
| `month` | Month key, `YYYY-MM`. Always matches the date prefix. |
| `product` | One of the 15 products. Each product maps to exactly one category. |
| `category` | One of Electronics, Fashion, Home & Kitchen, Beauty, Grocery. |
| `channel` | Website, Daraz, or WhatsApp / Instagram. |
| `stars` | Star rating, integer 1 to 5, as the customer left it. |
| `review_text` | The review itself, 2 sentences in the sample. Never empty. |

Totals across the 780 reviews, recomputed from the CSV: 408 positive (52.31%), 155 neutral (19.87%), 217 negative (27.82%), average 3.37 stars, average sentiment score 1.48. The star distribution is 134 one-star, 116 two-star, 102 three-star, 180 four-star, and 248 five-star reviews. Sentiment scores run from −5 to +6. Every product has at least 32 reviews, every channel at least 155, and every month at least 103, so no headline share rests on a tiny base. The smallest product base is Desi Ghee 1kg at 32 reviews.

The processed files in `data/processed/` are derived from this file by `src/analyze.py`: `reviews_scored.csv` with all 780 reviews plus score and sentiment, and five summary files with 5 category rows, 3 channel rows, 6 month rows, 15 product rows, and 8 theme rows.

`data/README.md` in this repo holds the data dictionary and the known quirks. This section repeats the essentials so the document stands alone.

For a real client, I replace this CSV with their review export in the same 8 columns. The category, channel, and month lists are written into the analysis scripts for the sample, so a client with different categories, channels, or months needs those lists updated first. Sections 10 and 12 explain this plainly.

## 5. Architecture / pipeline

The pipeline has six small scripts and one shared method module. Each script does one job.

```text
src/generate_data.py ──▶ data/raw/reviews_SAMPLE.csv
        (seed 20261114)             │
                                    ▼
src/sentiment.py ──────▶ src/analyze.py ──▶ data/processed/*.csv (6 files)
(the lexicon, shared)          │            outputs/summary.json
                               │            outputs/sentiment_report.md
                               ▼
                        src/build_sqlite.py ──▶ data/processed/reviews.db
                               │                (local-only, rebuildable)
                               ▼
                        src/build_workbook.py ──▶ outputs/customer_review_
                               │                  sentiment_report_SAMPLE.xlsx
                               │                  (local-only, 7 sheets)
                               ▼
                        src/build_report.py ──▶ outputs/monthly_sentiment.png
                                                outputs/sentiment_report.pdf
                                                (local-only, 2 pages)
src/checks.py ──▶ 170 checks over the data, JSON, CSVs, SQL, workbook,
                  LibreOffice recalc, and PDF
```

**Step 1: generate.** `src/generate_data.py` writes the SAMPLE CSV and prints the review count, date range, sentiment counts, and star agreement. It is only needed to reproduce the sample. A real client's export takes its place, and this step is skipped.

**Step 2: analyse.** `src/analyze.py` reads the raw CSV, scores every review with the lexicon, and recomputes every figure: the mix, breakdowns by category, channel, month, and product, the sentiment-vs-stars cross-tab, the complaint themes, and the 3 recommendations. It writes the six processed CSV files, `outputs/summary.json`, and `outputs/sentiment_report.md`. It prints the headline as a quick sanity check.

**Step 3: load the database.** `src/build_sqlite.py` deletes any old database, applies `sql/schema.sql`, and loads the reviews into SQLite, scoring each one with the lexicon as it loads. It prints the loaded count, product and channel counts, and the negative count.

**Step 4: build the workbook.** `src/build_workbook.py` reads the raw CSV, scores each review, and builds the 7-sheet workbook. The Reviews sheet holds the data. Every other sheet is live formulas over it. Section 8 describes the sheets.

**Step 5: build the report.** `src/build_report.py` reads `outputs/summary.json`, draws the monthly chart with matplotlib, and assembles the 2-page PDF with reportlab. It does not read the raw CSV itself. The JSON is its single source, so the PDF can never disagree with the analysis.

**Step 6: check.** `src/checks.py` recomputes everything from the raw CSV and compares the JSON, the processed CSV files, the SQL queries, the workbook formulas, a LibreOffice recalculation, and the PDF against that recompute. It exits with a failure code if any check fails. Section 9 gives the details.

One design point runs through the build. The report text is assembled from computed values, not typed around them. The headline figures, the tables, and the numbers inside the recommendations all come from variables the scripts calculated from the CSV. If the data changes, the report changes with it.

There are honest exceptions, and I name them here rather than bury them. The store name "BazaarHub.pk", the period labels, the category, channel, and month lists, and some recommendation wording are written into the scripts for the sample. For example, the third recommendation always says "Fix delivery on" the worst channel and mentions Daraz fulfilment, which fits this sample and must be checked against a real client's data. Section 12 repeats this.

## 6. Database design

The database is SQLite. It is built by `src/build_sqlite.py` from `sql/schema.sql`. The database file, `data/processed/reviews.db`, is local-only and not in this repo, because it is fully rebuildable from the raw CSV and the scripts. The schema and the queries are in the repo, in `sql/`.

The design is a small star schema: one fact table and two dimension tables.

**`fact_reviews`** — one row per review, 780 rows in the sample:

| Column | Type and rules |
|---|---|
| `review_id` | TEXT, primary key |
| `review_date` | TEXT, not null, `YYYY-MM-DD` |
| `month` | TEXT, not null, `YYYY-MM` |
| `product` | TEXT, not null, foreign key to `dim_product` |
| `category` | TEXT, not null |
| `channel` | TEXT, not null, foreign key to `dim_channel` |
| `stars` | INTEGER, not null, check 1 to 5 |
| `review_text` | TEXT, not null, check length above 0 |
| `sentiment_score` | INTEGER, not null |
| `sentiment` | TEXT, not null, check in Positive, Neutral, Negative |

**`dim_product`** — one row per product, 15 rows. `product` is the primary key and `category` is not null. This table states which category each product belongs to.

**`dim_channel`** — one row per channel, 3 rows. `channel` is the primary key.

Five indexes support the report queries: on month, category, channel, product, and sentiment in `fact_reviews`.

Two design points matter.

First, the sentiment score and label are stored with the review. They are scored by the lexicon in `src/sentiment.py` at load time. So the SQL, the Python, and the workbook all read the same scored rows. The SQL never re-implements the lexicon. It aggregates scores that the one shared method produced. That is what makes the three-way agreement check meaningful.

Second, `category` is stored on the fact row as well as in `dim_product`. That is a deliberate denormalisation for a small report database: the category queries group directly on the fact table without a join. The honest cost is that nothing in the schema stops a fact row's category from disagreeing with `dim_product`. In this project both come from the same CSV row at load time, and the checks confirm each product maps to exactly one category. Section 12 notes the limit.

The checks enforce the shape in the data itself: stars outside 1 to 5 cannot load, empty review text cannot load, and a sentiment label outside the three values cannot load. A bad client file fails at load, loudly, instead of producing a quiet wrong report.

## 7. Transformation & analysis logic

This section lists every calculation the scripts make, so the logic can be checked against the CSV.

### The lexicon score

The method lives in `src/sentiment.py`. It is shared by the generator, the analysis, the database loader, the workbook builder, and the checks, so there is exactly one definition of sentiment in the project.

- The review text is lowercased and split into word tokens.
- Each token is looked up in two lists: 63 positive words (for example excellent, great, happy, recommend, fast, genuine, affordable) and 69 negative words (for example bad, terrible, damaged, broken, late, rude, overpriced, refund).
- A sentiment word that follows a negation word within two tokens counts the other way round. There are 21 negation words, including not, no, never, don't, didn't, can't, hardly, and barely. So "not good" counts as one negative hit, and "not bad" counts as one positive hit.
- Score = positive hits − negative hits, after the negation flip.
- Score of 1 or more is Positive. Score of −1 or less is Negative. Score of exactly 0 is Neutral.

Two worked examples from the method itself: "Not bad at all, in fact very good" scores +2 and is Positive, because "bad" is flipped by "not" and "good" counts normally. "The product is not good" scores −1 and is Negative.

In the sample, scores run from −5 to +6. All 155 neutral reviews score exactly 0. Positive reviews score +4, +5, or +6. That clean separation is a property of the generated sample, whose sentences come from pools built on lexicon words. Real review text will produce weaker scores near zero, and section 12 says what that means.

One quirk to state plainly: "never" is both a negation word and a negative word. In "never happy", the negation flips "happy" to a negative hit and "never" itself also counts as a negative hit, so the phrase scores −2. The direction is right. The double count is a known roughness in the lists.

### Complaint themes

Themes are counted from the text with keyword phrases, also defined in `src/sentiment.py`. There are 8 themes and 56 phrases in total:

| Theme | Phrases | Example phrases |
|---|---|---|
| Late delivery | 7 | late delivery, arrived late, took too long |
| Damaged product | 9 | damaged, broken, cracked, torn, defective |
| Size / fit | 8 | too small, wrong size, did not fit |
| Price | 7 | overpriced, too expensive, not worth |
| Poor quality | 6 | poor quality, bad quality, cheap quality |
| Packaging | 6 | bad packaging, no packaging, packing was bad |
| Customer service | 7 | no reply, no response, rude staff |
| Wrong item | 6 | wrong item, wrong colour, not what i ordered |

A review counts once per theme if any of the theme's phrases appears in its text, case-insensitive. A review that says "damaged" twice still counts once for Damaged product. A review can count in several themes. In the sample, 66 reviews mention exactly 1 theme, 81 mention 2, 54 mention 3, and 2 mention 4. That is why the theme counts add up to more than the 203 reviews that mention at least one theme.

Every themed review in the sample is a negative review: 203 of the 217 negative reviews mention a theme, and no positive or neutral review does. That follows from the phrases being complaint phrases. 14 negative reviews mention no theme at all. Their text is unhappy without naming a counted complaint.

### Breakdowns

For every group — overall, each category, each channel, each month, each product — the analysis computes the same set: review count, positive, neutral, and negative counts, each share as a percentage rounded to 2 decimals, average stars, and average sentiment score. One shared function computes all of them, so no group is calculated differently from another.

Products are sorted worst-first by negative share. The worst product is the first row, AirBuds Pro at 46.27%. The best is the minimum, Basmati Rice 5kg at 15.0%. Ranking is by negative share alone. Review count is shown beside every share, because a share on a small base means less. Green Tea Pack is 4th worst at 33.33%, but on only 33 reviews.

Months also carry the month-on-month change in negative share, in points. January has no previous month, so its change is blank. The headline trend is June minus January: 25.16 − 33.98 = −8.82 points. The months in between are shown as measured, never smoothed. May breaks the improvement, jumping +6.40 points to 29.13%, and the report shows that jump instead of hiding it.

### Sentiment vs stars

Each review's sentiment is crossed with its star band: 1–2 stars, 3 stars, or 4–5 stars. Agreement means positive text with 4–5 stars, neutral text with 3 stars, or negative text with 1–2 stars. That exact definition is stated next to the number wherever it appears.

| Sentiment | 1–2 stars | 3 stars | 4–5 stars | Total |
|---|---|---|---|---|
| Positive | 16 | 0 | 392 | 408 |
| Neutral | 27 | 102 | 26 | 155 |
| Negative | 207 | 0 | 10 | 217 |

Agreement is 392 + 102 + 207 = 701 of 780 reviews, which is 89.87%. Disagreement is 79 reviews, 10.1%. The sharpest disagreements are counted separately: 5 five-star reviews with negative text, and 5 one-star reviews with positive text. Note that 53 of the 79 disagreements are neutral text with 2 or 4 stars. Those are mild cases, and they count as disagreement only because the definition is exact. The report states the definition so the owner can judge.

### The three recommendations

The recommendations are built from the computed numbers, in this order:

1. **Worst product first.** The product with the highest negative share, with its count, share, and points above the store average. In the sample: AirBuds Pro, 31 of 67 reviews negative, 46.27%, 18.5 points above the store average of 27.82%.
2. **Top complaint theme.** The theme with the highest count, with its share of all reviews and of negative reviews. In the sample: Damaged product, 121 reviews, 15.51% of all, 55.76% of negative.
3. **Worst channel.** The channel with the highest negative share, against the best channel. In the sample: Daraz at 32.96% (88 of 267), against 20.65% on WhatsApp / Instagram.

The titles and numbers are computed. Some advice wording around them is written for the sample, as sections 5 and 12 state.

### The same logic in SQL and in the workbook

`sql/analysis_queries.sql` holds 7 queries: Q1 overall mix, Q2 by category, Q3 by channel, Q4 monthly trend, Q5 the 9-cell cross-tab, Q6 the 8 theme counts, and Q7 all 15 products worst-first. Q6 repeats the theme phrases as SQL `LIKE` patterns, the same 56 phrases as the Python. Q5 builds all 9 cells with a cross join, including the two cells that are zero, so a missing combination can never silently vanish.

The workbook computes the same totals with live formulas: `COUNTIF` and `COUNTIFS` over the Reviews sheet for counts, `AVERAGE` and `AVERAGEIFS` for averages, `SUM` and `SUMIFS` over per-review theme flags for themes. Each theme flag on the Reviews sheet is a live `SEARCH` formula over the review text, so the workbook counts themes from the text itself, the same way the Python and SQL do. Best and worst month negative share use `MAXIFS` and `MINIFS`, written with the `_xlfn.` prefix so both Excel and LibreOffice calculate them. The plain form shows an error in LibreOffice.

## 8. Outputs

The project produces ten output files. Two are in this repo. The rest are built locally by the scripts and are not committed, because they are binary or rebuildable. I state which is which for every file, so nobody clones the repo and wonders where the PDF is.

**In this repo:**

- **`outputs/sentiment_report.md`** — the findings report as markdown. Headline, category, channel, cross-tab, monthly, worst-5 products, and theme tables, then the 3 recommendations. Every number is written by `src/analyze.py` from the data.
- **`outputs/summary.json`** — the machine-readable summary. The mix, categories, channels, months, products, cross-tab, agreement, themes, and actions. The PDF is built from this file.
- **Six processed CSV files** in `data/processed/` — `reviews_scored.csv` (780 reviews with score and sentiment), `category_summary.csv` (5 rows), `channel_summary.csv` (3 rows), `monthly_summary.csv` (6 rows), `product_summary.csv` (15 rows, worst-first), and `theme_summary.csv` (8 rows). These sit under `data/`, but they are outputs of the analysis, so I list them here as well as in the file structure.

**Built locally, not in this repo:**

- **`outputs/sentiment_report.pdf`** — the deliverable. 2 pages, A4, about 50 KB in my local copy. It carries the SAMPLE warning, headline, category and channel tables, monthly table and chart, cross-tab, theme table, 3 recommendations, and method note. I confirmed the page count from the file itself.
- **`outputs/customer_review_sentiment_report_SAMPLE.xlsx`** — the working report, about 264 KB in my local copy. Seven sheets:
  - *Dashboard* — 10 KPI formulas (total, positive, neutral, negative, negative %, positive %, average stars, average score, agreement, five-star-negative count), a monthly trend table, best/worst month cells, and a negative-%-by-month bar chart.
  - *Reviews* — all 780 reviews in 19 columns: the 8 input columns, sentiment score and sentiment as values, 8 live theme-flag formulas, and a has-theme flag. Header row frozen, review text wrapped.
  - *Sentiment by Category* — 5 categories, live `COUNTIFS` over Reviews, with a total row.
  - *Sentiment by Channel* — 3 channels, same shape.
  - *Monthly Trend* — 6 months, same shape.
  - *Themes* — 8 themes with reviews mentioning, % of all, and % of negative, summed live from the Reviews flags, plus the 203 reviews mentioning at least one theme.
  - *Method* — how to read the workbook, the lexicon and its limits, and how to re-verify.
- **`outputs/monthly_sentiment.png`** — the monthly positive-% vs negative-% grouped bar chart on its own, 1200 × 480 pixels. The same chart is embedded in the PDF.
- **`data/processed/reviews.db`** — the SQLite database described in section 6, about 274 KB in my local copy.
- **`outputs/.recalc/customer_review_sentiment_report_SAMPLE.xlsx`** — a LibreOffice-recalculated copy of the workbook. It exists only so the checks can read the calculated formula values. The `.gitignore` excludes it. It is a verification artefact, not a deliverable.

One gap in the outputs, stated plainly: the workbook has no product sheet, and the PDF has no product table. Product detail lives in `product_summary.csv`, the JSON, and the markdown report's worst-5 table. The PDF names only the worst and best product in one line.

## 9. Data-quality checks

`src/checks.py` holds 170 checks. I ran it on the sample and all 170 pass. The expected values are recomputed from the raw CSV at the top of the script, scoring every review with the lexicon, and every other artefact is compared against that recompute. If the data changes, the checks fail loudly instead of silently disagreeing with the report.

The checks fall into eight groups.

**Raw file shape and integrity (15 checks).** 780 rows. Dates span 2026-01-01 to 2026-06-30. Exactly 6 months, 5 categories, 3 channels, and 15 products, matching the expected lists. Stars all in 1 to 5. No empty review text. Review IDs unique and in RB-#### form. Each product maps to exactly one category. Month matches the date prefix on every row. Every product has at least 20 reviews, every channel at least 100, and every month at least 90, so no share rests on a tiny base.

**Recomputed headline numbers (42 checks).** Positive + neutral + negative equals the total. Positive share is 52.31%, negative share 27.82%, average stars 3.37, average score 1.48. Each category, channel, and month negative share recomputes from its counts. Worst category is Electronics, best is Grocery. Worst channel is Daraz, best is WhatsApp / Instagram. The January-to-June trend is −8.82 points. Worst product is AirBuds Pro at 46.27%, best is Basmati Rice 5kg at 15.0%. Agreement is 89.87%. Five-star-negative is 5 and one-star-positive is 5. Cross-tab rows sum to the mix. Each theme count recomputes from the text. Top theme is Damaged product at 121. Themed reviews are 203, all of them negative.

**JSON and processed CSV files (32 checks).** The JSON total, mix, average stars, worst and best product, worst category, worst channel, agreement, disagreement counts, and top theme match the recompute. JSON categories, channels, months, themes, and cross-tab match row by row. The JSON holds 3 actions, and the first two name the worst product and the top theme. The scored CSV has 780 rows and its sentiments match the lexicon throughout. Each summary CSV has the right row count and matching negative counts. The product CSV's first row is AirBuds Pro. The theme CSV counts match.

**SQL analysis (15 checks).** The queries file holds exactly 7 queries. The checks build an in-memory database from the same schema and the same CSV, run all 7, and compare every result against the recompute: Q1 mix counts, Q2 category shares, Q3 channel shares, Q4 monthly shares, all 9 Q5 cross-tab cells, all 8 Q6 theme counts, and Q7's 15 products with AirBuds Pro worst.

**On-disk database (4 checks).** `reviews.db` exists, holds 780 rows, 217 of them negative, with average stars 3.37.

**Workbook formulas (27 checks).** The 7 sheet names in order. Reviews has 781 rows including the header and 19 columns. The first review ID, its score, and its sentiment match the lexicon. Theme flags are live `SEARCH` formulas and the has-theme flag sums them. Dashboard KPIs are the expected `COUNTA`, `COUNTIF`, agreement, and five-star-negative formulas. Best and worst month cells use `_xlfn.MAXIFS` and `_xlfn.MINIFS`. The Dashboard has a chart. Category, channel, and monthly sheets use `COUNTIFS` over the right Reviews column and `SUM` total rows. The Themes sheet sums the flag columns. The Method sheet mentions the `_xlfn.` prefix.

**LibreOffice recalculated values (29 checks).** A recalculated copy of the workbook is read with values, not formulas. Dashboard totals are 780, 408, 155, and 217. Negative share is about 27.82%, average stars about 3.37, agreement about 89.87%, five-star-negative is 5. January and June monthly shares, worst month 2026-01 at about 33.98%, best month 2026-04 at about 22.73%. Category, channel, and monthly totals reconcile to 780 and 217. Theme counts for Damaged product, Late delivery, and Price are 121, 33, and 79. Themed reviews are 203. No cell in any sheet holds an error value.

**PDF and documentation agreement (6 checks).** The PDF exists, has exactly 2 pages, and its text contains the total reviews, the worst product, and the top theme. The README names the same matplotlib pin as `requirements.txt`.

Beyond the script, I verified a few things by hand for this document. I rebuilt the whole project from a clean copy holding only the files in this repo: generate, analyse, load the database, build the workbook, build the report. The regenerated raw CSV and all six processed CSV files, the JSON, and the markdown report came out byte-identical to the copies in the repo. After a LibreOffice recalculation, all 170 checks passed in the clean copy too.

What the checks do not cover, I should state. They pin the SAMPLE's expected values, so on a real client's file they fail by design until the expected numbers are updated. They need the local-only files: without the database, workbook, and PDF built first, the checks cannot pass, and without the LibreOffice recalc copy they run 141 checks instead of 170 and print a note saying the recalc checks were skipped. They check that the PDF exists, has 2 pages, and contains three key strings. They do not read every number in the PDF. And they cannot check the lexicon against real customer language, because the sample text was generated from the lexicon's own words.

## 10. How to run / reproduce

From a fresh clone of this repo, five steps reproduce the sample:

1. Clone the repo and move into its folder: `git clone https://github.com/mhkh-stock/p18-customer-review-sentiment-analysis` then `cd p18-customer-review-sentiment-analysis`. The clone already contains the raw SAMPLE CSV, the processed CSV files, the JSON, and the markdown report. It does not contain the PDF, workbook, chart, or database. Those are built in step 3.
2. Install the pinned dependencies: `python3 -m pip install -r requirements.txt` (openpyxl 3.1.2, reportlab 5.0.1, matplotlib 3.8.4, verified with Python 3.12).
3. Run the pipeline: `python3 src/analyze.py`, then `python3 src/build_sqlite.py`, then `python3 src/build_workbook.py`, then `python3 src/build_report.py`. This rebuilds the processed files, the database, the 7-sheet workbook, the chart, and the 2-page PDF. To also regenerate the SAMPLE data itself, run `python3 src/generate_data.py` first. Seed 20261114 makes the CSV identical to the one in the repo.
4. Recalculate the workbook in LibreOffice, so the checks can read formula values: `soffice --headless --calc --convert-to xlsx --outdir outputs/.recalc outputs/customer_review_sentiment_report_SAMPLE.xlsx`. Without this step the checks still pass, but they run 141 checks and skip the 29 recalc checks. The README's reproduce list does not mention this step, so following the README alone gives 141 passing checks, not 170. I state that here so the difference is not a surprise.
5. Run the checks: `python3 src/checks.py`. Expect "170/170 checks passed". Then open `outputs/sentiment_report.pdf`. The headline shows 780 reviews, 52.31% positive, and 27.82% negative. The checks also use the `pdfinfo` and `pdftotext` command-line tools to inspect the PDF, so those must be installed.

For a real client, replace `data/raw/reviews_SAMPLE.csv` with their review export in the same 8 columns and skip `generate_data.py`. Then update the written-in sample values before trusting the outputs: the category, channel, and month lists in `src/analyze.py`, `src/build_workbook.py`, and `src/checks.py`; the store name and period labels; the recommendation wording; and the expected values in the checks. Until the checks' expected values are updated, they will fail on client data by design. That failure is the reminder to update them, not a sign the analysis is wrong. The workbook's Reviews sheet also needs care on a real file: the sentiment score and sentiment columns are values written by the builder, not formulas, so pasting new review text into the sheet does not rescore it. New text must be scored with `src/sentiment.py` and the workbook rebuilt.

## 11. Results

These results describe the SAMPLE data. They show what the analysis surfaces. They are not claims about any real store, and the generator was shaped so these patterns could appear, as section 4 states openly.

**Just over half positive, more than one in four negative.** 408 of 780 reviews are positive (52.31%) and 217 are negative (27.82%), with 155 neutral (19.87%). The average is 3.37 stars and the average sentiment score is 1.48. The star average looks healthier than the text. An owner watching only stars would miss how much complaint the words carry.

**Electronics is the problem category, and one product drives it.** Electronics is 39.18% negative (76 of 194 reviews), far above Fashion at 23.67%, Home & Kitchen at 23.97%, Beauty at 25.78%, and Grocery at 22.86%. Inside Electronics, AirBuds Pro is 46.27% negative (31 of 67), the worst of all 15 products and 18.5 points above the store average. The next two worst products are also Electronics: Power Bank 10000mAh at 36.62% and Smart Watch X2 at 33.93%. The cheapest fix in this data is not store-wide. It is one product's batch, checked before the next restock. That is recommendation 1, and it is first for a reason.

**Damaged product is the top complaint by a wide margin.** It appears in 121 reviews, 15.51% of all reviews and 55.76% of negative ones. Price is second at 79 reviews (36.41% of negative), then Poor quality at 59, Customer service at 46, and Late delivery at 33. 203 reviews mention at least one theme, which is 93.55% of all negative reviews. Almost every unhappy customer names a reason, and more than half name damage. Packaging and handling fixes would reach further than any discount. That is recommendation 2.

**Daraz draws the complaints, WhatsApp / Instagram does not.** Daraz is 32.96% negative (88 of 267 reviews), Website is 27.09% (97 of 358), and WhatsApp / Instagram is 20.65% (32 of 155). The same products sell on all three channels, so a 12-point gap between channels points at fulfilment and delivery on the marketplace, not at the products. That is recommendation 3: fix delivery on Daraz before spending more on marketplace ads.

**Sentiment is improving, with one bad month.** Negative sentiment fell from 33.98% in January to 25.16% in June, a move of −8.82 points. April was the best month at 22.73% negative. May jumped back to 29.13%, a +6.40-point rise, before June recovered. Positive share reached 61.64% in June, the highest of the 6 months, and June average stars were 3.6. The report shows May as measured. An owner reading only January and June would think the improvement was smooth. It was not, and May is worth asking about.

**Stars and text disagree in 79 reviews, and those reviews matter.** Agreement is 89.87% (701 of 780) under the exact band definition. The 5 five-star reviews with negative text are usually customers who liked the product and hated something around it, often delivery. The 5 one-star reviews with positive text are usually a wrong-star click or one bad moment with a good product. Both groups are small and both are invisible in the average rating. Reading them costs minutes and tells the owner things no average can.

**The analysis held up three ways.** All 170 checks pass. The Python, the SQL, and the workbook formulas agree on every total. A clean rebuild from the repo files reproduced the data and every text output byte-identically.

If this were a real client's report, my reading would be: check the AirBuds Pro batch first, fix packaging and handling second, renegotiate Daraz delivery third, and read the 79 disagreeing reviews before judging any product by its stars. The next question would be whether the May jump had a cause, like a courier change or a sale rush. Review data alone cannot answer that, and I would not pretend it can.

## 12. Limitations & honest notes

I keep this section blunt. A client should know the edges before paying, not after.

- **SAMPLE data only.** BazaarHub.pk is fictional. The 780 reviews are generated, seed 20261114, with product, channel, and month effects built into the generator. The findings show the method working. They are not evidence about any real store.
- **The sample text comes from the lexicon's own words.** The generator's sentence pools use words the lexicon already knows, so the sample cannot measure how well the lexicon reads real customer language. Real reviews contain slang, spelling mistakes, Roman Urdu, and mixed-language text. None of that is in this sample, and the lexicon is English only. A real engagement should spot-check scored reviews by hand before acting on the shares.
- **The lexicon cannot read sarcasm.** "Great, another broken parcel" scores positive on "great" and negative on "broken", landing near neutral. The method counts words. It does not understand tone.
- **Phrases outside the lists are missed.** Sentiment carried only by wording that is not in the 63 positive or 69 negative words scores zero. A client can add their own product and complaint words to the lists. That editability is the design, but the lists as shipped are a starting point, not a finished dictionary for every store.
- **Mixed reviews score near zero.** A review that praises the product and complains about delivery contains both kinds of words and can land on Neutral, even though it holds a real complaint. The theme counts partly rescue this, because the complaint phrases are still counted. The sentiment label alone does not.
- **Context-blind words.** Words like "small", "hard", "cheap", and "fast" carry one fixed direction in the lists. "Small and cute" and "too small" score the same way on "small". Negation handling covers a two-token window only, and "never" double-counts, as section 7 states. There is no handling of intensifiers, so "very good" and "good" count the same.
- **Themes are phrase counts, not understanding.** A theme fires when a listed phrase appears. A complaint worded differently is missed. The 14 negative reviews with no theme show this directly. Theme shares are a floor for each complaint, not an exact census.
- **Sample values are written into the scripts.** The store name, period labels, category list, channel list, and month list (2026-01 to 2026-06) are constants in the analysis, workbook, and report scripts. A client file with a new category, a new channel, or different months is silently left out of those breakdowns until the lists are updated, though it still counts in the totals. Recommendation wording also assumes the sample's story, for example "Fix delivery on" the worst channel.
- **The workbook does not rescore pasted text.** On the Reviews sheet, theme flags are live formulas, but sentiment score and sentiment are values. Pasting next month's reviews into the sheet updates the theme counts and not the sentiment. The honest route is to score the new file with `src/sentiment.py` and rebuild the workbook.
- **Formula ranges are fixed at build time.** Workbook formulas cover exactly the rows the builder wrote, 780 reviews in the sample. Rows added by hand below the data fall outside every formula range.
- **No product sheet in the workbook, no product table in the PDF.** Product detail is in the CSV, JSON, and markdown outputs. A client who wants products in Excel needs that sheet added.
- **Ranking is by negative share alone.** Small-base products can rank high on a handful of reviews. Green Tea Pack is 4th worst at 33.33% on 33 reviews. Counts sit beside every share so the owner can weigh volume, but the ranking itself does not.
- **The database schema allows one inconsistency.** Category is stored on both the fact row and `dim_product`, with no constraint forcing them to agree. Both come from the same CSV at load time and the checks verify the mapping, but the schema alone does not guarantee it.
- **Checks pin the sample and need local files.** Expected values are the sample's numbers. The database, workbook, and PDF must be built before the checks can pass, and the full 170 need the LibreOffice recalc copy, which the README's reproduce list does not mention. Without it, 141 checks run and the rest are skipped with a printed note.
- **No review collection.** The client exports their reviews from their store, Daraz, or Meta. Scraping is a separate service. If the export is incomplete, the report is incomplete.
- **Sentiment is one lens.** It says what customers wrote, not what they bought, returned, or spent. A product can score well and still lose money. This report should sit beside sales and returns data, not replace them.
- **Pinned chart library.** `requirements.txt` pins matplotlib 3.8.4, the oldest 3.x release with a Python 3.12 wheel. Older pins fail to install on Python 3.12. The pin is deliberate and the file says why.

None of these limits break the core promise. The owner learns what customers actually think, where the complaints sit, what they are about, and what to fix first, with every number traceable to the words customers wrote. The limits mark where this project ends and a bigger engagement would begin.

## 13. File structure

The repo on GitHub holds 25 files, including this document. I checked the repo contents directly before writing this list. Five more files exist in my local copy only: the PDF, the workbook, the chart image, the database, and the LibreOffice recalc copy. They are binary or rebuildable, so they stay out of the repo, and the scripts rebuild them. I mark them local-only below so the list is honest about both places.

```text
p18-customer-review-sentiment-analysis/
├── README.md                  Project summary, headline numbers,
│                              and reproduce steps
├── DOCUMENTATION.md           This document
├── PACKAGE-NOTE.md            Service tiers and what is not included
├── LICENSE                    Licence file
├── requirements.txt           openpyxl, reportlab, matplotlib, pinned
├── .gitignore                 Python, database, and recalc-copy rules
├── data/
│   ├── README.md              Data dictionary and known quirks
│   ├── raw/
│   │   └── reviews_SAMPLE.csv 780 SAMPLE reviews, Jan–Jun 2026
│   └── processed/
│       ├── reviews_scored.csv     All 780 reviews with score
│       │                          and sentiment attached
│       ├── category_summary.csv   5 category rows
│       ├── channel_summary.csv    3 channel rows
│       ├── monthly_summary.csv    6 month rows
│       ├── product_summary.csv    15 product rows, worst-first
│       ├── theme_summary.csv      8 complaint-theme rows
│       └── reviews.db             SQLite database
│                                  (local-only, rebuildable)
├── outputs/
│   ├── sentiment_report.md    Findings report, all tables
│   ├── summary.json           Machine-readable summary
│   ├── sentiment_report.pdf   The deliverable: 2-page report
│   │                          (local-only, rebuilt by script)
│   ├── customer_review_sentiment_report_SAMPLE.xlsx
│   │                          7-sheet live-formula workbook
│   │                          (local-only, rebuilt by script)
│   ├── monthly_sentiment.png  Monthly sentiment chart
│   │                          (local-only, rebuilt by script)
│   └── .recalc/
│       └── customer_review_sentiment_report_SAMPLE.xlsx
│                              LibreOffice recalculated copy for
│                              the checks (local-only)
├── sql/
│   ├── schema.sql             dim_product, dim_channel,
│   │                          fact_reviews, checks, indexes
│   └── analysis_queries.sql   7 queries: the whole report in SQL
└── src/
    ├── sentiment.py           The lexicon: word lists, negation
    │                          handling, scoring, complaint themes
    ├── generate_data.py       Writes the SAMPLE CSV, seed 20261114
    ├── analyze.py             Recomputes every number; writes the
    │                          processed CSVs, JSON, and markdown
    ├── build_sqlite.py        Loads reviews into SQLite, scoring
    │                          each one with the lexicon
    ├── build_workbook.py      Builds the 7-sheet workbook with
    │                          live formulas
    ├── build_report.py        Builds the chart and 2-page PDF
    │                          from summary.json
    └── checks.py              170 checks over data, JSON, CSVs,
                               SQL, workbook, recalc, and PDF
```

How the files connect, in one line each:

- `sentiment.py` is the one shared method. Every other script imports it.
- `generate_data.py` writes the raw CSV. Nothing else writes raw data.
- `analyze.py` reads the raw CSV and writes the processed CSV files, the JSON, and the markdown report.
- `build_sqlite.py` reads the raw CSV and `sql/schema.sql`, and writes the database.
- `build_workbook.py` reads the raw CSV and writes the workbook. Its formulas then compute from the Reviews sheet inside the file.
- `build_report.py` reads `summary.json` and writes the chart and the PDF.
- `checks.py` reads everything and writes nothing. It is the referee for the other six scripts.
- `README.md` is the short version of this document. I left it untouched when adding this file.

That is the whole project. One review export in, one open lexicon scoring every word, the same totals computed in Python, SQL, and Excel, and a checks script keeping all three honest.
