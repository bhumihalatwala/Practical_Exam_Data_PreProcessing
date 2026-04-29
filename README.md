# ✨ Data Preprocessing & Feature Engineering Project

## 📌 Overview
This project demonstrates a complete **data preprocessing pipeline** built using multiple real-world data sources. The goal was to transform raw, inconsistent, and unstructured data into a clean, structured, and machine-learning-ready dataset.

---

## 🧩 Data Sources
The dataset was constructed by integrating:
- 📄 CSV file (customer data)
- 🔗 JSON file (transactions)
- 🗄️ SQL database (product details)
- 🌐 API data (user enrichment)

These were merged using common keys like `customer_id` and `product_id`.

---

## 🧹 Data Cleaning & Preprocessing
Several issues were identified and resolved:
- ❗ Missing values across multiple columns  
- 🔄 Inconsistent formats (`None`, `NaN`, empty strings)  
- ⚠️ Outliers in numerical features  
- 🔤 Mixed data types (IDs with letters and numbers)

---

## 🛠️ Techniques Applied

### 🔍 Missing Value Handling
- Mean & Most Frequent Imputation  
- 🤝 KNN Imputer  
- 🔗 MICE (Iterative Imputer)  
- 🎲 Random Sampling with Missing Indicators  

---

### 📊 Outlier Detection & Treatment
- 📈 Z-score Method  
- 📦 IQR Method  
- 📉 Percentile Method  
- ✂️ Winsorization (capping extreme values)

---

### 🧠 Feature Engineering
- 📅 Date transformations (e.g., days since last purchase)  
- 🔢 Interaction features (purchase frequency, purchase per day)  
- 🔄 Mathematical transformations (log, square root, reciprocal)  
- ⚡ Power transformations (Box-Cox, Yeo-Johnson)

---

### 🔤 Categorical Encoding
- 🔢 Label Encoding  
- 🧩 One Hot Encoding  
- 📚 Ordinal Encoding  

---

### 📏 Feature Scaling
- ⚖️ StandardScaler  
- 📐 MinMaxScaler  
- 🛡️ RobustScaler  
- 📊 MaxAbsScaler  
- 🔄 Normalizer  
- 🧪 ColumnTransformer for combined transformations  

---

## 🏁 Final Output
- 📁 Cleaned and transformed dataset: `processed_customer_data.csv`  
- 🧾 Preprocessing pipeline: `feature_pipeline.ipynb` / `.py`  

---

## 🧠 Key Insights

### 🚧 Challenges Faced
- Handling missing and inconsistent data  
- Managing multiple data formats and merging them  
- Detecting and treating outliers effectively  
- Converting mixed and unstructured data into usable features  

---

### 🏆 Best Performing Techniques
- **KNN & MICE Imputation** → most effective for numerical data  
- **Most Frequent Imputation** → reliable for categorical data  
- **RobustScaler** → best for handling outliers  
- **StandardScaler** → ideal for normally distributed features  

---

## 🚀 Outcome
The final dataset is:
- ✅ Clean and consistent  
- 📊 Feature-rich  
- 🤖 Ready for machine learning models  

---

## 💡 Final Note
This project reflects a real-world data preprocessing workflow, combining multiple techniques to transform raw data into meaningful insights.

---
