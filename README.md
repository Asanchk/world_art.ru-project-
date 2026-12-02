# World-Art: What Makes an Anime Highly Rated?

Team project for **SDS 106: Algorithms and Programming 2** (SDU). We scraped the anime catalog of [world-art.ru](http://www.world-art.ru), cleaned it and tested what is related to a title's rating.

**Question:** do the number of episodes, the episode length or the source material (manga, light novel, video game…) affect how users rate an anime?

## Key Results

| | Value |
|---|---|
| Titles scraped | **5,825** |
| Titles after cleaning | **5,629** (release years 1917–2026) |
| Median rating | 7.4 out of 10 |
| Correlation: rating vs number of episodes | **0.01** (no relationship) |
| Correlation: rating vs episode length | **0.05** (no relationship) |

- **Length does not matter.** Neither the number of episodes nor the episode length is related to the rating (hypotheses 1 and 2 rejected).
- **The source does matter.** Adaptations of light novels (average rating 7.63), manga (7.50) and books (7.46) are rated higher than mobile-game adaptations (6.71) (hypothesis 3 confirmed).
- Only **4.9%** of titles have a rating above 8.5, so "great" anime are rare.

## How the Data Was Collected

1. `requests` + `BeautifulSoup` went through the catalog list pages (25 titles per page).
2. A pause of 1.5 seconds between requests kept the load on the site low.
3. For each title we saved: name, rating, number of episodes, duration, genres, release date, source material, authors, description and link.

## Data Cleaning and Feature Engineering

- Missing values handled, data types standardized, outliers checked (ratings 0–10, positive episode counts)
- Text normalization: removed newline escapes and extra spaces, unified the "In roles:" prefix
- New features: `Quality_rating` (low / good / excellent), `Movie_Serial` (1 episode = movie), `Decade`, `Duration_hour`

## Machine Learning Part

A **Random Forest** classifier labels titles with a rating above 8.5 as a "success" and learns from genres, source material, number of episodes and duration. It then gives every title a probability of being a success, which works as a simple recommendation list.

## Files

| File | Description |
|---|---|
| `sds106project/world_art_analysis.ipynb` | Scraping, cleaning, analysis, visualization and machine learning |
| `sds106project/world_art_5000_rows.csv` | Raw scraped data (column names in Russian) |
| `sds106project/world_art_5000_rows_cleaned-2.csv` | Cleaned data used for analysis and the model |
| `sds106project/project_report.pdf` | Written report |
| `sds106project/presentation.pdf` | Presentation slides |

## How to Run

```bash
pip install pandas numpy matplotlib seaborn plotly scikit-learn requests beautifulsoup4
jupyter notebook sds106project/world_art_analysis.ipynb
```

The notebook was written in Google Colab: the cleaning part uploads `world_art_5000_rows.csv` and the machine learning part uploads `world_art_5000_rows_cleaned-2.csv`.

## Limitations and Next Steps

- **The model has not been evaluated yet.** It is trained on 80% of the data, but its scores are not checked on the 20% test set. Next step: report precision, recall and ROC AUC on the test set.
- **Imbalanced classes:** only 4.9% of titles are "successes", so accuracy alone would be misleading (a model that always says "not a success" would get 95%).
- Ratings come from one Russian-language site and reflect its audience.
- The data was collected for educational purposes only.

## Team

Course team project, 4 students.
