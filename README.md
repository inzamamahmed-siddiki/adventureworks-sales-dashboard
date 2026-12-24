# 🚲 Adventure Works Sales Dashboard

**What is selling, what is being returned, and who is buying?**

An interactive Power BI report for Adventure Works Cycles, a fictional company that sells bikes, accessories and clothing. Built as a guided course project.

📄 [View the report pages as a PDF](Adventure_Works.pdf)

## 🎯 Highlights
- **Latest month:** revenue of $1.83M (3.31% above target), 2,146 orders (0.88% below target) and 166 returns (better than the target of 169)
- **Most ordered product:** Water Bottle - 30 oz. (3,983 orders)
- **Most profitable product:** Mountain-200 Black, 46
- **Top subcategory by orders:** Tires and Tubes (about 9.1K)
- **Return rate:** 2.14% across the products in the summary table

## 🗃️ Data
Sample sales data from January 2016 to June 2017.

| Area | Fields shown in the report |
|---|---|
| Products | Category, subcategory, product name, retail price |
| Sales | Orders, revenue, profit |
| Returns | Return volume and return rate |
| Customers | Name, age, gender, income level, occupation |
| Geography | Continent and country |
| Targets | Monthly orders, revenue and returns |

The source data is not included in this repository.

## 🖼️ Report Pages

### 📈 Executive Summary
Monthly KPIs against targets, orders by category and subcategory, and product return rates.

![Executive summary](images/executive-summary.png)

### 🔎 Product Detail
Targets for a selected product, weekly profit with a trend line and forecast, weekly returns, and a price adjustment slider to see the effect on profit.

![Product detail](images/product-detail.png)

### 👥 Customer Detail
Orders by gender, income level, occupation and age, monthly orders and revenue, and the top customer.

![Customer detail](images/customer-detail.png)

## ⚙️ Features
- Date range and continent filters
- Navigation between summary, product and customer pages
- Price adjustment (what-if) analysis
- Profit forecasting

## 🛠️ Tools
Power BI · DAX
