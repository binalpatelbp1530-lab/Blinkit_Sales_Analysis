Blinkit Sales Performance Analysis

End-to-End Retail Analytics using Python, Pandas, Matplotlib & Seaborn

---

📌 Project Overview

This project analyzes Blinkit’s sales, product performance, customer behavior, and delivery operations using 9 raw datasets.
Includes KPI computation, data cleaning, merging, visualization, and automated reporting (Excel + PDF).


---

🧠 Key Insights

Metric Value

GMV (Revenue) ₹4.29 Million
Total Orders 5,900
Items Sold 10,894
AOV ₹726.94
Items per Order 1.84



---

🛒 Product Performance



Top 10 products contribute a major portion of total GMV

Distribution reveals strong product concentration

Helps identify high-margin SKUs



---

📅 Monthly Revenue Trend

Shows demand pattern and peak sales months.

Seasonal pattern detected

Month-on-Month GMV fluctuations

Correlates well with customer order behaviour



---

🚚 Delivery Performance



Compared promised vs actual delivery times

Identified delays and on-time delivery rates

Can be used to optimize logistics decisions



---

🧼 Data Cleaning Steps

Performed using Pandas:

Standardized 50+ column names

Parsed inconsistent date formats

Converted numeric fields (price, quantity, amount)

Removed duplicates

Merged 9 datasets using keys like order_id, product_id, customer_id

Created computed fields (line_total, AOV, monthly_gmv)



---

📚 Project Structure

Blinkit_Sales_Analysis/
│
├── Blinkit_Sales_Analysis.ipynb
├── blinkit_analysis_output.xlsx
├── blinkit_analysis_report.pdf
│
├── data/
│ ├── blinkit_orders.csv
│ ├── blinkit_order_items.csv
│ ├── blinkit_products.csv
│ ├── blinkit_customers.csv
│ └── (others...)
│
├── blinkit_images/
│ ├── monthly_gmv.png
│ ├── top_products.png
│ ├── order_value_distribution.png
│ └── top_categories.png
│
└── README.md


---

📦 Output Files

✔ Excel Report (blinkit_analysis_output.xlsx)

Includes:

KPI summary

Monthly performance

Top products & categories

Sample sales dataset


✔ PDF Report (blinkit_analysis_report.pdf)

All visualizations combined automatically.


---

🚀 How to Run the Project

1️⃣ Clone the repository

git clone https://github.com/binalpatelbp1530-lab/Blinkit_Sales_Analysis.git

2️⃣ Install dependencies

pip install pandas numpy matplotlib seaborn

3️⃣ Run the notebook

jupyter notebook Blinkit_Sales_Analysis.ipynb


---

👤 Author

Binal Patel
Data Analyst | Python Developer
📍 India
🔗 GitHub: https://github.com/binalpatelbp1530-lab
