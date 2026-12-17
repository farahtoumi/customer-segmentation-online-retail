# Customer Segmentation of an E-commerce Site

**Hierarchical clustering, K-Means and Fuzzy C-Means on the UCI *Online Retail* dataset**

Data Mining course project, Research Master's in Computer Science (2nd year), ISITCom, University of Sousse. Supervisor: Prof. Lotfi Ben Romdhane. Academic year 2026–2027.

The full analysis is in the notebook (in French), with a detailed report and presentation in `rapport/`.

---

## Question

How can customer profiles be identified automatically from purchase behaviour, without any predefined labels?

## Data

[Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail) (UCI, CC BY 4.0): 541,909 transaction lines from a UK online gift shop, 01/12/2010 to 09/12/2011, 4,372 identified customers, 38 countries.

The dataset is not included. Place `online_retail.csv` in `data/`; otherwise the notebook reads a public copy of the same file.

## Method

**1. Cleaning (541,909 → 385,929 lines, 71.2%)**

| Step | Lines left | Removed |
|---|---|---|
| Raw data | 541,909 | – |
| Exact duplicates | 536,641 | 5,268 |
| Missing `CustomerID` | 401,604 | 135,037 |
| Cancellations **and the orders they cancel** | 387,255 | 14,349 |
| Non-positive prices | 387,220 | 35 |
| Non-product codes (postage, fees, adjustments) | 385,929 | 1,291 |

Outliers flagged by the IQR rule (10.6% of quantities) were **kept**: they are real wholesale orders, not errors. Their influence is reduced later by a log transform.

**2. Customer features.** Eight behavioural indicators per customer (RFM, average order value, total quantity, unique products, active months, basket size). Spearman correlations identified three nearly redundant pairs (ρ ≥ 0.81), so **5 variables** were kept: Recency, Frequency, Monetary, AvgOrderValue, UniqueProducts.

**3. Preprocessing.** On raw data, Monetary accounted for **99.1%** of the squared Euclidean distance between two customers. A `log(1 + x)` transform followed by z-scores gives each variable a comparable weight (Monetary skewness: 22.0 → 0.4).

**4. Clustering.** Hierarchical clustering (single, complete and average linkage), K-Means (K = 2 to 10, four validity indices), and **Fuzzy C-Means implemented from scratch** from the course formulas (partition coefficient and partition entropy).

## Results

| | Hierarchical (complete, k = 5) | **K-Means (K = 4)** | Fuzzy C-Means (c = 4) |
|---|---|---|---|
| Silhouette (↑) | 0.12 | **0.24** | 0.21 |
| Davies-Bouldin (↓) | 1.38 | **1.29** | 1.44 |
| Calinski-Harabasz (↑) | 998 | **2,048** | 1,984 |
| ARI vs K-Means | 0.23 | 1 | 0.70 |
| Group sizes | unbalanced (85 to 2,152) | balanced (869 to 1,189) | balanced (850 to 1,238) |

**Four K-Means segments (medians):**

| Segment | Customers | Share of revenue | Recency (days) | Orders | Spent (£) |
|---|---|---|---|---|---|
| Champions | 869 (20.1%) | **72.0%** | 11 | 8 | 3,382 |
| Regular customers | 1,187 (27.5%) | 13.2% | 23 | 3 | 823 |
| One-off big buyers | 1,189 (27.5%) | 12.3% | 116 | 1 | 596 |
| Lost customers | 1,076 (24.9%) | 2.6% | 148 | 1 | 173 |

**Key findings**
- 20% of customers generate 72% of revenue.
- All validity indices preferred K = 2, which only separates "good" from "weak" customers; K = 4 was chosen from the inertia elbow, group balance and interpretability.
- Fuzzy C-Means agrees with K-Means for 88% of customers and shows that **39.2% are ambiguous** (between two neighbouring segments): customers form a continuum rather than well-separated groups.
- Hierarchical clustering is least suited to segmentation here (chaining effect with single linkage), but complete linkage isolates **85 VIP customers who make 35% of revenue**.

## Limitations

- One year of data only: customer evolution cannot be followed over time.
- Modest silhouettes (0.24 for K-Means): segments overlap and are useful landmarks, not sharply separated groups.
- Possible extensions: more variables (country, seasonality, returns), DBSCAN, Ward linkage.

## Repository

```
├── Projet_Segmentation_Clients.ipynb   # full analysis (French): question, code, interpretation
├── figures/                            # figures produced by the notebook
├── rapport/                            # report and presentation (PDF)
└── data/                               # place online_retail.csv here (not included)
```

## Run

Open the notebook in Google Colab or Jupyter (Python ≥ 3.10 with numpy, pandas, matplotlib, seaborn, scikit-learn, scipy) and run all cells.

---

**Author:** Farah Toumi, Research Master's student in Artificial Intelligence, ISITCom (University of Sousse), Tunisia
[LinkedIn](https://www.linkedin.com/in/farah-toumi-ia) · toumi.farah@isitc.u-sousse.tn
