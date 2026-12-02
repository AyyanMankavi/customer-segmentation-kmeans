# 🛍️ Customer Segmentation using K-Means Clustering

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_GITHUB_USERNAME/customer-segmentation-kmeans/blob/main/Customer_Segmentation.ipynb)
![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange)
![Type](https://img.shields.io/badge/Unsupervised-Learning-green)

A Machine Learning Lab mini project that groups mall customers into meaningful segments using **unsupervised learning (clustering)**, and suggests a marketing strategy for each group.

---

## 📌 Problem Statement
A shopping mall cannot design a separate offer for every customer, and one common offer for everyone does not work well. Using customer **age, gender, annual income and spending score**, this project automatically discovers groups of similar customers so that the mall can target each group differently.

## 📊 Dataset
**Mall Customers Dataset** (200 customers, public domain, Kaggle).

| Column | Description |
|---|---|
| `CustomerID` | Unique ID |
| `Gender` | Male / Female |
| `Age` | Age in years |
| `Annual Income (k$)` | Yearly income in thousand dollars |
| `Spending Score (1-100)` | Score assigned by the mall based on spending behaviour |

The CSV is included in the [`data/`](data) folder. There are no missing values or duplicates.

## 🔬 Approach
1. **Data understanding:** shape, types, missing values, duplicates, statistics.
2. **EDA:** gender split, distributions, box plots, scatter plots, correlation heatmap, outlier check.
3. **Preprocessing:** feature selection and **StandardScaler** scaling.
4. **Choosing K:** **Elbow method** + **Silhouette score**.
5. **Model A (main):** K-Means on *Annual Income + Spending Score*.
6. **Model B (extension):** K-Means on *Age + Annual Income + Spending Score* (3D).
7. **Segment profiling:** rule-based naming of every cluster.
8. **Algorithm comparison:** K-Means vs Hierarchical (Ward) vs Gaussian Mixture vs DBSCAN.
9. **Business strategy** for every segment.
10. **Prediction function** for new customers and **saved model** (`joblib`).

## 📈 Results

### Model quality (K-Means, K = 5)
| Metric | Value | Meaning |
|---|---|---|
| Silhouette score | **0.5547** | Higher is better (max 1) |
| Davies-Bouldin index | **0.5722** | Lower is better |
| Calinski-Harabasz index | **248.65** | Higher is better |
| Stability (10 random starts) | **ARI = 1.00** | Same groups every time |

### Customer segments found
| Segment | Customers | Share | Avg Age | Avg Income (k$) | Avg Spending Score | Suggested strategy |
|---|---|---|---|---|---|---|
| **Standard Customers** | 81 | 40.5% | 42.7 | 55.3 | 49.5 | General promotions, bundle offers, cross-selling |
| **Premium Customers** | 39 | 19.5% | 32.7 | 86.5 | 82.1 | VIP / loyalty programme, early access to launches |
| **Careful Wealthy** | 35 | 17.5% | 41.1 | 88.2 | 17.1 | Personalised offers, quality and luxury campaigns |
| **Budget Savers** | 23 | 11.5% | 45.2 | 26.3 | 20.9 | Value combos, clearance sales, low-cost promotions |
| **Enthusiastic Spenders** | 22 | 11.0% | 25.3 | 25.7 | 79.4 | Seasonal sales, coupons, EMI options, reward points |

![Customer segments](images/07_kmeans_clusters.png)

### Choosing K
Both methods agree on **K = 5**.

![Elbow and silhouette](images/06_elbow_and_silhouette.png)

### Algorithm comparison
| Algorithm | Clusters | Noise points | Silhouette ↑ | Davies-Bouldin ↓ | Calinski-Harabasz ↑ |
|---|---|---|---|---|---|
| **K-Means** | 5 | 0 | **0.5547** | 0.5722 | **248.65** |
| Hierarchical (Ward) | 5 | 0 | 0.5538 | 0.5779 | 244.41 |
| Gaussian Mixture | 5 | 0 | 0.5537 | 0.5760 | 244.94 |
| DBSCAN (eps 0.35, min_samples 3) | 7 | 11 | 0.5154 | 0.5562 | 207.81 |

> DBSCAN scores are computed without its 11 noise points, so they are not perfectly comparable with the other three.

K-Means was selected as the final model: best silhouette and Calinski-Harabasz scores, fast, stable and able to predict new customers instantly.

![Algorithm comparison](images/12_algorithm_comparison.png)

### Extended Model B (with Age)
Adding Age gives **K = 6** (silhouette 0.4284). For example, the "average income" group splits into a younger and an older group. Model A stays the main model because it is easier to visualise and explain.

![3D clusters](images/10_kmeans_3d.png)

## ⏱️ Complexity quick reference
*n* = customers, *k* = clusters, *d* = features, *i* = iterations

| Algorithm | Time complexity | Memory | Needs K? | Handles noise? |
|---|---|---|---|---|
| K-Means | O(n · k · d · i) | O(n · d) | Yes | No |
| Hierarchical (Ward) | O(n²) to O(n³) | O(n²) | Yes (to cut the tree) | No |
| Gaussian Mixture (full covariance) | O(n · k · d² · i) | O(k · d²) | Yes | No |
| DBSCAN | O(n log n) with an index, O(n²) worst | O(n) | No | Yes |

## 📁 Project Structure
```
customer-segmentation-kmeans/
├── Customer_Segmentation.ipynb   # main notebook (runs top to bottom in Colab)
├── data/
│   └── Mall_Customers.csv        # dataset
├── images/                       # all charts produced by the notebook
├── models/
│   ├── kmeans_model.joblib       # trained K-Means model
│   ├── scaler_2d.joblib          # fitted StandardScaler
│   └── segment_names.joblib      # cluster number -> segment name
├── outputs/
│   ├── customers_with_segments.csv
│   ├── segment_profile.csv
│   ├── algorithm_comparison.csv
│   └── results_summary.json
├── docs/
│   ├── Project_Synopsis.md       # short synopsis for approval
│   └── Viva_Questions.md         # viva preparation
├── requirements.txt
├── LICENSE
└── README.md
```

## ▶️ How to Run

### Option 1: Google Colab (recommended)
1. Open `Customer_Segmentation.ipynb` in Google Colab (use the badge at the top, or *File → Upload notebook*).
2. Click **Runtime → Run all**.
3. The notebook downloads the dataset by itself. If the internet link fails, it asks you to upload `data/Mall_Customers.csv`.

### Option 2: Run locally
```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/customer-segmentation-kmeans.git
cd customer-segmentation-kmeans
pip install -r requirements.txt
jupyter notebook Customer_Segmentation.ipynb
```

### Use the saved model
```python
import joblib
import pandas as pd

scaler = joblib.load("models/scaler_2d.joblib")
model = joblib.load("models/kmeans_model.joblib")
names = joblib.load("models/segment_names.joblib")

customer = pd.DataFrame([[90, 85]], columns=["Annual_Income", "Spending_Score"])
cluster = int(model.predict(scaler.transform(customer))[0])
print(names[cluster])   # Premium Customers
```

## 🧰 Tech Stack
Python · pandas · NumPy · Matplotlib · Seaborn · scikit-learn · SciPy · joblib · Google Colab

## ⚠️ Limitations
- Small dataset (200 customers) with few features.
- "Spending Score" is already provided; in a real system it would be calculated from purchase history.
- K-Means assumes roughly round clusters and is sensitive to outliers.

## 🚀 Future Scope
- Add RFM features (Recency, Frequency, Monetary value) from transaction data.
- Deploy as a **Streamlit / Flask** web app.
- Track how customers move between segments over time.
- Validate marketing strategies with A/B tests.

## 👤 Author
**[Your Full Name]**, Third Year B.Tech (Electronics & Telecommunication Engineering), [College Name]
GitHub: [@YOUR_GITHUB_USERNAME](https://github.com/YOUR_GITHUB_USERNAME)

## 📄 License & Credits
Code released under the [MIT License](LICENSE). Dataset: *Mall Customers*, Kaggle (public domain).
