# 🛍️ Toy Store E-commerce Data Analysis | Power BI Internship Project

## 📌 Project Overview

The **Toy Store E-commerce Data Analysis** project is an interactive Business Intelligence project developed using **Microsoft Power BI** as part of an internship.

This project uses the **Maven Fuzzy Factory dataset provided by Maven Analytics** to analyze an e-commerce business across multiple areas, including sales performance, product profitability, customer purchasing behavior, website traffic, and marketing effectiveness.

The main purpose of this project is to transform raw e-commerce data into meaningful business insights through data cleaning, data transformation, data modeling, DAX calculations, and interactive visualizations.

The report contains seven interactive dashboard pages designed to help understand business performance and support data-driven decision-making.

---

## 📂 Project Files

**Access the Power BI Project and Related Files:**

🔗 [View Project Files on Google Drive](https://drive.google.com/file/d/1jJIld_FD1nGtIsHvx0bReN-8lTgILApR/view?usp=sharing)

---

## 🎯 Project Objectives

The key objectives of this project are:

- Analyze overall sales performance and revenue trends.
- Monitor total orders, revenue, profit, and Average Order Value (AOV).
- Evaluate product-wise revenue, profitability, and units sold.
- Identify products with higher refund rates.
- Understand customer purchasing behavior and repeat purchases.
- Perform customer segmentation using RFM analysis.
- Analyze website sessions, traffic sources, and device preferences.
- Evaluate marketing campaign performance.
- Calculate website and campaign conversion rates.
- Build interactive dashboards to present business insights clearly.
- Support business decisions through data-driven analysis.

---

## 🛠️ Tools & Technologies Used

| Tool / Technology | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and data visualization |
| Power Query Editor | Data cleaning and transformation |
| DAX | Measures, calculated columns, and analytical calculations |
| Data Modeling | Creating relationships between tables |
| Power BI Visualizations | KPIs, charts, tables, and interactive reports |
| Maven Analytics Dataset | Source of e-commerce business data |

### Key Power BI Features Used

- KPI Cards
- Slicers and Filters
- Interactive Charts and Tables
- Drill-through Functionality
- Tooltips
- Page Navigation
- Calendar Table
- Time Intelligence Calculations

---

## 📊 Dataset Overview

**Dataset Name:** Maven Fuzzy Factory E-commerce Dataset  
**Source:** Maven Analytics

The dataset contains information about orders, products, customers, website sessions, pageviews, and refunds.

### Dataset Tables

| Table Name | Rows | Description |
|---|---:|---|
| orders | 32,313 | Contains order details, customer IDs, order dates, and website session IDs |
| order_items | 40,025 | Contains product-level order information, prices, and cost of goods sold |
| order_item_refunds | 1,731 | Contains refund information and refund amounts |
| website_sessions | 472,871 | Contains website session details, traffic sources, campaigns, and device types |
| website_pageviews | 1,188,124 | Contains website pageview activity and page URLs |
| products | 4 | Contains product information |
| data_dictionary | — | Provides descriptions of dataset fields |

### Important Dataset Fields

- Order ID
- User ID
- Product ID
- Order Date
- Website Session ID
- Product Price
- Cost of Goods Sold (COGS)
- Refund Amount
- UTM Source
- Marketing Campaign
- Device Type
- Pageview URL

---

## 🧹 Data Cleaning and Transformation

Data preparation was performed using Power Query Editor and DAX in Power BI.

The major steps included:

1. **Data Import:** Imported the Maven Fuzzy Factory dataset into Power BI.
2. **Data Inspection:** Reviewed tables, columns, data types, and data structure.
3. **Data Type Validation:** Checked and corrected data types for dates, IDs, numeric values, and text fields where required.
4. **Date Transformation:** Created a date-only Order Date column from the original order timestamp.
5. **Calendar Table Creation:** Created a separate Calendar table using DAX.
6. **Calculated Columns:** Added required columns to support time-based and customer analysis.
7. **Data Quality Checks:** Checked for blank values, duplicate session IDs, and unmatched session relationships.
8. **Data Preparation:** Prepared the cleaned data for modeling and dashboard development.

### Calendar Table

A separate Calendar table was created using DAX to support time-based analysis.

It includes:

- Date
- Year
- Month Number
- Month Name
- Month-Year
- Month Start

The Calendar table was connected to the Orders table using the Order Date field.

This enabled monthly and yearly analysis, including Month-over-Month (MoM), Year-over-Year (YoY), and Year-to-Date (YTD) calculations.

---

## 🔗 Data Modeling and Relationships

Data modeling was performed in Power BI Model View to connect the dataset tables and support accurate analysis.

### Relationships Created

| From Table | From Column | To Table | To Column |
|---|---|---|---|
| Orders | order_id | Order Items | order_id |
| Order Items | product_id | Products | product_id |
| Order Item Refunds | order_item_id | Order Items | order_item_id |
| Orders | website_session_id | Website Sessions | website_session_id |
| Orders | Order Date | Calendar | Date |

### Data Modeling Highlights

- Established relationships between orders, order items, products, refunds, website sessions, and the Calendar table.
- Configured relationship cardinality and cross-filter directions.
- Used the Calendar table for consistent date-based reporting.
- Used the connected data model to support sales, product, customer, website, and marketing analysis.

---

## 📐 DAX Measures and Calculations

DAX was used to create measures and calculated columns for business analysis.

### 1. Sales Performance Measures

- Total Revenue
- Total Orders
- Total Profit
- Average Order Value (AOV)
- Total COGS
- Net Revenue
- Total Refunds
- Profit Margin %

### 2. Time Intelligence Measures

- Previous Month Revenue
- Month-over-Month (MoM) Revenue Growth %
- Previous Year Revenue
- Year-over-Year (YoY) Revenue Growth %
- Year-to-Date (YTD) Revenue
- YTD Profit

### 3. Product Performance Measures

- Product Profit
- Product Profit Margin %
- Product Units Sold
- Average Profit per Item
- Revenue Contribution %
- Profit Contribution %
- Product Refund Rate %

### 4. Customer Analysis Measures

- Total Customers
- Repeat Customers
- Repeat Customer Rate %
- Average Items per Order
- RFM Customers

### 5. Website and Marketing Measures

- Total Website Sessions
- Website Orders
- Website Conversion Rate %

These calculations help evaluate business performance and provide insights through interactive report visuals.

---

## 📈 Dashboard Pages and Analysis

The Power BI report consists of **seven interactive pages**.

### 1. Home Page

The Home page acts as the landing page of the report.

**Key Elements:**
- Project title and tagline.
- Dataset overview.
- Business objective.
- Dashboard page descriptions.
- Interactive page navigation.

**Purpose:** Provides an introduction to the project and allows users to navigate to different dashboard sections.

### 2. Sales Performance KPI

This page provides an overview of the business's sales and financial performance.

**Key Performance Indicators (KPIs):**
- Total Orders
- Total Revenue
- Average Order Value (AOV)
- Total Profit

**Visualizations:**
- Orders Over Time
- Monthly Revenue and MoM Growth Trend
- Current Year vs Previous Year Revenue Trend
- Product-wise Refund Analysis

**Purpose:** Helps monitor sales trends, revenue growth, order performance, profitability, and refunds.

### 3. Product Performance Analysis

This page focuses on evaluating product-level performance.

**Key Analysis:**
- Product-wise Total Revenue
- Product Profit
- Product Profit Margin %
- Total Refunds
- Product Units Sold
- Refund Rate %
- Revenue Contribution %
- Profit Contribution %

**Visualizations:**
- Total Units Sold by Product
- Product Revenue vs Profit Margin Scatter Chart
- Product-wise Profit Margin
- Product-wise Refund Rate Trend by Year
- Product Performance Details Table

**Purpose:** Helps identify high-performing products, understand profitability, compare product contributions, and monitor refund activity.

### 4. Customers & Website Insights

This page analyzes customer behavior and website activity.

**Key Performance Indicators:**
- Total Customers
- Total Website Sessions
- Total Items Sold
- Website Conversion Rate %

**Visualizations:**
- Product-wise Order Items: Primary vs Additional
- Orders from New vs Repeat Sessions
- Orders Distribution by Device Type
- Website Sessions by Traffic Source
- Website Sessions by Marketing Campaign
- Customer Segmentation by RFM

**Purpose:** Provides insights into customer purchasing behavior, website activity, device preferences, traffic sources, and customer segments.

### 5. Marketing & Conversion Analysis

This page evaluates website traffic and marketing campaign effectiveness.

**Key Performance Indicators:**
- Total Customers
- Total Website Sessions
- Website Orders
- Website Conversion Rate %

**Visualizations:**
- Traffic Source-wise Conversion Rate
- Campaign-wise Sessions
- Website Sessions by Traffic Source
- Orders by Traffic Source
- Orders by Marketing Campaign
- Conversion Rate by Marketing Campaign

**Interactive Feature:**
- Traffic Source slicer to filter marketing and conversion analysis.

**Purpose:** Helps compare traffic sources and marketing campaigns based on sessions, orders, and conversion rates.

### 6. Campaign Details (Drill-through Page)

This page provides detailed analysis of a selected marketing campaign.

**Visualizations:**
- Monthly Sessions Trend for Selected Campaign
- Selected Campaign Performance Details Table

**Performance Details Include:**
- Campaign
- Total Sessions
- Website Orders
- Website Conversion Rate %
- Total Revenue

**Purpose:** Allows users to navigate from the main dashboard to a detailed campaign-level analysis using drill-through functionality.

### 7. Product Details (Drill-through Page)

This page provides detailed performance information for a selected product.

**Visualizations:**
- Monthly Profit Trend for Selected Product
- Selected Product Performance Details Table

**Performance Details Include:**
- Product Name
- Total Revenue
- Total Profit
- Profit Margin %
- Total Refunds
- Total Orders
- Total Items Sold
- Average Items per Order

**Purpose:** Helps analyze the selected product's financial performance, sales activity, profitability, and refunds in detail.

---

## ⭐ Key Features of the Dashboard

- **Interactive KPI Cards:** Display important business performance indicators.
- **Dynamic Slicers:** Allow users to filter data based on available report dimensions.
- **Time-Based Analysis:** Supports monthly, yearly, MoM, YoY, and YTD analysis.
- **Product Performance Analysis:** Evaluates revenue, profit, units sold, and refund rates.
- **RFM Customer Segmentation:** Groups customers using Recency, Frequency, and Monetary values with simplified score bands.
- **Website Analysis:** Evaluates website sessions, traffic sources, device types, and conversion rates.
- **Marketing Analysis:** Compares campaign performance through sessions, orders, and conversion rates.
- **Drill-through Functionality:** Enables navigation from summary pages to detailed campaign and product pages.
- **Tooltips:** Display additional information when users hover over data points.
- **Page Navigation:** Provides easy navigation between report pages.

---

## 💡 Business Insights and Findings

The dashboard provides a comprehensive view of e-commerce business performance.

- Sales analysis helps understand revenue trends, order volume, average order value, and profitability.
- Product analysis helps identify products based on revenue, profit margin, units sold, and refund rates.
- Customer analysis provides insights into purchasing behavior, repeat purchases, and customer retention opportunities.
- RFM segmentation helps categorize customers based on their purchasing activity and monetary contribution.
- Website analysis helps understand traffic sources, device preferences, sessions, and conversion rates.
- Marketing analysis helps compare campaigns based on sessions, orders, and conversion performance.
- Refund analysis helps monitor refund activity and identify products with higher refund rates.

Overall, these insights can help businesses identify growth opportunities, improve product performance, strengthen customer relationships, and optimize marketing strategies.

---



## 🚀 How to Explore the Project

1. Open the Google Drive project link provided above.
2. Access the Power BI report file.
3. Open the `.pbix` file using Microsoft Power BI Desktop.
4. Explore the seven dashboard pages using the page navigator.
5. Use slicers to filter and analyze the data.
6. Hover over charts to view additional tooltip information.
7. Use drill-through functionality to explore detailed product and campaign performance.

---

## 📚 Learning Outcomes

Through this internship project, I gained practical experience in:

- Importing and understanding structured datasets.
- Cleaning and transforming data using Power Query.
- Creating relationships and building data models.
- Developing DAX measures and calculated columns.
- Performing sales and financial analysis.
- Applying time intelligence calculations.
- Conducting customer segmentation using RFM analysis.
- Creating interactive dashboards and visualizations.
- Implementing slicers, tooltips, and drill-through functionality.
- Presenting business insights through data visualization.

---

## 🙏 Acknowledgement

I would like to thank **Maven Analytics** for providing the Maven Fuzzy Factory dataset, which made this project possible.

This project was developed as part of my internship to gain practical knowledge and experience in Microsoft Power BI, data analytics, and Business Intelligence.

---

## 👨‍💻 Project Information

| Details | Information |
|---|---|
| Project Name | Toy Store E-commerce Data Analysis |
| Project Type | Internship Project |
| Domain | E-commerce / Business Intelligence |
| Tool | Microsoft Power BI |
| Dataset Source | Maven Analytics |
| Report Pages | 7 |
| Primary Skills | Power BI, Power Query, DAX, Data Modeling, Data Visualization |

---

**Thank you for visiting this repository!** ⭐

If you find this project useful, feel free to explore the dashboard and its analysis.
