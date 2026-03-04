# Credit Card Customer Segmentation – K-Means Clustering

**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn (KMeans, PCA, StandardScaler) — Google Colab  
**Program:** Master in Data Analytics – ProfessionAI

---

## What's this about

This project applies unsupervised machine learning to segment credit card customers into behavioral profiles. The goal is to identify distinct customer groups that could inform targeted marketing strategies.

Dataset: ~8,950 credit card customers with 17 behavioral variables (balance, purchases, cash advance, payments, credit limit, etc.).

Built as part of my Data Analytics Master at ProfessionAI — this was my first machine learning project.

---

## Workflow

**1. Data cleaning**
- Filled missing values in `MINIMUM_PAYMENTS` and `CREDIT_LIMIT` with column means rather than dropping rows
- Checked and corrected logical inconsistencies — e.g. cases where `MINIMUM_PAYMENTS > PAYMENTS` (2,665 cases) or sub-totals exceeded totals — capped them at the theoretical maximum to avoid distorting the clustering

**2. Exploratory Analysis**
- Distribution histograms for key variables: most customers cluster near zero for purchases, cash advance, and installments — a heavily right-skewed dataset
- Correlation heatmap: strong links between `PURCHASES`, `ONEOFF_PURCHASES`, and `PURCHASES_TRX`; `PRC_FULL_PAYMENT` negatively correlated with balance and cash advance (expected)
- Boxplot to visualize outliers and spread

**3. Preprocessing**
- Standardized all numeric features with `StandardScaler` before clustering

**4. Clustering**
- Used the **Elbow Method** (k=2 to 10) to determine optimal number of clusters → **4 clusters**
- Applied **K-Means** with k=4, assigned each customer to a cluster
- Calculated mean profile per cluster across key variables

**5. Visualization**
- Bar chart comparing cluster profiles across key variables
- **PCA** (2 components) to reduce dimensionality and plot clusters in 2D space — PC1 represents spending volume, PC2 behavioral patterns

---

## The 4 customer segments

| Cluster | Profile | Marketing strategy |
|---|---|---|
| 0 | Low usage, small purchases, occasional spenders | Re-engagement campaigns, introductory offers |
| 1 | Regular and cautious, consistent low-to-mid spending | Loyalty rewards, gradual credit limit increases |
| 2 | Installment-oriented, interested in flexible payment | Promote installment plans, BNPL partnerships |
| 3 | High spenders, high balance, intensive card use | Premium services, travel benefits, concierge |

---

## Files

- `progetto.ipynb` — full notebook (runs on Google Colab)
- `credit_card_customers.csv` — source dataset (needs to be in Google Drive if running the notebook)

---

*Part of my ongoing Data Analytics portfolio. More projects coming.*
