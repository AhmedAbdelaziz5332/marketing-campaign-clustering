# Marketing Campaign - Customer Segmentation

Segmenting customers of a retail marketing campaign with hierarchical clustering, after cleaning the data and engineering spend and household features. Data mining course project.

## Result

Agglomerative (hierarchical) clustering, Ward linkage on the scaled features, cut at **4 clusters** after reading the dendrogram, checked with the silhouette score:

```
Silhouette Score: 0.231
```

The four cluster profiles (standardised means) separate mostly on income and total spend, with all clusters sitting high on the "children" feature:

| Cluster | Income | Total_Spending | Children | Recency |
| --- | --- | --- | --- | --- |
| 1 | 0.060 | 0.083 | 0.926 | 0.064 |
| 2 | 0.053 | 0.009 | 0.949 | 0.028 |
| 3 | -0.169 | -0.205 | 0.955 | -0.096 |
| 4 | -0.015 | 0.050 | 0.988 | -0.055 |

A silhouette of 0.231 means the clusters overlap noticeably - the segments are useful for description, not clean separation.

## Data

The marketing campaign dataset: 2,240 customers, 29 columns (year of birth, education, marital status, income, household composition, spend per product category, purchase channels, campaign responses). The CSV is not included; it is the public `marketing_campaign.csv` dataset (Kaggle, "Customer Personality Analysis"). The notebook expects it at the path set in the load cell.

## Steps

1. Load the data (2,240 x 29) and inspect dtypes, missing values and summary statistics.
2. Clean: the 24 missing `Income` values are filled with the median (mean 52,247.25 before, 52,237.98 after).
3. Feature engineering: `Age` from year of birth, `Total_Spending` across the six product categories, `Children` (kid + teen at home), `Total_Purchases` across web/catalog/store, `Total_Accepted_Campaigns`, and `Avg_Spending_Per_Purchase`.
4. One-hot encode `Education` and `Marital_Status`, split `Dt_Customer` into year/month/day, then `StandardScaler` on the numeric features (ID, campaign flags, child counts, date parts and the constant `Z_` columns are left out).
5. Exploratory analysis: age and income distributions, average spend by education / marital status / children, and a full correlation heatmap.
6. Hierarchical clustering with Ward linkage on the scaled features, read on a truncated dendrogram and cut at 4 clusters; evaluate with the silhouette score.

## Run it

```
pip install -r requirements.txt
jupyter notebook marketing_campaign_clustering.ipynb
```

## Files

- `marketing_campaign_clustering.ipynb` - cleaning, feature engineering, EDA and the clustering analysis.
