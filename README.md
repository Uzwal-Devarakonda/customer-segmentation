# Customer Segmentation Using K-Means Clustering

## Project Overview
An unsupervised machine learning project that segments mall customers into distinct groups based on their annual income and spending scores using K-Means clustering.

## Objectives
- Identify meaningful customer segments.
- Apply K-Means clustering for unsupervised learning.
- Determine the optimal number of clusters using the Elbow Method.
- Evaluate clustering quality using the Silhouette Score.
- Visualize customer groups for business insights.

## Dataset
Mall Customer Segmentation Dataset:
- 200 customer records
- Annual Income
- Spending Score
- Age and Gender

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Joblib

## Methodology
1. Exploratory Data Analysis (EDA)
2. Feature selection: Annual Income and Spending Score
3. Feature scaling using StandardScaler
4. Optimal cluster selection using the Elbow Method
5. Silhouette Score evaluation
6. K-Means clustering with 5 clusters
7. Cluster visualization and interpretation

## Results
- Number of clusters: 5
- Silhouette Score: 0.5547
- Customers segmented: 200

The resulting clusters represent different customer profiles, including high-income/high-spending, low-income/high-spending, and other spending patterns.

## How to Run

1. Clone the repository.
2. Install dependencies:
   `pip install -r requirements.txt`
3. Download the Mall Customer Segmentation dataset and place it inside the `data` folder.
4. Open `notebooks/customer_segmentation.ipynb`.
5. Run the notebook cells sequentially.

## Model
The trained K-Means model and fitted scaler are saved together using Joblib for reuse.

## Author
Uzwal Devarakonda