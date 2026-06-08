# Biological Feature Screening for Predictive Modeling

Feature screening and relationship discovery for ML-ready biological datasets.

![Project figure](assets/figure-1.png)

## Overview

Studies relationships between quantitative biological variables using scatter plots and correlation tests. The project includes Pearson correlation for language proficiency and gray-matter density, plus Spearman correlation for non-normal ecological data.

This project is useful as a data science feature-screening workflow: it evaluates whether variables move together, checks whether linear assumptions are reasonable, and chooses correlation methods based on the structure of the data.

## Tools and Methods

- R
- ggplot2
- Scatter plots
- Pearson correlation
- Spearman correlation
- Assumption-aware analysis
- Feature screening
- Relationship discovery
- Nonparametric correlation

## Key Work

- Measured association between second-language proficiency and gray-matter density.
- Selected Spearman correlation when linear/normal assumptions were not appropriate.
- Connected correlation output to biological interpretation.
- Used scatter plots to assess whether relationships were linear, monotonic, or affected by outliers.
- Treated correlation as a preliminary modeling step before regression or prediction.

## Data Science Framing

- **Problem type:** Quantitative relationship discovery and feature screening.
- **Features:** Biological and ecological predictor variables.
- **Response variables:** Gray-matter density and plant production measures.
- **ML extension:** Correlated variables could be used as candidate features in regression models, with cross-validation used to test predictive value.

## Dataset

Language/gray-matter and plant nitrogen datasets from Whitlock and Schluter textbook resources.

## Files

- `analysis.ipynb`: Main analysis notebook copied from the original Colab notebook.
- `assets/`: Extracted figures from the notebook for GitHub previews and README visuals.

## Resume Summary

Used Pearson and Spearman correlation tests in R for feature screening and biological relationship discovery, supported by scatter plots and assumption-aware interpretation.
