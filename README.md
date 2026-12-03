# Concrete Strength Clustering and Fitting

## Student Details

- Student Name: Tharuna Sree Cheekuri
- Student Number: 25110897
- Assignment: Clustering and Fitting
- University: University of Hertfordshire

## Project Overview

This project investigates concrete compressive strength using statistical analysis, K-means clustering and linear regression. The main aim is to identify patterns in concrete mixture characteristics and evaluate the relationship between mixture composition, curing age and compressive strength.

## Dataset

The Concrete Compressive Strength dataset contains 1,030 observations and nine numerical variables. After removing 25 exact duplicate records, 1,005 observations were retained for analysis.

Dataset source:
https://archive.ics.uci.edu/dataset/165/concrete-compressive-strength

## Methodology

- Data cleaning and preparation
- Descriptive statistical analysis
- Pearson correlation analysis
- Grouped training and testing split
- Feature standardisation
- K-means clustering
- Elbow and silhouette analysis
- Back-scaling of cluster centroids
- Principal Component Analysis (PCA)
- Clustering predictions
- Simple and multiple linear regression
- Confidence intervals and prediction uncertainties
- Regression performance evaluation

## Visualisations

1. Strength distribution and curing-age groups
2. Pearson correlation heatmap
3. Elbow and silhouette analysis
4. K-means clusters and held-out predictions
5. Linear fitting and prediction uncertainty
6. Regression performance and residual diagnostics

## Key Results

| Evaluation Metric | Result |
|---|---:|
| Original observations | 1,030 |
| Cleaned observations | 1,005 |
| Training observations | 803 |
| Testing observations | 202 |
| Selected clusters | 8 |
| Training silhouette score | 0.2857 |
| Testing silhouette score | 0.2793 |
| Simple regression R² | 0.1799 |
| Multiple regression R² | 0.6323 |
| Simple regression RMSE | 14.00 MPa |
| Multiple regression RMSE | 9.37 MPa |

Multiple linear regression achieved better predictive performance than simple linear regression. However, considerable cluster overlap and regression uncertainty remain important limitations.

## Python Libraries

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Statsmodels

## How to Run

1. Open the Python notebook in Google Colab.
2. Run all code cells in sequence.
3. Upload the concrete_data.csv dataset when prompted.
4. Review the generated statistical and machine learning outputs.
5. Download the generated figures and analytical results.

## Project Files

- Concrete_Clustering_and_Fitting.ipynb
- concrete_data.csv

## Conclusion

The analysis identified eight exploratory concrete mixture clusters. Multiple linear regression provided better strength predictions than the cement-only model. Further validation and consideration of nonlinear relationships are required before practical engineering application.

## References

- James et al. (2023): https://www.statlearning.com/
- Lloyd (1982): https://doi.org/10.1109/TIT.1982.1056489
- NIST (n.d.): https://www.itl.nist.gov/div898/handbook/
- Rousseeuw (1987): https://doi.org/10.1016/0377-0427(87)90125-7
- Yeh (1998): https://archive.ics.uci.edu/dataset/165/concrete-compressive-strength

## Purpose

This repository was created for academic coursework and educational purposes.
