# Bandgap Prediction Using Regression

## Overview
Developed a Random Forest regression model to predict electronic bandgaps from material compositions using data retrieved from the Materials Project database. Investigated the minimum training dataset size required for accurate prediction.

## Methodology
- **Data Acquisition:** Retrieved material compositions and bandgap values using the Materials Project API.
- **Feature Engineering:** Generated Magpie elemental descriptors using Matminer.
- **Dimensionality Reduction:** Applied Principal Component Analysis (PCA) and K-means clustering.
- **Feature Selection:** Identified the 20 most informative descriptors using Random Forest feature importance.
- **Model Evaluation:** Performed 5-fold cross-validation and assessed performance using MAE, RMSE and R².
- **Training Sample Analysis:** Evaluated predictive performance across varying training dataset sizes.

## Tools
Python | Scikit-learn | Pandas | NumPy | Matminer | Matplotlib | Seaborn

## Requirements
A valid [Materials Project API key](https://next-gen.materialsproject.org/) is required for data retrieval.

Create a local `.env` file containing:

```env
MP_API_KEY=your_api_key_here
```

The `.env` file is excluded from the repository for security reasons. Previously downloaded datasets can be used without repeating the API request.
