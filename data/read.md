
# Dataset: Customer Personality Analysis

## Dataset Source

This project uses the publicly available **Customer Personality Analysis** dataset from Kaggle.

- **Dataset Name:** Customer Personality Analysis
- **Source:** Kaggle
- **Author:** imakash3011
- **Dataset Link:** https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis
- **File Name:** `marketing_campaign.csv`
- **Number of Records:** 2,240 customers
- **Learning Type:** Unsupervised Learning

## Dataset Description

The dataset contains customer demographic information, purchasing behavior, product spending patterns, shopping preferences, and marketing campaign responses.

Each row represents an individual customer of a retail company.

### Feature Categories

| Category | Features |
|---|---|
| Customer Demographics | Year_Birth, Education, Marital_Status |
| Household Information | Income, Kidhome, Teenhome |
| Customer Activity | Dt_Customer, Recency, Complain |
| Product Spending | MntWines, MntFruits, MntMeatProducts, MntFishProducts, MntSweetProducts, MntGoldProds |
| Marketing Campaigns | AcceptedCmp1, AcceptedCmp2, AcceptedCmp3, AcceptedCmp4, AcceptedCmp5, Response |
| Purchasing Channels | NumWebPurchases, NumCatalogPurchases, NumStorePurchases |
| Website Activity | NumWebVisitsMonth |

## How to Download

1. Visit the [Kaggle dataset page](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis).
2. Sign in to your Kaggle account.
3. Click the **Download** button.
4. Extract the downloaded ZIP archive.
5. Copy `marketing_campaign.csv` into this directory.

## Directory Structure

```text
data/
└── raw/
    ├── README.md
    └── marketing_campaign.csv
```

## Loading the Dataset

The original dataset is tab-separated despite its `.csv` extension.

Use the following Python code to load it:

```python
import pandas as pd

df = pd.read_csv(
    "data/raw/marketing_campaign.csv",
    sep="\t"
)

print("Dataset Shape:", df.shape)
print(df.head())
```

## Dataset Characteristics

- 2,240 customer records.
- Contains numerical and categorical features.
- Includes customer demographics and purchasing behavior.
- Includes marketing campaign acceptance information.
- Does not contain predefined customer segmentation labels.
- Suitable for exploratory data analysis and unsupervised learning.

## Usage

The dataset is intended for educational, analytical, and research purposes, particularly customer behavior analysis and unsupervised customer segmentation.

## Attribution

All dataset credit belongs to the original Kaggle dataset creator.

**Original Source:** https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis
