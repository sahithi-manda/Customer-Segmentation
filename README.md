# Customer Segmentation with K-Means

Groups 500 customers into segments by annual income and spending score using K-Means clustering, then profiles each segment for targeted marketing.

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)

## Data

`customer_data.csv`: 500 customers with age, gender, annual income (k$), spending score (1–100), recency, frequency and monetary value. Clustering uses **annual income** and **spending score**, standardized with `StandardScaler` so both carry equal weight.

## Method

1. Explore the income and spending distributions.
2. **Choose k:** the elbow method on within-cluster sum of squares for k = 1–10, cross-checked with silhouette scores.
3. **Cluster:** K-Means (k-means++ initialization, 10 restarts, `random_state=42`).
4. **Profile:** average age, income and spending per cluster.

## Results

| Segment | Customers | Avg. age | Avg. income (k$) | Avg. spending score | Suggested action |
|---|---|---|---|---|---|
| **Young high-value** | 161 | 26.8 | 88.1 | 79.9 | Premium products, loyalty rewards |
| **Mid-range** | 167 | 40.0 | 62.2 | 51.0 | Upsell, bundles |
| **Older budget-conscious** | 172 | 53.9 | 30.1 | 21.2 | Discounts, value messaging |

Silhouette scores (higher means better-separated clusters):

| k | 2 | **3** | 4 | 5 | 6 |
|---|---|---|---|---|---|
| Silhouette | 0.532 | **0.492** | 0.461 | 0.419 | 0.355 |

k = 3 was chosen at the elbow. k = 2 separates slightly more cleanly, but it merges the mid-range group into its neighbours. Three segments give marketing a more actionable split at a small cost in separation.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook customer_segmentation_final.ipynb
```

The notebook is saved with its outputs, so the plots and profiles are visible on GitHub without running it. A longer write-up is in `Customer_Segmentation_Report.docx`.

## Next steps

- Cluster on RFM features (recency, frequency, monetary value), which are already in the data but unused.
- Compare with Gaussian Mixture Models, which allow overlapping, non-spherical segments.
- Train a classifier to assign new customers to a segment.
