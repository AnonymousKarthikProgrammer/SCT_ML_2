# 🛍️ Customer Segmentation using K-Means Clustering

This project demonstrates **Customer Segmentation** using the **K-Means Clustering** algorithm on the `Mall_Customers` dataset.  
The goal is to group customers into distinct clusters based on their **Annual Income** and **Spending Score**, which helps businesses in **targeted marketing** and **personalized strategies**.

---

## 📂 Dataset
- **File:** `Mall_Customers.csv`  
- **Columns Used:**
  - `Annual Income (k$)`
  - `Spending Score (1-100)`

---

## ⚙️ Technologies Used
- Python 🐍
- Pandas
- Matplotlib
- Scikit-learn (sklearn)

---

## 🔑 Steps Performed
1. **Data Loading** – Imported the dataset using Pandas.  
2. **Feature Selection** – Chose `Annual Income` and `Spending Score`.  
3. **Elbow Method** – Used to determine the optimal number of clusters (`k`).  
4. **Model Training** – Applied **K-Means** with 5 clusters.  
5. **Visualization** – Plotted customer groups with different colors and marked centroids.  
6. **Cluster Assignment** – Added the cluster label to each customer record.

---

## 📊 Results
- The **Elbow Method** suggested `k=5` as the optimal number of clusters.  
- Customers were divided into **5 distinct groups** based on income and spending behavior.  
- The visualization shows clear separation between different customer types.  

Example clustered dataset:

| CustomerID | Gender | Age | Annual Income (k$) | Spending Score (1-100) | Cluster |
|------------|--------|-----|---------------------|-------------------------|---------|
| 1          | Male   | 19  | 15                  | 39                      | 4       |
| 2          | Male   | 21  | 15                  | 81                      | 2       |
| 3          | Female | 20  | 16                  | 6                       | 3       |

---

## 📷 Visualizations
- **Elbow Curve** (to find optimal clusters)  
- **Customer Segmentation Plot** (with 5 clusters + centroids)  

---

## 🚀 How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/your-repo.git
   cd your-repo
