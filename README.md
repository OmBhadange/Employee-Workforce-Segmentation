# Employee Workforce Segmentation

An unsupervised machine learning project that segments employees using K-Means and Hierarchical Clustering to understand workforce characteristics and employee attrition patterns.

## Project Overview

This project uses the IBM HR Analytics Employee Attrition dataset to identify employee groups based on workforce characteristics. It applies clustering techniques and Principal Component Analysis (PCA) to explore employee segments and their retention patterns.

## Dataset Information

- Dataset: IBM HR Analytics Employee Attrition
- Total Records: 1,470
- Original Features: 35
- Final Segmented Dataset: 37 columns

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Machine Learning Techniques

1. K-Means Clustering
2. Hierarchical Clustering
3. Principal Component Analysis (PCA)
4. Dendrogram Visualization
5. Employee Attrition Analysis

## Key Results

### K-Means Clustering

| Cluster | Employees | Attrition Rate |
|---|---:|---:|
| Cluster 0 | 357 | 7.56% |
| Cluster 1 | 1,113 | 18.87% |

### Hierarchical Clustering

| Cluster | Employees | Attrition Rate |
|---|---:|---:|
| Cluster 0 | 1,287 | 17.87% |
| Cluster 1 | 183 | 3.83% |

### PCA Results

- Principal Component 1: 12.13%
- Principal Component 2: 7.85%
- Total Explained Variance: 19.98%

## Business Findings

- K-Means identified two employee groups with different workforce characteristics.
- K-Means Cluster 1 showed a higher attrition rate than Cluster 0.
- The higher-attrition K-Means group had a lower average monthly income.
- Hierarchical clustering produced a different employee grouping.
- The results can help HR teams investigate retention risks and plan employee engagement strategies.

## Repository Structure

```text
Employee-Workforce-Segmentation/
│
├── Employee_Workforce_Segmentation.ipynb
├── Employee_Workforce_Segmented.csv
└── README.md
```

## How to Run

1. Clone or download this repository.
2. Open the notebook in Google Colab or Jupyter Notebook.
3. Upload the original IBM HR Analytics CSV dataset when prompted.
4. Run the notebook cells sequentially.
5. Explore the clustering results and visualizations.

## Conclusion

This project demonstrates how unsupervised machine learning can support employee segmentation and workforce analysis. The findings provide useful insights into employee characteristics and attrition patterns.

---

**Developed by Om Bhadange**
