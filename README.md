# 🛒 SQL Sales Analysis Project  
### Analyzing Product Demand, Customer Behavior, and Acquisition Value Using SQL + Python

![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![SQL](https://img.shields.io/badge/SQL-SQLite-blue)
![Python](https://img.shields.io/badge/Python-3.10+-yellow)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange)

---

## 📚 Table of Contents

1. [Project Overview](#project-overview)  
2. [Dataset Description](#dataset-description)  
3. [Analysis Summary](#analysis-summary)  
   - [1. Product Restocking Optimization](#1-product-restocking-optimization)  
   - [2. Customer Behavior & Marketing Strategy](#2-customer-behavior--marketing-strategy)  
   - [3. Customer Acquisition Budget (LTV)](#3-customer-acquisition-budget-ltv)  
4. [Tools & Methods](#tools--methods)
5. [Conclusion](#conclusion)

---

## 📘 Project Overview

This project uses SQL analysis to extract business insights from a relational sales database containing customer, product, order, and payment information. Through structured queries and Common Table Expressions (CTEs), the analysis answers three key questions:

1. **Which products should we order more of or less of?**  
2. **How should we tailor marketing and communication strategies to customer behavior?**  
3. **How much can we spend on acquiring new customers?**  

The complete analysis is available in the Jupyter notebook inside the `notebooks/` directory.

---

## 🗄️ Dataset Description

The database contains eight tables:

- **Customers** — customer information  
- **Employees** — employee details and reporting structure  
- **Offices** — physical office locations  
- **Orders** — customer order headers  
- **OrderDetails** — order line items  
- **Payments** — customer payment history  
- **Products** — product catalog  
- **ProductLines** — product line classifications  

A full Entity–Relationship Diagram (ERD) is included in the `docs/` directory.

---

## 📊 Analysis Summary

The project answers the three business questions using SQL joins, aggregations, CTEs, correlated subqueries, and cohort-style logic.

---

### 1. Product Restocking Optimization

**Goal:** Identify which products require restocking based on demand and inventory levels.

Two KPIs were created:

- **Low-Stock Ratio**  
  \[
  \frac{\sum(\text{quantity ordered})}{\text{quantity in stock}}
  \]

- **Product Performance** (total revenue generated)  
  \[
  \sum(\text{quantity ordered} \times \text{price each})
  \]

**Insight:**  
The highest-priority products for restocking are in the **Vintage Cars** and **Motorcycles** categories.

Examples:

- *1968 Ford Mustang*  
- *1911 Ford Town Car*  
- *1928 Mercedes-Benz SSK*  
- *1960 BSA Gold Star DBD34*  
- *1997 BMW F650 ST*

These items show high sales and low inventory, making them critical to replenish.

---

### 2. Customer Behavior & Marketing Strategy

**Goal:** Segment customers based on profitability to inform marketing decisions.

Using a CTE, profit per customer was computed as:

\[
\text{Profit} = \sum(\text{quantityOrdered} \times (\text{priceEach} - \text{buyPrice}))
\]

#### ⭐ VIP Customers (Top Performers)

Examples:  
- Diego Freyre (Madrid, Spain)  
- Susan Nelson (San Rafael, USA)  
- Jeff Young (New York City, USA)

These individuals contribute disproportionately to revenue and should receive loyalty programs, exclusive offers, and premium service.

#### ⚠️ Less-Engaged Customers (Bottom Performers)

Examples:  
- Mary Young (Glendale, USA)  
- Leslie Taylor (Brickhaven, USA)  
- Franco Ricotti (Milan, Italy)

These customers may benefit from reactivation campaigns, onboarding guidance, or targeted promotions.

---

### 3. Customer Acquisition Budget (LTV)

**Goal:** Determine how much money the company can invest in acquiring new customers.

Using the profit-per-customer CTE, the **Customer Lifetime Value (LTV)** was computed:

\[
\text{LTV} \approx \$39{,}039.59
\]

**Interpretation:**  
If the company acquires 10 new customers, projected lifetime profit is:

\[
10 \times 39{,}039.59 \approx \$390{,}395
\]

This supports increasing marketing investment, especially since new customer acquisition has been declining since 2004.

---

## 🔧 Tools & Methods

**SQL Techniques Used**

- Aggregate functions  
- JOIN operations  
- Common Table Expressions (CTEs)  
- Correlated subqueries  
- Cohort analysis (via date extraction)  
- Truncated decimal calculations  
- Profit, revenue, and LTV metrics  

**Python**

- `sqlite3` for database connection  
- `pandas` for DataFrame manipulation  
- Jupyter Notebook for structured analysis  

---

## 🏁 Conclusion

Through SQL-based analysis, this project provides clear business recommendations:

- **Inventory Strategy:** Prioritize restocking Vintage Cars and Motorcycle products due to strong demand and low stock levels.  
- **Marketing Strategy:** Maintain engagement with high-value VIP customers while reactivating less-engaged ones with targeted campaigns.  
- **Acquisition Strategy:** Use the LTV estimate to guide marketing spend and support a strategic push toward new customer acquisition.

This project demonstrates how structured SQL analytics can translate raw transactional data into actionable insights that support growth, retention, and operational efficiency.

---

If you'd like, I can help you:  
• refine this README even further  
• generate a project banner  
• write a LinkedIn summary post  
• prepare a GitHub portfolio description