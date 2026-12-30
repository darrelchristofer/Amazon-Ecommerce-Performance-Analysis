# Amazon E-Commerce Performance & Sales Analysis

An end-to-end e-commerce analytics portfolio project analyzing 1,000,000 Amazon transactions to evaluate global sales, product categories, and discounting strategies (March 2024 – March 2026).

**Tools Used:** Python (pandas, NumPy), Power BI, Jupyter Notebook

**Methods / Metrics:** Data Cleaning, Category Performance Analysis, Payment Method Analysis, Discount Analysis, Order Fulfillment Analysis, Dashboarding, Revenue, Order Volume, Return Rate, Customer Rating

Access files through Google Drive: https://drive.google.com/drive/folders/13eXbHbP3ItiIySf_Mc2o_NebY3l6YFvS?usp=sharing

---

## 📌 Business Case & Objectives
This project aims to identify the key factors that influence revenue, customer buying behavior, order fulfillment performance, and the impact of discounts to help improve business growth.

**Key Questions:**
* Which product categories generate the most sales and revenue?
* How do customers usually pay for their purchases?
* What causes delays in order processing and delivery?
* Do discounts help increase sales for different product categories?

---

## 🗂️ Dataset

This is a dataset that we can get through kaggle by the link below:

https://www.kaggle.com/datasets/sharmajicoder/amazon-e-commerce

or access through Drive:

https://drive.google.com/drive/folders/13xQoWz5UI0rZ1GfftVn-V2Lj4U1uOi_c?usp=drive_link

---

## 📊 Dashboard Preview

<img width="1273" height="713" alt="image" src="https://github.com/user-attachments/assets/bfe38e47-3f92-49f1-bcce-191489ff3228" />


(from page 1)

---

## 💡 Business Analysis & Insights

### 1. Revenue & Category Performance
* **Electronics Dominance:** Electronics is the leading revenue by a massive margin at **$6.58 Billion**, contributing for about **66%** of total revenue.
* **Other Top Categories:** Home ranks second with **$1.53 Billion**, followed by Sports at **$1.12 Billion**. Clothing ($0.4B) and Beauty ($0.3B) represent smaller revenue shares.
* **Revenue vs. Order Volume:** Despite the significant differences in total revenue, order volume across all categories is perfectly balanced at roughly **20%** each. Electronics earns much more revenue because its products are sold at higher prices, not because it receives more orders.

### 2. Payment Method Distribution
* Customer payment methods are **evenly** splited across all four supported channels:
  * **Credit Card:** 25.04%
  * **Cash on Delivery (COD):** 25.03%
  * **Debit Card:** 25.00%
  * **UPI:** 24.93%
* **Key Takeaway:** Since each payment method handles about 25% of all transactions, it is important to keep all payment options available and working. If one payment method becomes unavailable, the business could lose around 25% of potential orders.

### 3. Discounting Strategy
* **Electronics** receives the highest average discount rate at **40%**, which may help drive its strong sales performance and highest revenue.
* **Home (28%)**, **Sports (27%)**, and **Clothing (27%)** receive moderate discounting, while **Beauty (23%)** receives the lowest average discount.

### 4.  Order Fulfillment & Operational
* **Delivery Delays as a Major Concern:** Delayed orders are a significant operational risk, standing at **29.5% (294,983 orders)**, which nearly matches the on-time Delivered rate of **29.52% (295,234 orders)**.
* **In-Transit & Returned Orders:** 29.38% of orders (293,793) are in transit, while **11.6% (115,990 orders)** resulted in returns.
* **Customer Satisfaction:** Despite delivery delays, shipping durations strictly average between **3.16 to 3.18 days**, and overall customer satisfaction ratings remain incredibly steady around **3.9 / 5.0** across all categories.
* **Key Takeaway:** Reducing delivery delays and return rates can improve customer experience, increase operational efficiency, and support stronger business performance.

---

## 📁 Repository Structure

```text
├── .gitignore                            # Excludes the large raw datasets from repo
├── Amazon Analysis.pbit                  # Dashboard on Power BI Template File
├── Amazon Dashboard.pdf                  # PDF Export of dashboard
├── Amazon_E-Commerce_Data_Cleaning.ipynb # Python Data Cleaning Notebook
└── README.md                             # Analysis Summary & Documentation
