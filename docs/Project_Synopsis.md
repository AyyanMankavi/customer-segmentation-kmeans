# Project Synopsis

**Title:** Customer Segmentation using Machine Learning (K-Means Clustering)
**Subject:** Machine Learning Lab
**Student:** [Your Full Name] | **Roll No.:** [Roll No.] | **Class:** Third Year B.Tech (Electronics & Telecommunication Engineering)
**College:** [College Name]
**Guide / Professor:** [Professor Name]
**Platform:** Python 3, Google Colab

---

## 1. Abstract
Businesses have many customers with different needs and spending habits. Giving the same offer to everyone is wasteful. This project applies **unsupervised machine learning (clustering)** on the Mall Customers dataset to automatically divide customers into groups (segments) using their income and spending behaviour. Each segment is then given a meaningful name and a suitable marketing strategy.

## 2. Problem Statement
To group 200 mall customers into meaningful segments, without any pre-defined labels, so that the mall can target every group with a suitable marketing strategy.

## 3. Objectives
1. Explore and visualise the customer data (EDA).
2. Pre-process the data (feature selection and scaling).
3. Find the optimal number of clusters using the Elbow method and Silhouette score.
4. Build a K-Means clustering model and interpret every cluster.
5. Compare K-Means with Hierarchical, Gaussian Mixture and DBSCAN clustering.
6. Suggest a marketing strategy for each segment.
7. Predict the segment of a new customer using the saved model.

## 4. Dataset
Mall Customers dataset (Kaggle, public domain): 200 records, 5 columns (CustomerID, Gender, Age, Annual Income in k$, Spending Score 1 to 100). No missing values.

## 5. Methodology
1. Data collection and understanding
2. Exploratory data analysis (histograms, box plots, scatter plots, correlation heatmap)
3. Pre-processing (StandardScaler)
4. Choosing K (Elbow + Silhouette)
5. Model building (K-Means) and visualisation
6. Cluster profiling and naming
7. Comparison with other algorithms using Silhouette, Davies-Bouldin and Calinski-Harabasz scores
8. Business strategy and new-customer prediction
9. Saving the model (joblib)

## 6. Tools and Technologies
Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, SciPy, Google Colab, GitHub

## 7. Results Obtained
- Optimal number of clusters: **K = 5** (both Elbow and Silhouette agree)
- Silhouette score **0.5547**, Davies-Bouldin index **0.5722**, Calinski-Harabasz index **248.65**
- Five segments: Standard Customers (40.5%), Premium Customers (19.5%), Careful Wealthy (17.5%), Budget Savers (11.5%), Enthusiastic Spenders (11.0%)
- K-Means gave the best Silhouette and Calinski-Harabasz scores among the four algorithms and was stable across 10 random starts.

## 8. Applications
Targeted marketing, loyalty programmes, personalised offers, product placement and customer retention in retail, banking, telecom and e-commerce.

## 9. Future Scope
Use real transaction data with RFM analysis, deploy as a web app (Streamlit / Flask), and track customer movement between segments over time.

## 10. References
1. Mall Customers dataset, Kaggle.
2. scikit-learn documentation (clustering and metrics modules).
3. MacQueen, J. (1967). Some methods for classification and analysis of multivariate observations.

**GitHub repository:** https://github.com/YOUR_GITHUB_USERNAME/customer-segmentation-kmeans

Student signature: ____________ Guide signature: ____________
