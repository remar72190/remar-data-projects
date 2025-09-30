# remar-data-projects
“Portfolio showcasing SQL, Python, Excel, and Tableau projects.”
# 📊 Remar Alfonso – Data Analyst Portfolio

Welcome to my portfolio! Here, I showcase projects that highlight my skills in:
- SQL
- Python (pandas, matplotlib, seaborn)
- Excel / Google Sheets
- Tableau / Power BI

## 🚀 Featured Projects

### 1. Sales Analysis with SQL
- Cleaned and queried sales dataset using SQL
- Found top-performing products and seasonal trends
- [View Project Folder](./Sales-Analysis-SQL)

### 2. Customer Segmentation (Python)
- Used pandas & matplotlib to analyze customer data
- Visualized purchasing patterns
- [View Project Folder](./Customer-Segmentation-Python)

### 3. Global Recession Dashboard (Tableau)
- Built interactive dashboard in Tableau Public
- Analyzed unemployment & GDP trends
- [View Dashboard](https://public.tableau.com/your-dashboard-link)

---

📬 **Contact Me:**  
- LinkedIn: https://www.linkedin.com/in/remar-alfonso-0401372b2/  
- Email: remaralfonso@yahoo.com
# 🛒 Sales Analysis with SQL

## 📌 Project Overview
This project analyzes a sales dataset to uncover key business insights such as top-performing products, revenue trends, and customer purchasing patterns.  
The goal was to practice **data cleaning, SQL queries, and reporting**.

## 📂 Dataset
- Source: [Kaggle Sales Dataset](https://www.kaggle.com/) (or replace with your source)
- Size: ~50,000 rows
- Columns: `OrderID`, `Product`, `Quantity`, `Price`, `OrderDate`, `CustomerID`

## 🔧 Tools Used
- SQL (MySQL / PostgreSQL / SQLite)
- Excel (for quick validation)

## ⚡ Key Steps
1. Data Cleaning  
   - Removed null values  
   - Standardized product categories  
   - Converted date columns to proper formats  

2. Analysis Queries  
   - Top 10 products by sales  
   - Monthly revenue trends  
   - Best-selling regions/customers  
   - Seasonal patterns in orders  

3. Insights  
   - Product X had **25% higher sales** compared to the average product.  
   - November–December showed **40% sales increase**, likely due to holiday promotions.  
   - Region Y was underperforming compared to others, suggesting untapped opportunities.  

## 📊 Example Query
```sql
SELECT Product, SUM(Quantity * Price) AS Total_Sales
FROM sales
GROUP BY Product
ORDER BY Total_Sales DESC
LIMIT 10;
