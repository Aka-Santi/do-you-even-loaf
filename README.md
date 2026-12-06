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

We clustered 365 행정동 into four groups with K-means (k = 4) on the four PCA components, then used a random forest and SHAP to explain what separates them. Full details are in [Session3.md](Session3.md).

| Cluster | 행정동 | Main traits |
|---|---|---|
| 1. Low Bakery and Gym Concentration | 104 (28.5%) | Few bakeries and gyms, older bakery customers, mostly on the outer edge of Seoul |
| 2. Bakery & Gym-Concentrated | 163 (44.7%) | Most bakery and gym activity, older bakery customers, most residential areas |
| 3. Morning Gym & Young Bakery | 74 (20.3%) | Morning gym use, young bakery customers, about 40% workers, central office band |
| 4. Evening Gym & Young Bakery | 24 (6.6%) | Evening gym use, very little gym activity, scattered (partly a small-sample effect) |

![Clusters of Seoul 행정동](figures/p4_map_clusters_overview.png)

1. **Seoul does not bulk or cut. What matters is *who* and *when*, not *how much*.** Bakery and gym activity are not two ends of one scale: they load on different PCA components, and none of the four clusters is a pure "bakery area" or a pure "gym area." A random forest predicts the clusters from the 8 original variables with 0.945 accuracy on the test set (about 0.90 in cross-validation), and SHAP shows that the most important variables are the share of bakery customers in their 20s and 30s and the morning and evening gym shares. The amount spent on bakeries and gyms matters less. The top SHAP variables agree with the Task 2 profiles for all four clusters.

2. **The office center is its own type of neighborhood.** Cluster 3 (Morning Gym & Young Bakery, 74 행정동) is almost entirely in the central business band along the Han River (Mapo, Yeongdeungpo, Yongsan, Jung, northern Gangnam and Seocho). Its worker share is about 40%, compared with 13% to 18% in the other clusters, and its gyms are used much more in the morning. It looks like a commuter pattern: people work out before work and buy bread near the office.

3. **The cluster mix of a 자치구 lines up with its obesity rate.** Across the 25 자치구, a higher share of Cluster 3 행정동 goes with lower obesity (r = -0.72, p < 0.001), and a higher share of Cluster 1 (Low Bakery and Gym Concentration) goes with higher obesity (r = 0.53, p = 0.006). Cluster 1 is mostly on the outer edge of the city, and it makes up 62% to 73% of Gangbuk, Jungnang, and Geumcheon, three of the six most obese 자치구. This is an association across 25 districts, not a causal effect.

> **In conclusion, Seoul doesn't bulk or cut. It splits by schedule.** Downtown hits the gym before work and buys its bread from a young crowd, the residential neighborhoods save the gym for after work, and the outer ring mostly skips both. The 자치구 with more of the morning crowd are also less obese, but that is a correlation across 25 districts, so don't blame the croissants just yet.
