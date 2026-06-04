# Machine Learning Algorithms From Scratch

This repository contains the implementation of **K-Nearest Neighbors (KNN)** classification and **K-Means** clustering algorithms entirely from scratch. This project was developed as part of an Artificial Intelligence Lab assignment (CSE 3812 - Assignment 2).

## Overview

The primary objective of this assignment is to understand the mathematical and logical foundations of fundamental machine learning algorithms by implementing them without relying on high-level machine learning or data manipulation libraries like `scikit-learn` or `pandas`.

### Key Features Implemented:
* **Custom Data Loading**: Reading and parsing the dataset manually.
* **Data Normalization**: Manual implementation of Min-Max scaling to ensure all features contribute equally to distance calculations.
* **Train/Test Splitting**: Custom logic to randomly divide the dataset into training and testing subsets.
* **Distance Metrics**: Implementation of Euclidean distance (and/or other metrics) to calculate the distance between data points.
* **Majority Voting (KNN)**: Logic to determine the most frequent class among the K-nearest neighbors for classification.
* **Centroid Updates (K-Means)**: Logic to group data points into clusters and iteratively update cluster centroids.

## Files in this Repository

* `main.ipynb`: The primary Jupyter Notebook containing all the Python code for data processing, algorithm implementation (KNN and K-Means), and model evaluation.
* `wine.data`: The primary dataset used for the classification/clustering tasks.
* `dataset.txt`: Secondary dataset or pre-processed data format used during the assignment.
* `CSE_3812___Assignment___2.pdf`: The formal report and assignment documentation detailing the implementation steps, theoretical justifications, and methodologies.

## Prerequisites

To run the code in this repository, you only need a standard Python environment with Jupyter Notebook installed. 

Libraries used:
* `numpy` (for basic mathematical operations and array handling)
* `matplotlib` (for data visualization)
* Core Python modules (e.g., `math`, `random`)

*(Note: High-level libraries like `pandas` and `scikit-learn` were strictly forbidden and avoided.)*

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/sadmaaansakib/Machine-Learning-Algorithms-Scratch.git
   ```
2. Navigate to the directory:
   ```bash
   cd Machine-Learning-Algorithms-Scratch
   ```
3. Open the Jupyter Notebook:
   ```bash
   jupyter notebook main.ipynb
   ```
4. Run the cells sequentially to observe the data processing, model training, and final results.

## Author
Sadmaan Sakib
