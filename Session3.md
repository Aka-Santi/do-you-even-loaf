\documentclass[11pt]{article}
% Korean text: kotex works with pdfLaTeX (the Overleaf default) or XeLaTeX. Upload the figures/ folder next to this file.
\usepackage{kotex}
\usepackage[margin=1in]{geometry}
\usepackage{graphicx}
\usepackage{float}
\usepackage{longtable,booktabs,array,calc}
\usepackage{amssymb}
\usepackage[hidelinks]{hyperref}
\usepackage{caption}
\providecommand{\tightlist}{\setlength{\itemsep}{0pt}\setlength{\parskip}{0pt}}
\setlength{\parindent}{0pt}
\setlength{\parskip}{6pt}

\title{Session 3: Clustering, Classification \& Explainable AI}
\author{Santiago Rodriguez Gomez, Saebom Park}
\date{}

\begin{document}
\maketitle

Code and outputs: \href{notebooks/03_clustering_classification_ExplainableAI.ipynb}{Clustering notebook} \textbar{} \href{notebooks/04_classification_shap.ipynb}{Classification and SHAP notebook} \textbar{} Previous reports: \href{README.md\#session-1}{Session 1}, \href{session2_final.md}{Session 2} \textbar{} Data sources and access instructions: \url{data/README.md}

\section{Research Question \& Audience}

\begin{quote}
\textbf{Can Seoul\textquotesingle s 행정동 be grouped based on fitness- and bakery-related commercial activity, and what characteristics distinguish these groups?}
\end{quote}

We aim to identify distinct groups of 행정동 using estimated sales and store data, explain what distinguishes them, and examine how these groups relate to worker population and to obesity at the 자치구 level.

\subsection{Audience}

\begin{itemize}
\item
  Urban Planners: Seoul Metropolitan Government urban planning staff who decide where parks, walking paths, and public sports facilities go. They need to know which 행정동 have little fitness-related activity.
\item
  Public Health Policymakers: Government officials developing policies to address obesity and regional health disparities across Seoul\textquotesingle s 25 자치구. They need to know whether the food environment and the physical activity environment differ between areas, and whether these differences line up with obesity rates.
\item
  Public Health Program Planners: Staff at each 자치구 public health center (보건소). They need to know which 행정동 to target, at what time of day, and for which customer groups.
\end{itemize}

Relevance and potential use are covered in the \href{session2_final.md}{Session 2 report}.

\section{Summary of Data Integration and PCA}

\textbf{Data.} Each row is \textbf{one 행정동 in 2025} (Q1 to Q4). We combined estimated card sales (primary), store counts, licensed gyms (placed in 행정동 by coordinates), resident and worker population, and 자치구 obesity rates. Sales were summed over the four quarters, and stores and population were averaged. 60 of 425 행정동 had no bakery or no gym transactions and were dropped, leaving \textbf{365 행정동} in all 25 자치구. Full detail is in the \href{notebooks/01_data_integration.ipynb}{data integration notebook}.

\textbf{Variables.} We used shares and densities rather than raw counts, so the analysis compares the \emph{pattern} of activity instead of the size of each 행정동.

\begin{longtable}[]{@{}lll@{}}
\toprule\noalign{}
Group & Variable & Meaning \\
\midrule\noalign{}
\endhead
\bottomrule\noalign{}
\endlastfoot
Activity & bakery\_txn\_share & Share of all transactions made at bakeries \\
& gym\_txn\_share & Share of all transactions made at gyms \\
Timing & gym\_morning\_share & Share of gym transactions between 06:00 and 11:00 \\
& gym\_evening\_share & Share of gym transactions between 17:00 and 24:00 \\
Customers & bakery\_young\_share & Share of bakery customers in their 20s and 30s \\
& gym\_female\_share & Share of gym customers who are female \\
Supply & bakery\_store\_share & Bakeries as a share of all stores \\
& gym\_density & Licensed gyms per 1,000 stores \\
\end{longtable}

Worker share, populations, and obesity were kept \textbf{out} of PCA and clustering, so they could be used to explain the clusters afterward.

\textbf{PCA.} After transforming the skewed variables (square root or log) and standardizing all 8, we kept \textbf{4 components} (eigenvalue \textgreater{} 1), which explain \textbf{68.2\%} of the variance. Full results are in the \href{notebooks/02_pca.ipynb}{PCA notebook} and the \href{session2_final.md}{Session 2 report}.

\begin{longtable}[]{@{}ll@{}}
\toprule\noalign{}
PC & Interpretation (from Session 2) \\
\midrule\noalign{}
\endhead
\bottomrule\noalign{}
\endlastfoot
\textbf{PC1} (23.7\%) & Gym activity \& morning exercise \\
\textbf{PC2} (16.8\%) & Bakery spending with an older customer base, and evening gym use \\
\textbf{PC3} (14.7\%) & Young bakery districts \\
\textbf{PC4} (13.0\%) & Female share of gym customers, in areas with fewer gyms \\
\end{longtable}

Fitness and bakery variables load on different components, so they are separate dimensions rather than two ends of one axis.

\section{Clustering Methodology and Evaluation (Task 1)}

\subsection{Inputs}

We clustered on the \textbf{four PC scores} (PC1 to PC4). They keep 68.2\% of the information in 4 dimensions instead of 8, they are already standardized, and they are uncorrelated, so no single group of related variables is counted twice in the distances.

\textbf{Check with 6 components.} In Session 2 we said we would also cluster with 6 components (86.6\% of the variance) to check whether the groups change.

\begin{longtable}[]{@{}lll@{}}
\toprule\noalign{}
Components & Silhouette & Adjusted Rand index vs. final clusters \\
\midrule\noalign{}
\endhead
\bottomrule\noalign{}
\endlastfoot
\textbf{4} & \textbf{0.215} & 1.00 \\
6 & 0.111 & 0.29 \\
\end{longtable}

The groups change a lot, and the silhouette score drops by half. PC5 and PC6 each explain less variance than one original variable, so they mostly add noise to the distances. The check is in section 1.1 of the \href{notebooks/04_classification_shap.ipynb}{classification notebook}.

\begin{quote}
We cluster on \textbf{4 components} and list this sensitivity as a limitation.
\end{quote}

\subsection{Algorithms Compared}

We compared two algorithms from class on the same PC scores:

\begin{itemize}
\tightlist
\item
  \textbf{Hierarchical clustering} with Ward linkage and Euclidean distance
\item
  \textbf{K-means} with \texttt{random\_state=2026} and \texttt{n\_init="auto"} for reproducibility
\end{itemize}

\begin{longtable}[]{@{}llll@{}}
\toprule\noalign{}
k & K-means silhouette & K-means inertia & Hierarchical (Ward) silhouette \\
\midrule\noalign{}
\endhead
\bottomrule\noalign{}
\endlastfoot
2 & \textbf{0.216} & 1581.7 & 0.173 \\
3 & 0.193 & 1352.2 & 0.166 \\
4 & \textbf{0.215} & 1185.4 & 0.178 \\
5 & 0.193 & 1054.9 & \textbf{0.191} \\
6 & 0.180 & 971.3 & 0.148 \\
\end{longtable}

\begin{figure}[H]
\centering
\includegraphics[width=0.9\linewidth,keepaspectratio]{figures/p4_kmeans_silhouette.png}
\caption{K-means silhouette scores}
\end{figure}

\begin{figure}[H]
\centering
\includegraphics[width=0.9\linewidth,keepaspectratio]{figures/p4_hc_silhouette.png}
\caption{Hierarchical clustering silhouette scores}
\end{figure}

\begin{quote}
We use \textbf{K-means}, because its best silhouette score (0.215 at k = 4) is higher than the best hierarchical result (0.191 at k = 5).
\end{quote}

\subsection{Choosing k (Number of Clusters)}

\begin{figure}[H]
\centering
\includegraphics[width=0.9\linewidth,keepaspectratio]{figures/p4_kmeans_elbow.png}
\caption{K-means elbow plot}
\end{figure}

\begin{longtable}[]{@{}>{\raggedright\arraybackslash}p{0.16\linewidth}>{\raggedright\arraybackslash}p{0.16\linewidth}>{\raggedright\arraybackslash}p{0.63\linewidth}@{}}
\toprule\noalign{}
Criterion & Suggests & Notes \\
\midrule\noalign{}
\endhead
\bottomrule\noalign{}
\endlastfoot
Silhouette score & k = 2 or k = 4 & 0.216 vs. 0.215, practically tied. k = 3, 5, and 6 are lower \\
Elbow (inertia) & No sharp elbow & Not conclusive. Going from 2 to 4 clusters still lowers inertia by 25\% (1581.7 to 1185.4) \\
Interpretability & \textbf{k = 4} & k = 2 only separates more active from less active 행정동 \\
\end{longtable}

\begin{quote}
We use \textbf{K-means with k = 4} (silhouette 0.215).
\end{quote}

\begin{itemize}
\tightlist
\item
  The two metrics do not separate k = 2 from k = 4, so interpretability decides.
\item
  k = 4 also separates \textbf{when} gyms are used (morning vs. evening) and \textbf{who} buys bread, which is what our audience needs, for example to decide when to schedule programs.
\end{itemize}

\subsection{Results}

\begin{longtable}[]{@{}llll@{}}
\toprule\noalign{}
Cluster & Name & 행정동 & Share \\
\midrule\noalign{}
\endhead
\bottomrule\noalign{}
\endlastfoot
1 & Low Bakery and Gym Concentration & 104 & 28.5\% \\
2 & Bakery \& Gym-Concentrated & 163 & 44.7\% \\
3 & Morning Gym \& Young Bakery & 74 & 20.3\% \\
4 & Evening Gym \& Young Bakery & 24 & 6.6\% \\
\end{longtable}

\begin{figure}[H]
\centering
\includegraphics[width=0.9\linewidth,keepaspectratio]{figures/p4_kmeans_scatter_pc1_pc2.png}
\caption{K-means clusters on PC1 and PC2}
\end{figure}

The plot shows only PC1 and PC2, but clustering used all four components, so some clusters overlap in this view. Cluster 2 sits on the right (high gym activity, PC1), Cluster 3 at the bottom (low PC2, young bakery customers), Cluster 4 on the far left (very low gym activity), and Cluster 1 in the left-center. The 행정동 form one cloud with no clear gaps, which matches the low silhouette score: the clusters are real tendencies, but the borders between them are soft.

\section{Cluster Profiles and Interpretation (Task 2)}

\subsection{Cluster Means and Standardized Profiles}

\textbf{Cluster means (original units)}

\begin{longtable}[]{@{}lllll@{}}
\toprule\noalign{}
Variable & C1 & C2 & C3 & C4 \\
\midrule\noalign{}
\endhead
\bottomrule\noalign{}
\endlastfoot
bakery\_txn\_share & 2.2\% & \textbf{4.8\%} & 1.9\% & 3.2\% \\
gym\_txn\_share & 0.07\% & \textbf{0.20\%} & 0.12\% & 0.02\% \\
gym\_morning\_share & 6.2\% & 8.2\% & \textbf{12.7\%} & 2.4\% \\
gym\_evening\_share & 56.2\% & 52.3\% & 45.5\% & \textbf{73.3\%} \\
bakery\_young\_share & 28.9\% & 30.5\% & \textbf{45.1\%} & 45.0\% \\
gym\_female\_share & \textbf{56.6\%} & 53.7\% & 49.6\% & 44.4\% \\
bakery\_store\_share & 0.89\% & 1.42\% & 1.24\% & \textbf{1.57\%} \\
gym\_density (per 1,000 stores) & 4.95 & \textbf{9.10} & 7.41 & 4.89 \\
\end{longtable}

The heatmap shows the same means as z-scores (how many standard deviations each cluster mean is from the overall mean). Red is above average and blue is below.

\begin{figure}[H]
\centering
\includegraphics[width=0.9\linewidth,keepaspectratio]{figures/p4_cluster_heatmap.png}
\caption{Cluster profile heatmap}
\end{figure}

\begin{figure}[H]
\centering
\includegraphics[width=0.9\linewidth,keepaspectratio]{figures/p4_cluster_boxplots.png}
\caption{Box plots of the 8 variables by cluster}
\end{figure}

\subsection{Cluster Descriptions and Names}

\textbf{Cluster 1: Low Bakery and Gym Concentration (104 행정동)}

\begin{itemize}
\tightlist
\item
  Lowest bakery store share (z = -0.70) and low gym density (z = -0.68), with low bakery spending (z = -0.46).
\item
  Older bakery customers (28.9\% in their 20s and 30s).
\item
  \emph{Unexpected:} despite having few gyms, it has the \textbf{highest} female share of gym customers (56.6\%).
\end{itemize}

\textbf{Cluster 2: Bakery \& Gym-Concentrated (163 행정동)}

\begin{itemize}
\tightlist
\item
  Highest bakery spending (z = 0.56), gym spending, and gym density (z = 0.52). The largest cluster, so it works as the "typical active Seoul neighborhood."
\item
  Bakery customers are older than in Clusters 3 and 4 (30.5\% young).
\item
  Large spread and several outliers in gym spending, so 행정동 inside this cluster vary a lot.
\end{itemize}

\textbf{Cluster 3: Morning Gym \& Young Bakery (74 행정동)}

\begin{itemize}
\tightlist
\item
  Highest morning gym share (z = 0.91) and lowest evening share (z = -0.72).
\item
  Highest share of young bakery customers (45.1\%, z = 1.04).
\item
  \emph{Unexpected:} even with many young bakery customers, it has the \textbf{lowest} bakery share of spending (1.9\%). There is a lot of other spending in these areas, so bakeries are a small part of it.
\end{itemize}

\textbf{Cluster 4: Evening Gym \& Young Bakery (24 행정동)}

\begin{itemize}
\tightlist
\item
  Highest evening gym share (73.3\%, z = 1.81) and lowest morning share (z = -1.17). Young bakery customers, similar to Cluster 3.
\item
  Lowest gym spending and gym density, but the highest bakery store share (z = 0.65).
\item
  \emph{Caution:} many of these 행정동 have very few gym transactions (median of about 580 in 2025, compared with about 6,700 in Clusters 2 and 3), so their shares can reach extreme values like 0\% or 100\%. Cluster 4 is partly a \textbf{small-sample effect}.
\end{itemize}

\textbf{Overall.} Clusters 3 and 4 have the same young bakery customers but opposite gym timing, so \emph{when} people go to the gym separates them. Clusters 1 and 2 differ mainly in \emph{how much} bakery and gym activity there is.

\subsection{Context Variables}

These variables were not used for clustering.

\begin{longtable}[]{@{}lll@{}}
\toprule\noalign{}
Cluster & Mean worker share & Mean 자치구 obesity rate \\
\midrule\noalign{}
\endhead
\bottomrule\noalign{}
\endlastfoot
1. Low Bakery and Gym Concentration & 12.9\% & 30.1\% \\
2. Bakery \& Gym-Concentrated & 15.7\% & 29.4\% \\
3. Morning Gym \& Young Bakery & \textbf{39.7\%} & \textbf{27.3\%} \\
4. Evening Gym \& Young Bakery & 17.5\% & 29.1\% \\
\end{longtable}

Cluster 3 stands out: about 40\% of its population are workers, compared with 13\% to 18\% in the other clusters, and its 행정동 are in 자치구 with the lowest obesity rates.

\subsection{Spatial Patterns}

\begin{figure}[H]
\centering
\includegraphics[width=0.9\linewidth,keepaspectratio]{figures/p4_map_clusters_overview.png}
\caption{Overview map of clusters}
\end{figure}

\begin{figure}[H]
\centering
\includegraphics[width=0.9\linewidth,keepaspectratio]{figures/p4_map_clusters_small_multiples.png}
\caption{One map per cluster}
\end{figure}

The clusters are not randomly scattered, even though location was never used for clustering:

\begin{itemize}
\tightlist
\item
  \textbf{Cluster 3} forms a band through the center of Seoul along the Han River: Mapo, Yeongdeungpo, Yongsan, Jung, and the northern parts of Gangnam and Seocho. These are the main office districts.
\item
  \textbf{Cluster 1} is mostly on the outer edge: the north (Gangbuk, Dobong, Nowon), the west (Gangseo), and the southwest (Geumcheon, Gwanak). It also includes some large, low-density 행정동 in southern Seocho and Gangnam.
\item
  \textbf{Cluster 2} fills most of the residential areas in between.
\item
  \textbf{Cluster 4} is small and scattered with no area of its own, which supports the small-sample explanation.
\end{itemize}

\begin{figure}[H]
\centering
\includegraphics[width=0.9\linewidth,keepaspectratio]{figures/p4_map_variables.png}
\caption{Maps of the variables by quintile}
\end{figure}

The variable maps show why. \textbf{Worker share} and \textbf{morning gym share} are high in the same central office band, so the morning gym pattern likely comes from people working out before work. \textbf{Evening gym share} is higher in the outer residential areas. \textbf{Young bakery customers} are most common in Gwanak and Mapo, followed by Gwangjin, Seongdong, Yongsan, and Jung. Bakery and gym shares of spending look patchy with no clear regional pattern.

\subsection{Clusters and Obesity}

\begin{figure}[H]
\centering
\includegraphics[width=0.9\linewidth,keepaspectratio]{figures/p4_map_obesity_cluster_mix.png}
\caption{Obesity by 자치구 and cluster mix}
\end{figure}

Obesity is only available for the 25 자치구, so we compared each 자치구\textquotesingle s obesity rate with the share of its 행정동 in each cluster:

\begin{longtable}[]{@{}ll@{}}
\toprule\noalign{}
Cluster & Correlation with 자치구 obesity (n = 25) \\
\midrule\noalign{}
\endhead
\bottomrule\noalign{}
\endlastfoot
1. Low Bakery and Gym Concentration & r = 0.53 (p = 0.006) \\
2. Bakery \& Gym-Concentrated & r = 0.15 (p = 0.47) \\
3. Morning Gym \& Young Bakery & r = -0.72 (p \textless{} 0.001) \\
4. Evening Gym \& Young Bakery & r = -0.11 (p = 0.60) \\
\end{longtable}

The five 자치구 with the lowest obesity (Gangnam 20.4\%, Yongsan 22.9\%, Seocho 24.3\%, Jung 26.5\%, Mapo 27.1\%) have 29\% to 53\% of their 행정동 in Cluster 3. Dobong (34.7\%) and Yangcheon (32.9\%) have none. Cluster 1 makes up 62\% to 73\% of Gangbuk, Jungnang, and Geumcheon, three of the six most obese 자치구. This matches the preliminary check in Session 2, where 자치구 with high PC2 scores (residential, older bakery customers, evening gym use) had higher obesity (r = 0.57). It is still an association between areas with only 25 data points, not a causal effect (see 7.4).

\section{Classification Methodology and Performance (Task 3)}

\subsection{Setup}

\begin{longtable}[]{@{}>{\raggedright\arraybackslash}p{0.16\linewidth}>{\raggedright\arraybackslash}p{0.79\linewidth}@{}}
\toprule\noalign{}
& \\
\midrule\noalign{}
\endhead
\bottomrule\noalign{}
\endlastfoot
\textbf{Target} & Cluster label from Task 1 (1 to 4) \\
\textbf{Model} & Random forest (500 trees) \\
\textbf{Inputs} & The 8 original variables in their original units \\
\textbf{Not used} & Cluster labels, PC scores (the labels were made directly from them), 행정동 and 자치구 codes and names, populations, obesity \\
\textbf{Split} & 80\% train (292) / 20\% test (73), stratified by cluster, \texttt{random\_state=2026} \\
\textbf{Class imbalance} & \texttt{class\_weight="balanced"}, so mistakes on the small Cluster 4 count more \\
\textbf{Tuning} & Grid search over \texttt{max\_depth} (None, 4, 6, 8) and \texttt{min\_samples\_leaf} (1, 2, 4) with 5-fold stratified cross-validation on the training set, scored by macro F1 \\
\textbf{Chosen settings} & \texttt{max\_depth=6}, \texttt{min\_samples\_leaf=2} (CV macro F1 = 0.872) \\
\end{longtable}

\textbf{Why a random forest.} Our data has 365 rows, which is small for a neural network. A random forest works well on small tables, does not need scaled inputs, handles non-linear relationships, and can be explained exactly and quickly with SHAP\textquotesingle s \texttt{TreeExplainer}. We used the original variables instead of the transformed ones because tree splits are not affected by square root or log transforms, and original units make the SHAP plots easier to read.

\subsection{Results}

\begin{longtable}[]{@{}lll@{}}
\toprule\noalign{}
& Accuracy & Macro F1 \\
\midrule\noalign{}
\endhead
\bottomrule\noalign{}
\endlastfoot
Test set (73 행정동) & \textbf{0.945} & \textbf{0.934} \\
5-fold CV on all 365 행정동 & 0.899 (SD 0.040) & 0.878 (SD 0.046) \\
\end{longtable}

\begin{quote}
The random forest predicts the cluster of a 행정동 with \textbf{0.945 accuracy} on the test set, and about \textbf{0.90} in cross-validation.
\end{quote}

\begin{longtable}[]{@{}lllll@{}}
\toprule\noalign{}
Cluster & Precision & Recall & F1 & n (test) \\
\midrule\noalign{}
\endhead
\bottomrule\noalign{}
\endlastfoot
1. Low Bakery and Gym Concentration & 0.84 & 1.00 & 0.91 & 21 \\
2. Bakery \& Gym-Concentrated & 1.00 & 0.94 & 0.97 & 32 \\
3. Morning Gym \& Young Bakery & 1.00 & 0.93 & 0.97 & 15 \\
4. Evening Gym \& Young Bakery & 1.00 & 0.80 & 0.89 & 5 \\
\end{longtable}

\begin{figure}[H]
\centering
\includegraphics[width=0.9\linewidth,keepaspectratio]{figures/p5_confusion_matrix.png}
\caption{Confusion matrix}
\end{figure}

\begin{itemize}
\tightlist
\item
  69 of 73 test 행정동 were classified correctly. \textbf{All 4 mistakes were predicted as Cluster 1}, which is the "low activity" group. 행정동 that do not clearly match another profile end up closest to it, which fits with the soft borders between clusters.
\item
  Cluster 4 has the lowest recall (4 of 5), but with only 5 test 행정동, one mistake changes recall by 20 points.
\item
  The test result is at the high end of the cross-validation range (0.836 to 0.945 accuracy across folds), so \textbf{about 0.90} is a more realistic estimate.
\end{itemize}

\textbf{Extra checks}

\begin{itemize}
\tightlist
\item
  \textbf{Worker share:} adding it as a 9th input made the model slightly worse (CV accuracy 0.899 to 0.871, macro F1 0.878 to 0.838). It describes Cluster 3 well, but it adds no information beyond the 8 variables.
\item
  \textbf{Simple rules:} a single decision tree with 3 levels gets only 0.562 accuracy. The clusters come from four PCs that each mix all 8 variables, so a few cut-offs on single variables cannot reproduce them. This is why we explain the random forest with SHAP instead.
\end{itemize}

\textbf{What the accuracy means.} High accuracy is expected because the labels were made from the same variables. It shows that the clusters are consistent and can be recovered from the original variables, not that they are "true" groups or that they would generalize to other years.

\section{SHAP Analysis and Interpretation (Task 4)}

We used \texttt{shap.TreeExplainer} on the final model. A positive SHAP value means a variable pushed a 행정동 \textbf{toward} a cluster, and a negative value means it pushed it \textbf{away}. SHAP values were computed for all 365 행정동 because the test set has only 5 Cluster 4 행정동, which is too few for a per-cluster plot. As a check, the base value plus the SHAP values reproduces the predicted probabilities exactly.

\subsection{Global Feature Importance}

\begin{figure}[H]
\centering
\includegraphics[width=0.9\linewidth,keepaspectratio]{figures/p5_shap_global_bar.png}
\caption{Global SHAP importance by cluster}
\end{figure}

\begin{longtable}[]{@{}llllll@{}}
\toprule\noalign{}
Variable & C1 & C2 & C3 & C4 & Total \\
\midrule\noalign{}
\endhead
\bottomrule\noalign{}
\endlastfoot
bakery\_young\_share & 0.094 & 0.083 & \textbf{0.113} & 0.064 & \textbf{0.353} \\
gym\_evening\_share & 0.035 & 0.037 & 0.070 & \textbf{0.096} & 0.237 \\
gym\_morning\_share & 0.039 & 0.032 & \textbf{0.103} & 0.057 & 0.231 \\
bakery\_store\_share & \textbf{0.101} & 0.077 & 0.013 & 0.020 & 0.210 \\
gym\_txn\_share & 0.030 & 0.075 & 0.013 & 0.059 & 0.177 \\
bakery\_txn\_share & 0.045 & 0.071 & 0.043 & 0.017 & 0.175 \\
gym\_density & 0.054 & 0.064 & 0.013 & 0.022 & 0.154 \\
gym\_female\_share & 0.020 & 0.011 & 0.013 & 0.017 & 0.062 \\
\end{longtable}

\emph{Values are mean absolute SHAP values (average change in the predicted probability).}

\begin{itemize}
\tightlist
\item
  \textbf{\texttt{bakery\_young\_share} is the most important variable overall} and matters for all four clusters. Who buys the bread separates the clusters more than anything else.
\item
  \textbf{Morning and evening gym shares} come next. Most of their importance comes from Clusters 3 and 4.
\item
  \textbf{How much} is spent on bakeries and gyms (\texttt{bakery\_txn\_share}, \texttt{gym\_txn\_share}) is only in the middle. \emph{Who} and \emph{when} matter more than \emph{how much}.
\item
  \textbf{\texttt{gym\_female\_share}} barely changes any prediction, which matches the PCA, where it mostly loaded on PC4.
\end{itemize}

\subsection{Cluster-Specific Importance}

In each plot, each dot is one 행정동. Right means it pushes toward the cluster, and the color is the variable\textquotesingle s value (red = high, blue = low).

\begin{figure}[H]
\centering
\includegraphics[width=0.9\linewidth,keepaspectratio]{figures/p5_shap_beeswarm_cluster1.png}
\caption{SHAP beeswarm Cluster 1}
\end{figure}

\textbf{Cluster 1.} A \textbf{low} bakery store share is the strongest push toward Cluster 1, followed by \textbf{low} young bakery share, \textbf{low} gym density, and \textbf{low} bakery spending. The model recognizes Cluster 1 by what it \emph{lacks}: few bakeries, few gyms, and older bakery customers.

\begin{figure}[H]
\centering
\includegraphics[width=0.9\linewidth,keepaspectratio]{figures/p5_shap_beeswarm_cluster2.png}
\caption{SHAP beeswarm Cluster 2}
\end{figure}

\textbf{Cluster 2.} \textbf{High} bakery spending, gym spending, gym density, and bakery store share all push toward Cluster 2. A \textbf{high} young bakery share pushes \emph{away}. Cluster 2 is the only cluster where how much is spent matters as much as who and when.

\begin{figure}[H]
\centering
\includegraphics[width=0.9\linewidth,keepaspectratio]{figures/p5_shap_beeswarm_cluster3.png}
\caption{SHAP beeswarm Cluster 3}
\end{figure}

\textbf{Cluster 3.} \textbf{High} young bakery share and \textbf{high} morning gym share push toward it, and \textbf{high} evening gym share and high bakery spending push away. The remaining variables barely matter. Cluster 3 is the "cleanest" cluster: two or three variables are enough to identify it.

\begin{figure}[H]
\centering
\includegraphics[width=0.9\linewidth,keepaspectratio]{figures/p5_shap_beeswarm_cluster4.png}
\caption{SHAP beeswarm Cluster 4}
\end{figure}

\textbf{Cluster 4.} \textbf{High} evening gym share is the strongest push, followed by \textbf{high} young bakery share. \textbf{Low} gym spending and \textbf{low} morning share also push toward it, so the model partly identifies Cluster 4 by its very small amount of gym activity (2 of its 행정동 have 100\% of gym transactions in the evening).

\textbf{Do clusters have different sets of influential variables?} Yes. Clusters 1 and 2 are separated mainly by \textbf{supply and spending} (bakery store share, gym density, bakery and gym spending), while Clusters 3 and 4 are separated mainly by \textbf{timing and customers} (morning and evening share, young bakery share). Some variables matter for only one or two clusters: bakery store share is important for Clusters 1 and 2 but almost irrelevant for Cluster 3 (0.013), and morning gym share matters mostly for Cluster 3.

\subsection{Comparison with the Task 2 Cluster Profiles}

For each cluster, we compared the direction of the three most important SHAP variables with the Task 2 z-scores:

\begin{longtable}[]{@{}lllll@{}}
\toprule\noalign{}
Cluster & Top SHAP variable & High or low value pushes toward & Task 2 z-score & Agree \\
\midrule\noalign{}
\endhead
\bottomrule\noalign{}
\endlastfoot
1 & bakery\_store\_share & low & -0.70 & yes \\
1 & bakery\_young\_share & low & -0.47 & yes \\
1 & gym\_density & low & -0.68 & yes \\
2 & bakery\_young\_share & low & -0.32 & yes \\
2 & bakery\_store\_share & high & 0.36 & yes \\
2 & gym\_txn\_share & high & 0.18 & yes \\
3 & bakery\_young\_share & high & 1.04 & yes \\
3 & gym\_morning\_share & high & 0.91 & yes \\
3 & gym\_evening\_share & low & -0.72 & yes \\
4 & gym\_evening\_share & high & 1.81 & yes \\
4 & bakery\_young\_share & high & 1.03 & yes \\
4 & gym\_txn\_share & low & -0.32 & yes \\
\end{longtable}

\begin{quote}
\textbf{All 12 agree}, so the model separates the clusters for the same reasons we used to describe and name them.
\end{quote}

\textbf{What SHAP showed that the descriptive analysis did not:}

\begin{itemize}
\tightlist
\item
  \textbf{Cluster 2 is mostly identified by its older bakery customers} (young share z = -0.32). Its name is about concentration, and in the heatmap the young share does not stand out, but for the model it is the single most useful variable for this cluster.
\item
  \textbf{Cluster 4 is partly identified by low gym spending.} The name only mentions evening gyms and young bakery customers, but SHAP confirms that small gym activity is part of what defines it.
\item
  \textbf{Bakery spending is less important than it looks.} Cluster 2 has the clearest bakery spending difference in the heatmap (z = 0.56), but overall the model relies more on who buys bread than on how much.
\item
  \textbf{Gym female share} varies between clusters in the box plots (Cluster 1 highest, Cluster 4 lowest), but SHAP shows it is almost never needed to tell clusters apart.
\end{itemize}

\textbf{Caution.} SHAP explains how the \textbf{model} predicts cluster membership. It does not show that a variable causes a 행정동 to be in a cluster, and it says nothing about what causes obesity. Variables that move together, like morning and evening gym share, can share importance, so they should be read together.

\section{Discussion (Task 5)}

\subsection{Key Findings}

\begin{enumerate}
\def\labelenumi{\arabic{enumi}.}
\item
  \textbf{Seoul does not split into "bulk" and "cut" areas.} Bakery and gym activity are not two ends of one scale. In the PCA they load on different components, and none of the four clusters is a pure "bakery area" or a pure "gym area." What separates the clusters more is \emph{when} gyms are used and \emph{who} buys bread.
\item
  \textbf{The office center is its own type of neighborhood.} Cluster 3 (Morning Gym \& Young Bakery, 74 행정동) is almost entirely in the central business band along the Han River (Mapo, Yeongdeungpo, Yongsan, Jung, northern Gangnam and Seocho). Its worker share is about 40\%, compared with 13\% to 18\% in the other clusters, and its gyms are used much more in the morning. It looks like a commuter pattern: people work out before work and buy bread near the office.
\item
  \textbf{The cluster mix of a 자치구 lines up with its obesity rate.} Across the 25 자치구, a higher share of Cluster 3 행정동 goes with lower obesity (r = -0.72, p \textless{} 0.001), and a higher share of Cluster 1 (Low Bakery and Gym Concentration) goes with higher obesity (r = 0.53, p = 0.006). Cluster 1 is mostly on the outer edge of the city, and it makes up 62\% to 73\% of Gangbuk, Jungnang, and Geumcheon, three of the six most obese 자치구.
\item
  \textbf{Who buys bread and when people go to the gym matter more than how much they spend.} A random forest predicts the cluster of a 행정동 from the 8 original variables with 0.945 accuracy and 0.934 macro F1 on the test set (0.899 and 0.878 in 5-fold cross-validation). In SHAP, the most important variables are the share of bakery customers in their 20s and 30s, followed by the morning and evening gym shares. The amount spent on bakeries and gyms is less important. The top SHAP variables agree with the Task 2 profiles for all four clusters. Cluster 4 was the hardest to classify (recall 0.80), and all test mistakes were predicted as Cluster 1.
\end{enumerate}

\subsection{Research Question}

\begin{quote}
\emph{Can Seoul\textquotesingle s 행정동 be grouped based on fitness- and bakery-related commercial activity, and what characteristics distinguish these groups?}
\end{quote}

\textbf{Partly yes.} We found four groups, and three of them are clear and easy to describe: a low-activity outer ring (Cluster 1), a typical residential group (Cluster 2), and an office core (Cluster 3). The groups also have a clear location on the map, even though location was never used for clustering, which suggests they reflect real differences between neighborhoods and are not just noise.

However, the separation between the groups is weak. The silhouette score is 0.215, and k = 2 scores almost the same as k = 4, so the borders between clusters are soft and many 행정동 sit between two groups. Cluster 4 (24 행정동) is the least reliable: it has no spatial pattern, and its median 행정동 has only 580 gym transactions per year, so its "evening gym" profile is partly a small-sample effect.

The classifier and SHAP confirm that the four groups are consistent: they can be predicted from the original variables with about 90\% accuracy, and the variables the model relies on match the cluster profiles. What distinguishes the groups most is \textbf{who} buys bread (young vs. older customers) and \textbf{when} gyms are used (morning vs. evening), more than how much is spent.

For the second part of our goal, relating the groups to population and obesity, worker share describes Cluster 3 well (about 40\% workers), but adding it to the classifier did not improve it. It comes with the office pattern instead of defining it. The link to obesity exists, but it can only be measured at the 자치구 level (see 7.4).

\subsection{Practical Implications}

\textbf{Urban planners (Seoul Metropolitan Government)}

\begin{itemize}
\tightlist
\item
  The Cluster 1 행정동 in Gangbuk, Jungnang, Geumcheon, Dobong, and Gangseo have little gym and bakery activity and are in high-obesity 자치구. These are the first places to check for park access, walking paths, and public sports facilities.
\item
  Cluster 1 also includes some large 행정동 in southern Seocho and Gangnam that are mostly green space or low-density land. Low commercial activity there does not mean low access to exercise, so the cluster label should be checked against land use before choosing sites.
\end{itemize}

\textbf{Public health policymakers}

\begin{itemize}
\tightlist
\item
  Obesity data only exists for 25 자치구, but our cluster labels exist for 365 행정동. The share of a 자치구\textquotesingle s 행정동 in Cluster 1 or Cluster 3 can be used as a quick indicator of which parts of a 자치구 look most like high- or low-obesity areas. For example, Gangbuk is 73\% Cluster 1, while Mapo is 53\% Cluster 3.
\item
  Because bakery and gym activity vary separately, the food environment and the physical activity environment should be tracked with separate indicators, not combined into one "healthy area" score.
\end{itemize}

\textbf{Public health program planners (보건소)}

\begin{itemize}
\tightlist
\item
  \textbf{Timing:} in Cluster 3 areas, gyms are used mostly in the morning, while in the outer residential areas (Clusters 1 and 2) evening use is higher. Programs should follow that schedule, for example lunchtime or before-work programs in the office core and evening programs in residential 행정동.
\item
  \textbf{Who to reach:} many customers in Cluster 3 are commuters, not residents. A 보건소 in Jung or Yeongdeungpo would reach them better through workplace programs with local companies than through resident programs.
\item
  \textbf{Young bakery customers} are most common in Gwanak and Mapo, followed by Gwangjin, Seongdong, Yongsan, and Jung. These are candidate areas for nutrition campaigns aimed at people in their 20s and 30s.
\end{itemize}

\subsection{Limitations}

\textbf{Data}

\begin{itemize}
\tightlist
\item
  Sales are \emph{estimated} card sales, so cash payments are not counted, and the numbers are modeled by the data provider, not measured directly.
\item
  Obesity is only available for 25 자치구, so every obesity comparison uses 25 points and can be moved by a few districts. We cannot say anything about obesity in individual 행정동 or individual people.
\item
  Obesity is measured where people \textbf{live}, but card sales count where people \textbf{spend}. This matters most for Cluster 3, where many customers commute from other areas. The low obesity in Gangnam or Yongsan may reflect who lives there (for example, income) more than how workers spend.
\item
  We only used 2025, so we do not know if the clusters are stable over time.
\end{itemize}

\textbf{Preprocessing}

\begin{itemize}
\tightlist
\item
  60 of 425 행정동 were dropped because they had no bakery or gym transactions. These are not random: they are 행정동 with very little activity, so the results describe the more commercial parts of Seoul.
\item
  "Gym" is our own definition (Sports Club + Sports Instruction, without golf ranges). A different definition could change the gym variables.
\item
  Share variables like \texttt{gym\_morning\_share} are unstable when a 행정동 has very few gym transactions, which is the main reason Cluster 4 is hard to interpret.
\end{itemize}

\textbf{PCA}

\begin{itemize}
\tightlist
\item
  The four components keep 68.2\% of the variance, so about a third of the information is not used in clustering.
\item
  PCA only captures linear relationships between variables.
\item
  The clusters depend on how many components are used. With 6 components instead of 4, the groups change a lot (adjusted Rand index = 0.29), so the exact border of each cluster should not be over-interpreted.
\end{itemize}

\textbf{Clustering}

\begin{itemize}
\tightlist
\item
  The silhouette score (0.215) is low, so the clusters overlap. k = 4 was chosen because it is easier to interpret, not because it is clearly better than k = 2.
\item
  K-means assumes round clusters of similar size, which does not fit a small group like Cluster 4.
\end{itemize}

\textbf{Classification and interpretation}

\begin{itemize}
\tightlist
\item
  The cluster labels were created from the same variables the classifier uses, so high accuracy is expected. It shows the clusters are consistent and can be explained, not that they are "true" groups.
\item
  Cluster 4 has only 24 행정동 and 5 in the test set, so its recall of 0.80 comes from a single mistake. The test results (0.945 accuracy) are also at the high end of the cross-validation range (0.836 to 0.945), so about 0.90 is a more realistic estimate.
\item
  SHAP values were computed on all 365 행정동, including the training data, because the test set has too few Cluster 4 행정동 for a per-cluster plot. They describe how the model separates the clusters, not how well it generalizes.
\item
  SHAP explains how the \textbf{model} makes its predictions, not why neighborhoods are different. Correlated variables (for example, morning and evening gym share) can split importance between them.
\item
  None of these results are causal. Bakeries and gyms do not cause or prevent obesity in this analysis.
\end{itemize}

\subsection{Future Improvements}

\textbf{Additional data}

\begin{itemize}
\tightlist
\item
  Health data below the 자치구 level, if it becomes available, so obesity can be compared with clusters at the 행정동 level instead of 25 districts.
\item
  Income or housing price data, to check whether the obesity pattern is explained by income rather than commercial activity.
\item
  Parks, walking paths, and public sports facilities, since a lot of exercise happens outside paid gyms.
\item
  Other food categories (fast food, convenience stores, cafes) to describe the food environment more fully than bakeries alone.
\item
  Several years of data, to see whether 행정동 stay in the same cluster over time.
\end{itemize}

\textbf{Analytical approaches}

\begin{itemize}
\tightlist
\item
  Set a minimum number of gym transactions before computing time and customer shares, to reduce the small-sample problem behind Cluster 4.
\item
  Test cluster stability with bootstrapping or several random seeds.
\item
  Try clustering methods that allow uneven cluster shapes and sizes, such as Gaussian mixture models or HDBSCAN.
\item
  Use spatial methods that account for neighboring 행정동, since the maps show that clusters group together in space.
\item
  Model obesity directly (for example, a regression at the 자치구 level with income and worker share as controls) instead of only comparing cluster shares.
\end{itemize}

\section{Generative AI Disclosure}

We used Claude (Anthropic), a generative AI assistant, during this project. It helped us translate the original Korean datasets into English (only column names and text labels; values were not changed), debug and give recommendations to improve our Python code for the notebooks (data integration, PCA, maps, classification, and SHAP), design figures, and edit and organize the written reports. All analytical decisions, including the research question, datasets, variables, number of clusters, and cluster names, were made and reviewed by our team. 

\section{References}

\begin{itemize}
\tightlist
\item
  Park, S., \& Yoon, S. (2021). Development of a Big Data Machine Learning Model for Estimating Obesity Factors. Seoul Institute.
\item
  Shon, C., \& Yoon, N. (2025). Environmental Factors Affecting Obesity in Urban Residents in Metropolitan Area. Research Article.
\item
  A Comprehensive Framework for Explainable Cluster Analysis (2024).
\item
  Uncovering Student Profiles: An Explainable Cluster Analysis Approach to PISA 2022 (2024).
\item
  Lundberg, S. M., \& Lee, S.-I. (2017). A Unified Approach to Interpreting Model Predictions. Advances in Neural Information Processing Systems 30.
\end{itemize}

\end{document}
