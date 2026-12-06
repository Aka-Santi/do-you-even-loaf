# Session 3: Clustering, Classification & Explainable AI

Code and outputs: [Clustering notebook](notebooks/03_clustering_classification_ExplainableAI.ipynb) | [Classification and SHAP notebook](notebooks/04_classification_shap.ipynb) | Previous reports: [Session 1](README.md#session-1), [Session 2](session2_final.md) | Data sources and access instructions: [data/README.md](data/README.md)

## 1. Research Question & Audience

> **Can Seoul's 행정동 be grouped based on fitness- and bakery-related commercial activity, and what characteristics distinguish these groups?**

We aim to identify distinct groups of 행정동 using estimated sales and store data, explain what distinguishes them, and examine how these groups relate to worker population and to obesity at the 자치구 level.

### 1.1 Audience
- Urban Planners: Seoul Metropolitan Government urban planning staff who decide where parks, walking paths, and public sports facilities go. They need to know which 행정동 have little fitness-related activity.

- Public Health Policymakers: Government officials developing policies to address obesity and regional health disparities across Seoul's 25 자치구. They need to know whether the food environment and the physical activity environment differ between areas, and whether these differences line up with obesity rates.

- Public Health Program Planners: Staff at each 자치구 public health center (보건소). They need to know which 행정동 to target, at what time of day, and for which customer groups.

Relevance and potential use are covered in the [Session 2 report](session2_final.md).

## 2. Summary of Data Integration and PCA

**Data.** Each row is **one 행정동 in 2025** (Q1 to Q4). We combined estimated card sales (primary), store counts, licensed gyms (placed in 행정동 by coordinates), resident and worker population, and 자치구 obesity rates. Sales were summed over the four quarters, and stores and population were averaged. 60 of 425 행정동 had no bakery or no gym transactions and were dropped, leaving **365 행정동** in all 25 자치구. Full detail is in the [data integration notebook](notebooks/01_data_integration.ipynb).

**Variables.** We used shares and densities rather than raw counts, so the analysis compares the *pattern* of activity instead of the size of each 행정동.

| Group | Variable | Meaning |
|---|---|---|
| Activity | bakery_txn_share | Share of all transactions made at bakeries |
| | gym_txn_share | Share of all transactions made at gyms |
| Timing | gym_morning_share | Share of gym transactions between 06:00 and 11:00 |
| | gym_evening_share | Share of gym transactions between 17:00 and 24:00 |
| Customers | bakery_young_share | Share of bakery customers in their 20s and 30s |
| | gym_female_share | Share of gym customers who are female |
| Supply | bakery_store_share | Bakeries as a share of all stores |
| | gym_density | Licensed gyms per 1,000 stores |

Worker share, populations, and obesity were kept **out** of PCA and clustering, so they could be used to explain the clusters afterward.

**PCA.** After transforming the skewed variables (square root or log) and standardizing all 8, we kept **4 components** (eigenvalue > 1), which explain **68.2%** of the variance. Full results are in the [PCA notebook](notebooks/02_pca.ipynb) and the [Session 2 report](session2_final.md).

| PC | Interpretation (from Session 2) |
|---|---|
| **PC1** (23.7%) | Gym activity & morning exercise |
| **PC2** (16.8%) | Bakery spending with an older customer base, and evening gym use |
| **PC3** (14.7%) | Young bakery districts |
| **PC4** (13.0%) | Female share of gym customers, in areas with fewer gyms |

Fitness and bakery variables load on different components, so they are separate dimensions rather than two ends of one axis.

## 3. Clustering Methodology and Evaluation (Task 1)

### 3.1 Inputs

We clustered on the **four PC scores** (PC1 to PC4). They keep 68.2% of the information in 4 dimensions instead of 8, they are already standardized, and they are uncorrelated, so no single group of related variables is counted twice in the distances.

**Check with 6 components.** In Session 2 we said we would also cluster with 6 components (86.6% of the variance) to check whether the groups change.

| Components | Silhouette | Adjusted Rand index vs. final clusters |
|---|---|---|
| **4** | **0.215** | 1.00 |
| 6 | 0.111 | 0.29 |

The groups change a lot, and the silhouette score drops by half. PC5 and PC6 each explain less variance than one original variable, so they mostly add noise to the distances. The check is in section 1.1 of the [classification notebook](notebooks/04_classification_shap.ipynb).

> We cluster on **4 components** and list this sensitivity as a limitation.

### 3.2 Algorithms Compared

We compared two algorithms from class on the same PC scores:
- **Hierarchical clustering** with Ward linkage and Euclidean distance
- **K-means** with `random_state=2026` and `n_init="auto"` for reproducibility

| k | K-means silhouette | K-means inertia | Hierarchical (Ward) silhouette |
|---|---|---|---|
| 2 | **0.216** | 1581.7 | 0.173 |
| 3 | 0.193 | 1352.2 | 0.166 |
| 4 | **0.215** | 1185.4 | 0.178 |
| 5 | 0.193 | 1054.9 | **0.191** |
| 6 | 0.180 | 971.3 | 0.148 |

![K-means silhouette scores](figures/p4_kmeans_silhouette.png)

![Hierarchical clustering silhouette scores](figures/p4_hc_silhouette.png)

> We use **K-means**, because its best silhouette score (0.215 at k = 4) is higher than the best hierarchical result (0.191 at k = 5).

### 3.3 Choosing k (Number of Clusters)

![K-means elbow plot](figures/p4_kmeans_elbow.png)

| Criterion | Suggests | Notes |
|---|---|---|
| Silhouette score | k = 2 or k = 4 | 0.216 vs. 0.215, practically tied. k = 3, 5, and 6 are lower |
| Elbow (inertia) | No sharp elbow | Not conclusive. Going from 2 to 4 clusters still lowers inertia by 25%
