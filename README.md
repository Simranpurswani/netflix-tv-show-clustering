
# Grouping TV Shows for a Streaming Catalogue

An unsupervised clustering project exploring whether ~2,400 unlabelled TV shows in a streaming catalogue (`netflix_titles.csv`) fall into natural groups using only numerical metadata—without relying on genre tags or watch history.

## Project Overview
* **Dataset:** 2,408 TV shows filtered from `netflix_titles.csv` (after removing 2 titles without an age rating).
* **Features Used:** `seasons`, `release_year`, `maturity` (mapped 0–3 from age ratings), `n_genres` (tag count), and `n_countries` (production country count), standardized using `StandardScaler`.
* **Methods:**
  * **K-Means Clustering (`k = 5`, `random_state = 42`):** Evaluated via the elbow method (`k = 1` to `8`) and profiled using post-hoc `"Kids' TV"` tag percentages.
  * **Hierarchical Clustering (`method = "ward"`):** Visualized via a 40-show dendrogram and cross-tabulated across the full catalogue against K-Means to check cluster stability.
  * **Feature Sensitivity Check:** Re-ran K-Means without `n_countries` to measure how production geography affects group boundaries.

## Key Findings (`k = 5`)
* **5 Interpretable Segments:** The catalogue separates into Recent Adult Multi-Genre Shows (1,060), Recent General/Family Shows (603), Younger-Audience & Kids' Series (530), International Co-Productions (149), and Long-Running Multi-Season Hits (66).
* **Method Agreement:** Both K-Means and Ward clustering strongly agree on multi-season hits (62 of 66 shows align), whereas boundaries between mainstream single-season groups are fuzzier.
* **Limitations:** Because groups are built purely from catalogue availability metadata rather than plot themes or viewing behavior, they serve best as a rough sorting aid (e.g., flagging kids' content) rather than strict editorial labels.

## How to Run
1. Open `Netflix_TV_Shows_Clustering.ipynb` in Google Colab.
2. Upload `netflix_titles.csv` to the session storage.
3. Run all cells top to bottom (`Runtime` $\rightarrow$ `Restart session and run all`).
