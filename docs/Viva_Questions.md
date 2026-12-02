# Viva Preparation: Customer Segmentation (K-Means)

Simple answers you can say in your own words.

---

### Basics

**1. What is your project about?**
It groups 200 mall customers into segments based on their income and spending score, so the mall can give each group a suitable offer.

**2. Is this supervised or unsupervised learning? Why?**
Unsupervised. Our data has no label column telling which group a customer belongs to; the algorithm finds the groups itself.
*Analogy:* a teacher making study groups by looking at students' marks, without being told the groups.

**3. What is clustering?**
Putting similar data points in the same group and different data points in different groups.

**4. What is K-Means?**
A clustering algorithm that makes K groups. It picks K centre points, assigns every customer to the nearest centre, moves each centre to the average of its group, and repeats until nothing changes.

**5. What is a centroid?**
The centre point (average customer) of a cluster.

### Data and preprocessing

**6. Which dataset did you use?**
Mall Customers dataset: 200 rows; columns are CustomerID, Gender, Age, Annual Income and Spending Score.

**7. Why did you scale the data?**
K-Means works on distance. A column with big numbers would dominate one with small numbers. Scaling puts all columns on the same ruler. I used StandardScaler (mean 0, standard deviation 1).

**8. Why did you not use CustomerID and Gender?**
CustomerID is only a label with no meaning. Gender is text and EDA showed that males and females behave almost the same, so it does not separate customers.

**9. Did you find outliers?**
Only 2 income values were flagged by the IQR method. They are real high-income customers, not errors, so I kept them.

### Choosing K

**10. How did you choose K = 5?**
With the Elbow method (the curve bends at 5) and the Silhouette score (highest at 5, equal to 0.5547). Both agree.

**11. What is inertia (WCSS)?**
The sum of squared distances of customers from their own cluster centre. Smaller means tighter clusters. It always decreases as K increases, so we look for the elbow.

**12. What is the Silhouette score?**
A value between −1 and +1 that tells how well separated the clusters are. Close to +1 is good; near 0 means overlapping clusters.

**13. What do Davies-Bouldin and Calinski-Harabasz measure?**
Both measure cluster quality. Davies-Bouldin: **lower** is better. Calinski-Harabasz: **higher** is better.

### Results

**14. What segments did you find?**
Standard Customers (81), Premium Customers (39), Careful Wealthy (35), Budget Savers (23) and Enthusiastic Spenders (22).

**15. Which segment is the most valuable and what do you suggest?**
Premium Customers (high income and high spending, average age about 33). Suggest VIP/loyalty programmes and early access to new launches.

**16. What would you do for Careful Wealthy customers?**
They have high income but low spending, so they can spend more. Use personalised offers and quality or luxury campaigns to convince them.

**17. Did you try other algorithms?**
Yes: Hierarchical (Ward), Gaussian Mixture and DBSCAN. K-Means had the best Silhouette (0.5547) and Calinski-Harabasz scores and was also fast, stable and able to predict new customers.

**18. Why did you not choose DBSCAN?**
It does not need K and detects noise, but it marked 11 customers as noise and its silhouette score was lower (0.5154). Also DBSCAN cannot easily assign a new customer to a segment.

**19. How do you know your clusters are stable?**
I ran K-Means with 10 different random starts. Every run gave the same groups (Adjusted Rand Index = 1.0).

**20. What is Model B?**
K-Means with Age added (3 features). It gave K = 6 and shows finer detail (for example, younger and older customers with the same income), but Model A is easier to explain and visualise.

### Concepts and limitations

**21. What are the drawbacks of K-Means?**
You must choose K in advance, it is affected by outliers and by random starting centres, and it works best with roughly round clusters.

**22. What is `n_init=10` and `random_state=42`?**
`n_init=10` runs K-Means 10 times with different starting points and keeps the best result. `random_state=42` fixes the randomness so results are the same every time.

**23. What is the time complexity of K-Means?**
O(n · k · d · i): n customers, k clusters, d features, i iterations.

**24. How can a new customer be assigned to a segment?**
Scale the new customer's values with the saved scaler and call `predict` of the saved K-Means model. The model finds the nearest centroid.

**25. How can this project be improved?**
Use real transaction data (RFM features), more customers, and deploy it as a web app using Streamlit or Flask.
