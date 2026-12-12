# Unsupervised Learning: Customer Segmentation with PCA, K-Means and Business Personas

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-KMeans%20%7C%20PCA-F7931E)
![Task](https://img.shields.io/badge/Task-Unsupervised%20clustering-green)

> End-to-end unsupervised pipeline that segments 2,025 retail customers into three behavioural groups. It uses a logged cleaning audit, PCA, K-Means with Elbow and Silhouette evidence, an Adjusted Rand Index stability check, and business personas that are validated against a campaign outcome the model never saw.

Built for the **DecodeLabs Data Science Industrial Training (Batch 2026): Project 3, Unsupervised Learning (Customer Segmentation)**.

---

## Table of Contents
1. [Overview](#overview)
2. [Dataset](#dataset)
3. [Pipeline Architecture](#pipeline-architecture)
4. [Key Features](#key-features)
5. [Results](#results)
6. [Figures](#figures)
7. [Repository Structure](#repository-structure)
8. [How to Run](#how-to-run)
9. [Tech Stack](#tech-stack)
10. [Design Decisions](#design-decisions)
11. [Limitations & Next Steps](#limitations--next-steps)
12. [Acknowledgement](#acknowledgement)
13. [Author](#author)

---

## Overview

Customers are not labelled by type, so the groups have to be discovered from behaviour. The project asks three questions:

1. Can 20+ customer columns be reduced to 2 or 3 dimensions without losing the structure?
2. How many segments exist, and what evidence supports that number?
3. What do the segments mean for marketing?

**Project requirements and how they are met**

| Requirement | Implementation |
|---|---|
| Reduce 20+ columns with PCA | 20 customer features, reduced to 3 principal components (56.7% of variance) |
| Justify K with Elbow and Silhouette | WCSS elbow and average silhouette for K = 2 to 10, in both the 3-D and the 95%-variance spaces |
| Translate clusters into personas | Three named personas with spend share, profile and a recommended action |
| Distance-based clustering | `StandardScaler` before PCA and K-Means, `log1p` on heavy-tailed spend features |

---

## Dataset

**Customer Personality Analysis** (Kaggle): <https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis>

| Item | Value |
|---|---|
| Customers in the raw file | 2,240 |
| Customers after cleaning | 2,025 |
| Columns in the raw file | 29 (tab-separated) |
| Enrolment period | July 2012 to June 2014 |
| Outcome columns | `AcceptedCmp1`–`AcceptedCmp5`, `Response`, `Complain` (not used to form clusters) |

The raw file is **not committed**. The notebook downloads it with `kagglehub`, or you can place `marketing_campaign.csv` in `data/` yourself.

---

## Pipeline Architecture

```mermaid
flowchart LR
    A["marketing_campaign.csv<br/>2,240 × 29"] --> M1

    subgraph M1["MODULE 1 · INPUT: cleaning and features"]
        B["Load (tab-separated)"] --> C["Six audited cleaning rules<br/>2,240 → 2,025"]
        C --> D["20 customer features"]
    end

    D --> M2
    subgraph M2["MODULE 2 · PROCESS: scale, compress, cluster"]
        E["log1p on skewed features<br/>StandardScaler"] --> F["PCA: 3 components"]
        F --> G["K-Means K = 2…10<br/>Elbow and Silhouette"]
        G --> H["Decision rule → K = 3"]
        H --> I["Stability check<br/>ARI vs 15-component space"]
    end

    I --> M3
    subgraph M3["MODULE 3 · OUTPUT: personas and validation"]
        J["Inverse transforms<br/>real cluster means"] --> K["Personas: spend and deal rule"]
        K --> L["Campaign response check<br/>(not used in clustering)"]
    end
```

---

## Key Features

### 1. Audited cleaning
Each rule removes rows and logs the count in `reports/cleaning_audit.csv`.

| # | Rule | Removed |
|---|---|---|
| 1 | Constant columns `Z_CostContact`, `Z_Revenue` | 0 rows (2 columns) |
| 2 | Invalid marital status (`Absurd`, `YOLO`); `Alone` → `Single` | 4 |
| 3 | Same customer recorded under two IDs, keep first | 183 |
| 4 | Missing income (dropped if under 5%) | 24 |
| 5 | Age over 100 (impossible birth years) | 3 |
| 6 | Income above Q3 + 3 × IQR | 1 |
| | **Total** | **215** |

### 2. Twenty features
Profile (`Age`, `Income`, `Education`, `Partnered`), household (`Kidhome`, `Teenhome`), relationship (`TenureDays`, `Recency`), spend on six product categories, four purchase channels, web visits per month, and the number of past campaigns accepted.

### 3. Scaling and skew
Before scaling, income held **99.95%** of the total variance, so K-Means would have grouped customers by income alone. After `StandardScaler` every feature holds an equal share (5%). Ten features with skewness above 1 are `log1p`-transformed first.

### 4. PCA with a stated trade-off
The 95% rule needs **15 components**. The brief asks for 2 or 3, so clustering uses 3 components (56.7% of variance). The 3-D result is then checked against the 15-component space.

### 5. Choosing K with a written rule
The rule was fixed before the result was read:
1. If the elbow is the same K in both spaces, choose it.
2. Otherwise choose the K with the best silhouette in the 3-D space.

Both spaces give an elbow at K = 3, so K = 3 is chosen. The silhouette for K = 2 is higher (0.442 vs 0.384), and the notebook reports that gap rather than hiding it.

### 6. Stability check
The Adjusted Rand Index between the 3-D clusters and the 15-component clusters is **0.967**. Dropping to 3 dimensions barely changed any customer's segment.

### 7. Personas with a visible rule
Clusters are ranked by two-year spend. The top group is **Premium Loyalists**. The middle group is named by its deal share, and the bottom group by its web visits.

### 8. Validation without leakage
The most recent campaign response (`Response`) was not used to form the clusters. It is used afterwards to check whether personas behave differently.

---

## Results

> Numbers come from the notebook run on the full dataset (seed 42). The elbow in this run was computed with the curvature fallback, because `kneed` was not installed. Install `kneed` and rerun to confirm the Kneedle result.

**Cleaning**

| Stage | Customers |
|---|---|
| Raw file | 2,240 |
| After cleaning | 2,025 (matches the reference project) |

**PCA**

| Components | Variance kept |
|---|---|
| 2 | 47.8% |
| 3 (used) | 56.7% |
| 15 (95% rule) | 95.6% |

Top features by absolute loading: PC1 is driven by meat, catalogue purchases, wine and income. PC2 by teenagers at home, deal purchases, age and web purchases. PC3 by education, tenure and web visits.

**Choosing K**

| K | Silhouette (3-D) | Silhouette (95%) |
|---|---|---|
| 2 | 0.442 (best) | 0.266 (best) |
| 3 (chosen) | 0.384 | 0.195 |
| 4 | 0.334 | 0.145 |

Elbow at K = 3 in both spaces. Final **silhouette at K = 3: 0.384**. **ARI 3-D vs 95%: 0.967.**

**Cluster quality**

| Cluster | Mean silhouette | Customers with negative silhouette |
|---|---|---|
| Premium Loyalists | 0.446 | 0.0% |
| Budget-Conscious Browsers | 0.426 | 0.3% |
| Deal-Driven Mid Spenders | 0.265 | 4.3% |

**Personas**

| Persona | Customers | Share of customers | Share of spend | Avg income | Avg two-year spend | Deal purchases | Web visits/month |
|---|---|---|---|---|---|---|---|
| Premium Loyalists | 617 | 30.5% | **64.1%** | 74,189 | 1,279 | 1.3 | 3.0 |
| Deal-Driven Mid Spenders | 610 | 30.1% | 31.3% | 54,512 | 631 | **3.9** | 6.2 |
| Budget-Conscious Browsers | 798 | 39.4% | 4.6% | 33,015 | 71 | 1.9 | **6.5** |

**Campaign response (last campaign, not used in clustering)**

| Persona | Response rate | Times the average |
|---|---|---|
| Premium Loyalists | 24.8% | 1.62 |
| Deal-Driven Mid Spenders | 14.4% | 0.94 |
| Budget-Conscious Browsers | 8.6% | 0.56 |

**Reading the results honestly**
- Premium Loyalists are about 30% of customers but about 64% of spend, and they respond to campaigns at roughly three times the rate of the Budget group.
- The silhouette of 0.384 means the groups overlap somewhat, which is normal for behavioural data. The Deal-Driven group has the most borderline customers.
- The reverse-engineered centroids differ from the real cluster means by 17.7% on average. This is expected, because PCA keeps only 56.7% of the variance. The persona figures therefore use the real cluster means.

---

## Figures

Each figure is shown below. The PNG copies are in `figures/`, and the notebook also saves a PDF of each one.

### Explained variance (PCA)
![PCA explained variance](figures/fig01_pca_explained_variance.png)

The 3 components used for clustering keep 56.7% of the variance. The 95% line is reached only at 15 components.

### PCA loadings
![PCA loadings](figures/fig02_pca_loadings.png)

PC1 is driven by spending and income, PC2 by teenagers at home and deal purchases, and PC3 by education and tenure.

### Elbow and silhouette in both spaces
![Elbow and silhouette](figures/fig03_elbow_and_silhouette_both_spaces.png)

The elbow is at K = 3 in both the 3-D and the 95% space. The silhouette is highest at K = 2, which the notebook reports.

### Per-customer silhouette
![Silhouette per sample](figures/fig04_silhouette_per_sample.png)

Most customers have a positive silhouette. Only a small share of the Deal-Driven group sits near the boundary.

### Clusters in PCA space (2-D)
![Clusters in PCA 2-D](figures/fig05_clusters_pca_2d.png)

### Clusters in PCA space (3-D)
![Clusters in PCA 3-D](figures/fig06_clusters_pca_3d.png)

### Personas: income versus two-year spend
![Personas](figures/fig07_personas_income_vs_spend.png)

Premium Loyalists sit at the top right. Budget-Conscious Browsers sit at the bottom left.

### Campaign response by persona
![Campaign response](figures/fig08_campaign_response_by_persona.png)

The last-campaign response follows the spend order: highest for Premium Loyalists, lowest for Budget-Conscious Browsers. These outcomes were not used to form the clusters.

---

## Repository Structure

```
.
├── README.md
├── requirements.txt
├── notebooks/
│   └── Project3_Customer_Segmentation_v2.ipynb
├── data/                           # marketing_campaign.csv (not committed)
├── figures/                        # fig01 … fig08 (PNG, plus PDF from the notebook)
└── reports/
    ├── customer_segments.csv       # every customer with cluster and persona
    ├── persona_matrix.csv          # persona summary table
    ├── cluster_ratios.csv          # cluster profile relative to the average
    └── cleaning_audit.csv          # rows removed by each cleaning rule
```

---

## How to Run

### Option A: Google Colab
1. Upload the notebook to Colab.
2. Run `!pip install kneed` first, then **Runtime → Run all**.
3. Download the outputs before the runtime resets:
   ```python
   !zip -r outputs.zip figures reports
   from google.colab import files; files.download("outputs.zip")
   ```

### Option B: Local
```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
jupyter notebook notebooks/Project3_Customer_Segmentation_v2.ipynb
```
The dataset is downloaded from Kaggle automatically, which needs a Kaggle account and API token. Alternatively place `marketing_campaign.csv` in `data/` and set `LOCAL_FILE` in Step 1.

---

## Tech Stack

- **Language:** Python 3.10+
- **Data:** pandas, NumPy
- **Modelling:** scikit-learn (`StandardScaler`, `PCA`, `KMeans`, `silhouette_score`, `adjusted_rand_score`), kneed (Kneedle elbow)
- **Visualization:** Matplotlib, Seaborn
- **Data access:** kagglehub

---

## Design Decisions

- **Clustering in 3 dimensions:** the brief asks for 2 or 3. The 95% space is kept as a check, not as the clustering space.
- **Outcome columns excluded from clustering:** the campaign response is used only for validation, so the personas are not judged on the data that formed them.
- **Written rule for K:** the rule was fixed before reading the result, so K was not chosen to fit a story.
- **Real means for personas:** reverse-engineered centroids are approximate, so the persona table uses exact cluster means.
- **Rule-based persona names:** the naming rule is visible in the notebook, so anyone can check it. It is written for K = 3 and must be reviewed by hand for any other K.

---

## Limitations & Next Steps

- Customers enrolled between 2012 and 2014. Refresh the segments on current data before using them for decisions.
- Silhouette of 0.384 means the groups overlap. Assignments near the boundaries are uncertain.
- The Kneedle elbow was not confirmed in this run, because `kneed` was not installed. Rerun with it installed.
- Persona names follow a simple rule and should be reviewed against the business context.
- Possible extensions: Gaussian Mixture Models or DBSCAN for comparison, PCA sensitivity analysis across different component counts, and a campaign-targeting model built on the personas.

---

## Author

**Hira Nawaz**
- GitHub: [@HiraNawaz2415](https://github.com/HiraNawaz2415)

*Built during the DecodeLabs Industrial Training Kit, Batch 2026.*
