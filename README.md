# Netflix Catalogue Analysis — Exploratory Data Analysis

**Author:** Amr Saber Khafagy
**Programme:** Synent Technologies — Data Science Internship, Task 3 (Exploratory Data Analysis)

## Problem statement

Netflix publishes its catalogue as a flat list of titles with the date each one was added. Read as a table it is only a list; read properly it answers questions the content team actually asks: what the library is made of, how its composition has shifted year by year, which markets and genres it leans on, and whether the data shows measurable relationships between release year, acquisition year, runtime and content type.

This project performs that analysis end to end: data cleaning, summary statistics, correlation analysis and trend identification, with every insight backed by a chart.

## Dataset

| Item | Detail |
| --- | --- |
| Source | Netflix Movies and TV Shows (Kaggle), mirrored by TidyTuesday |
| Size | 7,787 titles, 12 columns |
| Coverage | Titles added to Netflix up to September 2021 |
| Key fields | type, title, director, cast, country, date_added, release_year, rating, duration, listed_in, description |
| Download | https://raw.githubusercontent.com/rfordatascience/tidytuesday/master/data/2021/2021-04-20/netflix_titles.csv |

The notebook reads `data/netflix_titles.csv` if present and falls back to the URL above, so it runs without any local setup.

## Approach

1. **Data cleaning** — parsed `date_added` to a real date, split `duration` into numeric minutes (movies) and seasons (series), labelled missing `director` and `cast` as "Not Given" instead of dropping a third of the table, and kept missing countries as "Unknown" so they are excluded from rankings without losing the rows.
2. **Feature engineering** — `year_added`, `month_added`, `runtime_min`, `seasons`, `genre_count`, `content_age` (years between release and addition), title and description length.
3. **Summary statistics** — distribution of every numeric field plus the categorical breakdown by type and maturity rating.
4. **Correlation analysis** — Spearman correlation matrix on the numeric fields, with the strongest pairs ranked.
5. **Trend analysis** — yearly additions by type, cumulative catalogue growth, the age of titles at acquisition, country trends, genre composition, runtime and seasonality.

## Key results

- The catalogue holds **7,787 titles: 5,377 movies (69%) and 2,410 TV shows (31%)**.
- Additions peaked in **2019 at 2,153 titles** and then levelled off; 2021 is partial because the file stops in September.
- TV's share of yearly additions was **42% in 2016 and 35% in 2020**, so series hold a steady third of additions rather than taking over.
- The **United States accounts for 36% of all country mentions**, followed by India, the United Kingdom and Canada.
- **International Movies is the most common genre tag**, ahead of Dramas and Comedies.
- **70% of titles were released in 2015 or later**, and the median title reaches Netflix about a year after release: the library is recent, but it is not a same-year release service.
- Movies run a **median of 98 minutes**, and **67% of series have only one season**.
- Release year and runtime correlate weakly (**Spearman −0.21**), so runtime is broadly stable rather than shrinking.
- Additions are seasonal: the busiest month carries **1.8x** the volume of the quietest.

## Files

```
netflix_eda.ipynb     Full analysis with executed outputs and charts
```

The dataset is not committed here. The notebook downloads it from the source link above on first run (about 3 MB) and caches nothing else.

## How to run

```bash
pip install pandas numpy matplotlib
jupyter notebook netflix_eda.ipynb
```

Running all cells reproduces every number and chart in this README.
