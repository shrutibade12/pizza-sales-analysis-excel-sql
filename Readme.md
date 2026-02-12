
# 🍕 Pizza Sales Analysis

_Analyzing pizza sales performance using transactional order data to uncover revenue trends, customer demand patterns, and product performance using Excel and SQL._

---

## 📌 Table of Contents
- <a href="#overview">Overview</a>
- <a href="#business-problem">Business Problem</a>
- <a href="#dataset">Dataset</a>
- <a href="#tools--technologies">Tools & Technologies</a>
- <a href="#project-structure">Project Structure</a>
- <a href="#sql-analysis">SQL Analysis</a>
- <a href="#research-questions--key-findings">Research Questions & Key Findings</a>
- <a href="#dashboard-and-insights">Dashboard and Insights</a>
- <a href="#final-recommendations">Final Recommendations</a>
- <a href="#author--contact">Author & Contact</a>

---
<h2><a class="anchor" id="overview"></a>Overview</h2>

This project analyzes pizza sales performance using Excel-based transactional data.
An interactive dashboard was built to provide insights into:
- Overall revenue and order performance
- Daily and hourly demand trends
- Customer preferences by pizza category and size
- Best and worst selling pizzas
- Peak business days and time slots

The objective is to support data-driven decision-making in pricing, inventory planning, staffing, and marketing strategies.

---
<h2><a class="anchor" id="business-problem"></a>Business Problem</h2>

The pizza business operates with multiple product categories, sizes, and fluctuating customer demand throughout the day and week.
This analysis aims to:
- Understand overall sales and order performance
- Identify peak sales days and hours
- Determine top-performing pizza categories and sizes
- Identify best and worst selling products
- Optimize operations based on customer ordering behavior

The dashboard enables stakeholders to move from intuition-based decisions to data-backed strategies.

---
<h2><a class="anchor" id="dataset"></a>Dataset</h2>

- CSV files located in `/data/` folder (pizza_sales_data)

---

<h2><a class="anchor" id="tools--technologies"></a>Tools & Technologies</h2>

- Microsoft Excel
- Pivot Tables
- Pivot Charts
- Slicers
- Calculated Fields
- Interactive Dashboard Design
- Data Modeling
- KPI Cards

---
<h2><a class="anchor" id="project-structure"></a>Project Structure</h2>

```
pizza_sales_analysis/
│
├── README.md
├── .gitignore
├── pizza_sales_analysis_documentation.pdf
│
├── sql_queries/                  # SQL Queries documentation and file
│   └──pizza_sales_sql_queries.pdf
│   └──pizza_sales_sql_queries.sql
│
├── dashboard/                  # Excel dashboard file
│   └──pizza_sales_dashboard.xlsx
```

---
<h2><a class="anchor" id="sql-analysis"></a>SQL Analysis</h2>

In addition to Excel-based analysis, SQL queries were executed using SQL Server Management Studio (SSMS) to validate insights, perform aggregations, and answer business-critical questions directly from raw data.

**🗄️ Database Environment**
- Database Tool: SQL Server Management Studio (SSMS)
- Query Language: SQL
- Dataset: Pizza sales transactional data imported into SQL tables

**SQL Objectives**
The SQL analysis aimed to:
- Validate KPI calculations used in the dashboard
- Perform time-based and product-level aggregations
- Identify peak demand periods and top-performing products
- Ensure data accuracy before visualization

**SQL Analysis Performed**
1. Sales Aggregation
- Total revenue calculation
- Total orders and total pizzas sold

2. Temporal Analysis
- Daily order trends
- Hourly order distribution
- Identification of peak sales periods

3. Product & Category Analysis
- Best and worst selling pizzas
- Category-wise sales contribution
- Size-wise revenue and quantity analysis

**Key Findings from SQL**
- Weekend and evening hours generate the highest order volume
- Large pizzas are the most frequently ordered and highest revenue-generating size
- Classic and Chicken categories lead overall sales
- Bottom-selling pizzas contribute minimally to total revenue and require optimization

**Value Added by SQL**
- Improved confidence in dashboard KPIs
- Enabled faster validation of trends and insights
- Demonstrated end-to-end analytics workflow
- Showcased strong SQL + Excel analytical skillset

---
<h2><a class="anchor" id="research-questions--key-findings"></a>Research Questions & Key Findings</h2>

**📈 Sales Performance**
- Total Revenue: $817,860
- Total Orders: 21,350
- Average Order Value: $38.31

**📅 Demand Patterns**
- Orders peak on Fridays and weekends

**🍕 Category Performance**
- Classic pizzas contribute the highest sales volume
- Chicken category leads in revenue share

**📏 Size Preference**
- Large pizzas generate the maximum revenue
- Medium and Regular sizes follow

**🔥 Product Performance**
- A small group of bestsellers contributes significantly to total sales
- Certain piz*zas consistently underperform and need optimization.

---
<h2><a class="anchor" id="dashboard-and-insights"></a>Dashboard and Insights</h2>

**1. Overall Performance KPIs**
- Total Revenue: $817,860
- Total Orders: 21,350
- Total Pizzas Sold: 49,574
- Avg. Pizzas per Order: 2.32

**2. Daily Order Trend**
- Increasing trend toward the end of the week
- Friday records the highest order volume

**3. Hourly Order Trend**
- Strong lunch and dinner peaks
- Low demand during late night and early morning hours

**4. Category & Size Analysis**
- Classic pizzas dominate volume
- Large-size pizzas are the top revenue drivers

**5. Best & Worst Sellers**
- Bestsellers: Classic Deluxe, Barbecue Chicken, Hawaiian, Pepperoni
- Worst Sellers: Brie Carre, Mediterranean, Spinach Supreme

![Pizza Sales Dashboard](Images/dashboard.png)

---
<h2><a class="anchor" id="final-recommendations"></a>Final Recommendations</h2>

- Increase staffing and inventory during lunch and dinner peak hours
- Focus promotions on bestselling pizzas and large-size combos
- Reassess underperforming pizzas for pricing or recipe optimization
- Plan inventory and operations around weekend demand spikes
- Introduce time-based offers during off-peak hours

---
<h2><a class="anchor" id="author--contact"></a>Author & Contact</h2>

**Shruti Bade**    
📧 Email: shrutibade12@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/shruti-bade)  