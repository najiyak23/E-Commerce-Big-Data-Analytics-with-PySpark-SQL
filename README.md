# 🛒 E-Commerce Big Data Analytics with PySpark & SQL

### 📊 End-to-End Big Data Pipeline & Insights Project   

This project demonstrates **production-scale data analytics** using **PySpark** and **Spark SQL** on an **E-Commerce Events History** dataset with **885,000+ records**.  
It simulates a **real-world data engineering & analytics workflow** — from **data ingestion**, **cleaning**, **pipeline creation**, **SQL analysis**, and **visual insights** to **business recommendations**.

---
🚀 **Explore the full notebook here:** [View Project on Google Colab](https://colab.research.google.com/drive/1l68_k01EVFzhsBSiKmM3twJxRin48SPr?usp=sharing)


## 📁 Dataset Overview

**Source:** [Kaggle – E-Commerce Events History in Electronics Store](https://www.kaggle.com/datasets/mkechinov/ecommerce-events-history-in-electronics-store)

**Total Rows:** 885,129  
**Time Range:** September 24, 2020 – October 2020  

| Column | Description |
|--------|--------------|
| `event_time` | Timestamp of user activity |
| `event_type` | View / Cart / Purchase |
| `product_id` | Product unique ID |
| `category_id` | Category ID |
| `category_code` | Hierarchical category |
| `brand` | Product brand |
| `price` | Product price (USD) |
| `user_id` | Unique customer |
| `user_session` | Session identifier |

---

## ⚙️ Tech Stack

| Component | Tool |
|-----------|------|
| Language | Python |
| Big Data Framework | Apache Spark (PySpark) |
| SQL Engine | Spark SQL |
| Notebook | Google Colab |
| Visualization | Matplotlib / Seaborn |
| Storage | In-memory Spark DataFrame |

---

## 🧠 Project Workflow

### 1. **Data Ingestion**
- Downloaded dataset from Kaggle via `kagglehub`
- Loaded into **PySpark DataFrame** using `spark.read.csv()`

### 2. **Data Cleaning**
- Parsed timestamps → `timestamp` type  
- Handled nulls and type conversions  
- Extracted `event_date` for daily aggregation  
- Verified data integrity: **No missing key fields**

### 3. **Data Pipeline Setup**
- Created **in-memory table** `ecommerce_events`  
- Registered for SQL querying:
  ```python
  df.createOrReplaceTempView("ecommerce_events")
---

## 🧭 Business Recommendations

- 🛍 **Optimize conversion funnel**: High view-to-cart drop → improve checkout UX  
- 🎯 **Target top categories**: Focus marketing efforts on electronics & accessories  
- 💳 **Loyalty program**: Reward top repeat customers driving majority of revenue  
- 🧰 **Data instrumentation**: Implement event tracking for abandoned carts  

---

## 📊 Visualizations

- 📈 Event type distribution  
- 💰 Daily revenue trend  
- 🏷 Top 10 categories by revenue  
- 🔄 Conversion funnel chart  
- 🏢 Brand-wise performance  

*(Charts generated using Spark SQL + Matplotlib)*

---

## 🚀 Future Enhancements

- ⏰ Integrate **Apache Airflow** for pipeline scheduling  
- ☁️ Move data to **AWS S3** and query via **Athena**  
- 📊 Create interactive dashboards in **Power BI** / **Tableau**  
- 🔄 Add **streaming data simulation** using **Spark Structured Streaming**

---

