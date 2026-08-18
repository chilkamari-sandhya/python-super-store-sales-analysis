# 🛒 Superstore Sales Analysis using Python

## 📌 Project Overview

This project focuses on analyzing the Superstore sales dataset using Python to identify important business insights related to sales, profit, customers, products, categories, regions, monthly trends, and discounts.

The main objective is to transform raw sales data into meaningful insights that can support better business decision-making.

---

## 🎯 Business Problem

A large amount of sales data can be difficult to understand without proper analysis.

This project aims to answer important business questions such as:

- Which category generates the highest sales and profit?
- Which sub-categories are performing well?
- Which products generate the highest sales and profit?
- Which customer segment contributes the most?
- Which region performs best?
- How do sales and profit vary by month?
- Does discount affect profitability?
- Which products or sub-categories are generating losses?

---

## 📊 Dataset

The Superstore dataset contains information about orders, customers, products, sales, discounts, and profits.

### Important Columns

- Row ID
- Order ID
- Order Date
- Ship Date
- Ship Mode
- Customer ID
- Customer Name
- Segment
- Country
- City
- State
- Postal Code
- Region
- Product ID
- Category
- Sub-Category
- Product Name
- Sales
- Quantity
- Discount
- Profit
- Month

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib

---

## 🔍 Project Workflow

### 1. Data Loading
Loaded the Superstore dataset into Jupyter Notebook using Pandas.

### 2. Data Understanding
- Checked dataset shape
- Examined column names
- Checked data types
- Viewed sample records
- Generated descriptive statistics

### 3. Data Cleaning
- Checked missing values
- Checked duplicate records
- Verified data types
- Prepared the dataset for analysis

### 4. Data Preprocessing
- Converted date information where required
- Created a Month column from Order Date
- Prepared data for monthly and categorical analysis

### 5. Exploratory Data Analysis
Performed analysis based on:

- Category
- Sub-Category
- Customer Segment
- Region
- Products
- Sales
- Profit
- Quantity
- Discount
- Monthly performance

### 6. Data Visualization

Created visualizations including:

- Sales and Profit by Category
- Sales by Sub-Category
- Monthly Sales Trend
- Sales by Region
- Top 10 Products by Sales
- Discount vs Profit

### 7. Key Business Insights

The analysis identified:

- Technology as a strong-performing category.
- Consumer as the highest-performing customer segment.
- West as a strong-performing region.
- Certain sub-categories such as Tables, Bookcases, and Supplies showing negative profit.
- Monthly variations in sales and profit.
- Higher discounts can negatively affect profitability for some products.

### 8. Business Recommendations

Based on the analysis:

- Focus on high-performing technology products.
- Review pricing and costs for low-profit categories.
- Investigate loss-making sub-categories.
- Control excessive discounts.
- Strengthen customer retention strategies.
- Improve performance in lower-performing regions.
- Promote high-profit products.
- Use monthly trends for inventory and marketing planning.

---

## 📈 Key Results

The analysis provided the following overall results:

| Metric | Value |
|---|---:|
| Total Sales | 2,297,200.86 |
| Total Profit | 286,397.02 |
| Total Orders | 5,009 |
| Total Customers | 793 |
| Total Quantity Sold | 37,873 |

---

## 💡 Business Impact

This analysis can help businesses make data-driven decisions related to:

- Product strategy
- Pricing
- Discount management
- Inventory planning
- Customer targeting
- Regional marketing
- Profitability improvement

---

## 🚀 Future Improvements

The project can be extended by:

- Building an interactive Power BI dashboard
- Performing advanced statistical analysis
- Creating sales forecasting models
- Applying machine learning for sales prediction
- Performing customer segmentation
- Developing automated business reports

---

## 📁 Project Structure

```text
python-superstore-sales-analysis/
│
├── PYTHON_MINI_PROJECT_SUPERSTORE.ipynb
├── README.md
└── Superstore
