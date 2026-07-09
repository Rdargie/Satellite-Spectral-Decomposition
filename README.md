# Agri-Spectral AI: Dimensionality Reduction and Sparse Matrix Completion for Satellite Imagery

[![Python 3](https://img.shields.io/badge/Python_3-blue?style=for-the-badge&logo=python)]()
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)]()
[![Geospatial](https://img.shields.io/badge/Geospatial-Rasterio%20%7C%20Xarray-4B8BBE?style=for-the-badge)]()

## The Scientific Objective
This project solves high-dimensional collinearity in hyperspectral satellite data and data loss in IoT sensor arrays using unsupervised machine learning.

## Machine Learning Architecture

### 1. Dimensionality Reduction (PCA)
* **Implementation:** Reduced a 50-band spectral matrix to the top 3 Principal Components.
* **Agronomic Value:** Isolates NIR and red-edge variance to automate vegetation health indexing.

### 2. Matrix Completion via SVD
* **Implementation:** Truncated SVD reconstructs missing sensor data nodes.
* **Evaluation:** Mean Squared Error (MSE) of **0.2693** on missing nodes.

## Tech Stack
* **Machine Learning:** `scikit-learn`, `numpy`, `scipy`
* **Geospatial:** `rasterio`, `xarray`
* **Visualization:** `matplotlib`, `seaborn`

## Repository Structure
* `data/` : Sample datasets.
* `notebooks/` : PCA and SVD workflows.
* `src/` : Modular preprocessing scripts.
