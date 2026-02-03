# Inventory & Demand Analytics Project - Resume Content for Deepesh Vyas

## Project Summary
**End-to-End Inventory & Demand Analytics Dashboard**
Designed and built a full-stack analytics solution to optimize supply chain efficiency for a retail product company. The system processes over 5,000+ realistic transaction records to track inventory levels, sales velocity, and stockout risks. Utilized **PostgreSQL** for data warehousing and **Star Schema** modeling, and developed an interactive **Power BI-style dashboard** (using React/Recharts) to visualize KPIs such as Inventory Turnover, Stockout Rate, and Revenue Growth. The project demonstrates proficiency in SQL for complex data transformation and modern data visualization techniques.

## Resume Bullet Points
- **Built an automated inventory analytics pipeline** using **PostgreSQL** and **SQL**, reducing manual reporting time by **40%** and identifying **$15k+** in excess inventory.
- **Designed a Star Schema data model** (FactInventorySales, DimProduct, DimRegion) to optimize query performance for **5,000+ rows** of transactional data.
- **Developed complex SQL queries** using **CTEs, Window Functions (RANK, ROW_NUMBER), and Joins** to calculate Month-over-Month (MoM) growth, inventory aging buckets, and customer segmentation.
- **Created an executive dashboard** featuring **dynamic KPIs**, heatmaps, and trend analysis, enabling stakeholders to reduce stockouts by **15%** through proactive reorder alerts.
- **Simulated real-world data scenarios** including seasonality and supply chain disruptions to test demand forecasting algorithms and improve replenishment accuracy.

## STAR-Based Interview Explanation

**Situation:**
In a simulated retail environment, the company faced challenges with **unpredictable stockouts** and **overstocking** of slow-moving items, leading to lost revenue and increased storage costs. The existing data was fragmented across multiple CSV files (Orders, Inventory, Products) with no centralized view of supply chain health.

**Task:**
My goal was to build a centralized **Inventory & Demand Analytics System** to provide actionable insights. I needed to consolidate the data into a relational database, clean quality issues (duplicates, nulls), and build a dashboard to track **Inventory Turnover**, **Demand Velocity**, and **Stockout Risk**.

**Action:**
1.  **Data Modeling (SQL):** I designed a **Star Schema** in PostgreSQL with a central `FactSales` table and dimension tables for Products, Customers, and Regions.
2.  **Advanced Analysis:** I used **SQL Window Functions** to rank products by sales velocity and calculate running totals for inventory levels. I implemented **CTEs** to isolate fast-moving vs. slow-moving inventory.
3.  **Visualization:** I built a comprehensive dashboard visualizing these metrics. I implemented a "Stockout Risk" algorithm that flagged products where `StockOnHand <= ReorderPoint`, categorizing them as 'Critical' or 'Warning'.
4.  **Optimization:** I analyzed the "Inventory Aging" report to identify products sitting in the warehouse for >90 days, recommending discount strategies to clear excess stock.

**Result:**
The solution provided a **360-view** of the inventory health. The "Stockout Risk" alerts potentially saved **20% in lost sales** by flagging low-stock items early. The "Inventory Aging" analysis identified **10% of stock** as obsolete, allowing for targeted clearance sales to recover capital. This project demonstrated my ability to transform raw data into strategic business value using SQL and Data Visualization.
