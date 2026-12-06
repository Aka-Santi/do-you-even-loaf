<div align="center">

# DO YOU EVEN LOAF? 🍞
### Does Seoul Bulk or Cut?

**CDS 303 - Scientific Data Mining | Final Team Project**

</div>

---

## Project Overview

**Team Members:** 
Santiago Rodriguez Gomez, Saebom Park

### Research Question
> Can Seoul's 행정동 be grouped based on fitness- and bakery-related commercial activity, and what characteristics distinguish these groups?

**Goal:** Identify groups of 행정동 through explainable cluster analysis (PCA, clustering, classification, and SHAP) and explore their relationship with regional obesity rates.

**Audience:** urban planners, public health policymakers, and public health program planners.

### Data

2025 data from Seoul Open Data Plaza at the 행정동 level (estimated sales, stores, resident and worker population),
plus sports facility licenses and 자치구 obesity rates.
Sources, access links, and processing notes are in [data/README.md](data/README.md).

---

## Reports

| Session | Topic | Report |
|---|---|---|
| 1 | Research methodology, paper summary, variable selection | [Session1.md](Session1.md) |
| 2 | Data integration, refined research question, PCA | [Session2.md](Session2.md) |
| 3 | Clustering, classification, SHAP, and discussion | [Session3.md](Session3.md) |

## Key Findings

We clustered 365 행정동 into four groups with K-means (k = 4) on the four PCA components, then used a random forest and SHAP to explain what separates them.

| Cluster | 행정동 | Main traits |
|---|---|---|
| 1. Low Bakery and Gym Concentration | 104 (28.5%) | Few bakeries and gyms, older bakery customers, mostly on the outer edge of Seoul |
| 2. Bakery & Gym-Concentrated | 163 (44.7%) | Most bakery and gym activity, older bakery customers, most residential areas |
| 3. Morning Gym & Young Bakery | 74 (20.3%) | Morning gym use, young bakery customers, about 40% workers, central office band |
| 4. Evening Gym & Young Bakery | 24 (6.6%) | Evening gym use, very little gym activity, scattered (partly a small-sample effect) |

![Clusters of Seoul 행정동](figures/p4_map_clusters_overview.png)

- **Seoul does not split into "bulk" and "cut" areas.** Bakery and gym activity vary separately, and no cluster is purely one or the other.
- **The office
