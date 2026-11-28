# Customer Segmentation Analysis

## Objective
To segment an e-commerce company's customers based on purchasing behaviour using the K-Means clustering algorithm.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset
Online Retail II Dataset (`online_retail_II.csv`)

## Methodology
1. Loaded and inspected the dataset.
2. Cleaned missing values, duplicates and invalid transactions.
3. Performed descriptive statistical analysis.
4. Created RFM features: Recency, Frequency and Monetary.
5. Standardised features using StandardScaler.
6. Used the Elbow Method to identify the optimal number of clusters.
7. Applied K-Means clustering.
8. Visualised customer segments using scatter plots.
9. Analysed cluster profiles and customer distribution.
10. Provided marketing recommendations for each segment.

## Results
- Total Customers: 5,878
- Number of Clusters: 3

### Customer Segments
| Cluster | Customers | Average Recency | Average Frequency | Average Monetary |
|---|---:|---:|---:|---:|
| 0 | 3,847 | 66.30 | 7.64 | 3136.13 |
| 1 | 2,009 | 461.86 | 2.21 | 747.33 |
| 2 | 22 | 23.09 | 143.05 | 173123.58 |

## Business Insights
- **Cluster 0 – Regular Customers:** Provide personalised recommendations and purchase incentives.
- **Cluster 1 – At-Risk Customers:** Send re-engagement emails and special comeback offers.
- **Cluster 2 – High-Value Customers:** Offer loyalty rewards, exclusive discounts and VIP benefits.

## Conclusion
K-Means clustering successfully segmented 5,878 customers into three groups based on their purchasing behaviour. These segments can help businesses develop targeted marketing strategies and improve customer engagement.
