🛍️ Customer Segmentation using K-Means Clustering
📌 Project Overview

This project applies K-Means Clustering on the Mall Customers dataset to group customers into different clusters based on their Annual Income and Spending Score.

The main goal is to understand customer behavior and create meaningful segments that businesses can use for targeted marketing strategies.

📂 Files in this Repository

Task02_KMeans.ipynb → Jupyter Notebook with all preprocessing, clustering, and visualization steps.

Mall_Customers.csv → Original dataset used for clustering.

KMeans_Results.xlsx → Clustered results exported for easy viewing.

README.md → Project documentation.

🔑 Key Steps

Import dataset and libraries

Select features (Annual Income & Spending Score)

Apply Elbow Method to find the optimal number of clusters

Perform K-Means Clustering

Visualize customer clusters with scatter plots

Export results to Excel for further analysis

📊 Results

The optimal number of clusters = 5 (from the elbow method).

Customers are divided into 5 segments such as:

Cluster 1 → High Income, High Spending

Cluster 2 → High Income, Low Spending

Cluster 3 → Low Income, High Spending

Cluster 4 → Low Income, Low Spending

Cluster 5 → Average Customers

🚀 How to Run

Clone this repository

Open Task02_KMeans.ipynb in Jupyter Notebook / Google Colab

Run all cells to reproduce the results

✅ This repo demonstrates unsupervised machine learning with K-Means Clustering on real-world data.
