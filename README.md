# Credit Card Customer Segmentation

## Project Overview

This project focuses on performing customer segmentation for a credit card company using a dataset containing information on customer behavior. The goal is to identify distinct groups of customers based on their transactional and interaction patterns. This segmentation is crucial for developing targeted marketing strategies, personalizing customer experiences, and optimizing business operations.

We use unsupervised machine learning techniques, primarily **K-Means++ clustering**, to group customers. The analysis follows a standard data science workflow:
1.  **Exploratory Data Analysis (EDA)** to understand the data's structure.
2.  **Data Preprocessing** to prepare the features for clustering.
3.  **Clustering** with K-Means, using the Elbow Method and Silhouette Analysis to determine the optimal number of clusters.
4.  **Cluster Profiling** to derive actionable business insights from the segments.

---

## Dataset

The project uses the `Credit Card Customer Data.csv` dataset. It contains 660 customer records with the following features:

-   `Sl_No`: Serial Number (identifier)
-   `Customer Key`: Unique Customer Identifier (identifier)
-   `Avg_Credit_Limit`: Average Credit Limit
-   `Total_Credit_Cards`: Total number of credit cards held
-   `Total_visits_bank`: Total visits to the bank
-   `Total_visits_online`: Total online visits
-   `Total_calls_made`: Total calls made to the bank

### Key Data Insights:

-   The dataset is clean with no missing values.
-   Features like `Avg_Credit_Limit` and `Total_visits_online` are heavily right-skewed, indicating that most customers have low values for these metrics.
-   The scales of the features vary significantly, necessitating standardization before clustering.

---

## Methodology

### Data Preprocessing
-   **Irrelevant Column Removal:** The `Sl_No` and `Customer Key` columns were dropped as they are unique identifiers and do not contribute to the clustering.
-   **Feature Scaling:** All remaining numerical features were scaled using `StandardScaler`. This is a critical step for distance-based algorithms like K-Means to prevent features with large magnitudes from dominating the clustering process.

### Optimal `k` Determination
The optimal number of clusters (`k`) was determined using two popular methods:
-   **The Elbow Method:** The plot of the Within-Cluster Sum of Squares (WCSS) against `k` showed a clear "elbow" at **k=3**.
-   **Silhouette Analysis:** This method also indicated that **k=3** provided the best-defined clusters, yielding the highest average silhouette score.

### Clustering Implementation
The final clustering model was implemented using the **K-Means++** algorithm with `k=3`. K-Means++ is a robust version of K-Means that improves cluster quality by intelligently initializing the cluster centroids, leading to faster and more stable convergence.

---

## Clustering Results & Business Insights

The analysis identified three distinct customer segments. By examining the average values of the features within each cluster, we can create a detailed profile for each segment.

### Cluster 0: "High-Value, Online-Savvy"
This segment represents the most profitable customers. They have the highest average credit limit and the most credit cards. They are highly engaged with the bank's digital channels, evidenced by high online visits and a low number of calls to the bank.
-   **Business Recommendation:** Focus on retention by offering exclusive digital services, premium online-only products, and loyalty programs. Personalize their app experience and communications.

### Cluster 1: "Low-Value, Bank-Dependent"
This segment consists of customers with a very low average credit limit and few credit cards. They show a clear preference for traditional banking channels, with a very high number of calls made and bank visits, and very low online engagement.
-   **Business Recommendation:** These customers require more support. Provide financial literacy resources and focus on improving traditional customer service channels. Encourage them to use digital services by demonstrating their benefits in-person at the bank or over the phone.

### Cluster 2: "Mid-Range, Balanced"
This segment is a promising group with medium-range metrics across the board. They have a mid-range credit limit and engage with both digital and traditional channels in a balanced way.
-   **Business Recommendation:** This segment has great growth potential. Offer them products and services that align with their current credit limit to encourage increased spending. Use a balanced marketing approach across both digital and traditional channels to nurture their growth.

---

## How to Run the Code

1.  Clone this repository or download the project files.
2.  Ensure you have the `Credit Card Customer Data.csv` file in the same directory as the Python script.
3.  Install the required libraries:
    ```bash
    pip install pandas numpy scikit-learn matplotlib seaborn
    ```
4.  Run the Python script in your preferred environment (e.g., Jupyter Notebook, VS Code, or from the terminal).
