# E-commerce-Customer-and-Sales-Analysis (Olist Dataset)

## Project Overview

This project explores customer purchasing behavior and business performance using the Olist Brazilian E-commerce Dataset.

The analysis focuses on five aspects:

- Monthly order trends and growth patterns
- Regional differences in sales performance
- Customer purchasing and repeat purchase behavior
- Product category performance and customer preferences
- Whether the low repeat purchase rate reflects a real business problem or limitations of the observation window

The goal is not only to describe the data, but also to investigate a business question:

> Is the extremely low repeat purchase rate caused by customer behavior, product characteristics, or the limited observation period?

---

## Dataset

This project uses the **Olist E-commerce Dataset**, a public Brazilian e-commerce dataset containing information on orders placed between **2016 and 2018**.

Main tables used:

| Table | Description |
| --- | --- |
| orders | Order information, including purchase timestamps and order status |
| customers | Customer identifiers and geographic locations |
| order_items | Products included in each order, prices, and freight costs |
| products | Product metadata and category information |
| product_category_name_translation | Translation of product category names from Portuguese to English |

---

## Analysis Questions

### Q1. Monthly Order Trend

- How did order volume change over time?
- How fast did the business grow month over month?

### Q2. Regional Performance

- Which states generated the highest order volume and revenue?
- Are strong markets driven by large order volumes or exceptionally high average order values?

### Q3. Customer Behavior

- How many customers made repeat purchases?
- What is the repeat purchase rate?
- Who are the most active customers?

### Q4. Product Performance

- Which product categories generated the highest sales volume?
- Which product categories generated the highest revenue?

### Q5. Customer Retention:
### Real Business Problem or Data Limitation?

- When did customers place their first orders?
- What products did new customers buy in their first purchases?
- Could the observation window affect the measured repeat purchase rate?

---

## Key Findings

### 1. Strong business growth

- Monthly order volume increased substantially throughout 2017 and peaked in November 2017.
- Order volume remained relatively high during most of 2018, suggesting that the business entered a more mature stage after rapid expansion.
- Growth remained positive overall but exhibited noticeable fluctuations.

---

### 2. Sales were highly concentrated geographically

- São Paulo (SP) generated both the highest order volume and the highest revenue.
- Revenue rankings closely matched order volume rankings.
- Regional sales performance appears to be driven primarily by order volume rather than exceptionally high average order values.

---

### 3. Repeat purchase rate was surprisingly low

- Approximately **97%** of customers placed only one order during the observed period.
- The repeat purchase rate was only around **3%**.
- A small group of customers purchased repeatedly, with the most active customer placing **17 orders**.

---

### 4. Product categories showed diverse purchasing patterns

- Bed Bath Table generated the highest sales volume.
- Health & Beauty generated the highest revenue.
- Product categories varied substantially in their average selling prices.

---

### 5. Low repeat purchase rate may be partially explained by data limitations

- More than half of customers made their first purchase in 2018.
- New customers purchased a wide range of products rather than concentrating on a single category.
- Because many customers entered the platform near the end of the observation window, the measured repeat purchase rate may underestimate long-term customer retention.

---

## Technologies Used

- Python
- Pandas
- DuckDB
- Matplotlib
- Jupyter Notebook

---

## Repository Structure

```text
├── README.md
├── ECommerce_Customer_and_Sales_Analysis.ipynb
├── data/
│   └── Olist dataset files
└── figures/
    └── charts and screenshots
