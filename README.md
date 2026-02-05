# KMeans – Customer Segmentation

This project demonstrates **customer segmentation using the KMeans clustering algorithm**.  
The goal is to group mall customers based on their purchasing behavior to help businesses
understand different customer types.

---

## 📌 Objective
To perform **unsupervised learning** using KMeans and segment customers based on:
- Annual Income
- Spending Score

---

## 📂 Dataset
**Mall Customer Segmentation Dataset**

Columns used:
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

> Note: `CustomerID` was dropped as it does not contribute to clustering.

---

## 🛠 Tools & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 🔄 Project Workflow
1. Load and explore the dataset  
2. Drop unnecessary columns  
3. Apply **StandardScaler** for feature scaling  
4. Use **Elbow Method** to find optimal number of clusters  
5. Train **KMeans** with selected K  
6. Assign cluster labels to customers  
7. Visualize clusters using scatter plots  
8. Analyze and interpret customer segments  

---

## 📊 Visualizations
- Elbow Curve (to select optimal K)
- Cluster scatter plot based on Income & Spending Score

---

## 📈 Result
Customers are grouped into different segments such as:
- High income – High spending
- High income – Low spending
- Low income – High spending
- Low income – Low spending

These insights can help businesses in **targeted marketing and decision making**.

---

## 📁 Files in Repository
- `kmeans.ipynb` – Complete implementation notebook
- `Mall_Customers.csv` – Dataset
- `segmented_customers.csv` – Dataset with cluster labels
- `README.md` – Project documentation

---

## ✅ Final Outcome
Successfully performed **customer segmentation using KMeans clustering** and gained
practical experience with unsupervised machine learning.

---
