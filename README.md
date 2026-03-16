# Customer Segmentation using K-Means Clustering

## Project Overview

Customer segmentation is a key technique used by businesses to understand different groups of customers based on their behavior and purchasing patterns.

This project applies **K-Means Clustering**, an unsupervised machine learning algorithm, to segment customers of a mall based on:

* Age
* Annual Income
* Spending Score

The goal is to identify distinct customer groups that can help businesses design **targeted marketing strategies**.

---

# Objectives

* Perform **Exploratory Data Analysis (EDA)**
* Visualize customer distribution
* Apply **K-Means Clustering**
* Determine the optimal number of clusters using the **Elbow Method**
* Segment customers into meaningful groups

---

# Dataset

Dataset: **Mall Customers Dataset**

Features included:

| Feature                | Description                               |
| ---------------------- | ----------------------------------------- |
| CustomerID             | Unique ID for each customer               |
| Gender                 | Male / Female                             |
| Age                    | Age of the customer                       |
| Annual Income (k$)     | Annual income in thousands                |
| Spending Score (1-100) | Score assigned based on spending behavior |

---

# Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---

# Project Workflow

### 1️⃣ Data Loading

The dataset is loaded using **Pandas** and basic inspection is performed.

### 2️⃣ Data Exploration

Key insights are obtained through:

* Distribution plots
* Count plots
* Correlation analysis

### 3️⃣ Data Visualization

Visualizations used:

* KDE Plots
* Scatter Plots
* Pair Plots
* Box Plots

These help understand customer demographics and spending patterns.

### 4️⃣ Finding Optimal Clusters

The **Elbow Method** is used to determine the best number of clusters for K-Means.

### 5️⃣ K-Means Clustering

The K-Means algorithm is applied to group customers into clusters based on:

* Annual Income
* Spending Score

### 6️⃣ Cluster Visualization

Clusters are visualized using scatter plots to clearly show customer groups.

---

# Results

The model successfully segments customers into distinct groups such as:

* High Income – High Spending
* High Income – Low Spending
* Low Income – High Spending
* Low Income – Low Spending
* Average Customers

These insights can help businesses design **personalized marketing campaigns**.

---


# Sample Visualization

Example insights generated:

* Customer income vs spending clusters
* Distribution of spending scores
* Gender-based spending analysis

---

# Business Use Cases

Customer segmentation can help businesses:

* Improve targeted marketing
* Increase customer retention
* Identify high-value customers
* Optimize promotional strategies

---

# Author

**Venkatesh Metan**

Aspiring **Data Analyst**

Skills:

* Python
* Data Visualization
* Machine Learning
* Data Analysis

---

# If you like this project

Give this repository a **star** on GitHub!
