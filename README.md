# AtliQ-Hardware-SQL-Case-Study-Sales-Customer-Insights
Analyzed 5.3M+ sales records of Atliq Hardware using SQL to generate insights on product growth, customer discounts, channel performance, and sales trends. Delivered business-driven recommendations that highlight market expansion, seasonal demand, and revenue contribution by channels.

# 📊 Atliq Hardware SQL Case Study (Codebasics Challenge)

## 📌 Project Overview
This project is inspired by the **Codebasics SQL Challenge**.  
Atliq Hardware, a global consumer electronics company, wanted to analyze its **sales, products, and customers** to gain valuable insights for decision-making.  

As a data analyst, I explored the company’s transactional database using **SQL** and answered **10 real-world business questions**.  
The objective was to showcase the ability to transform raw data into **actionable insights**.

---

## 🎯 Business Objectives
The project focuses on answering questions like:
- In which markets is Atliq Exclusive operating?  
- How did the product portfolio grow between 2020 and 2021?  
- Which product segments are the largest?  
- Which products have the highest and lowest manufacturing costs?  
- Who are the top customers receiving the most discounts?  
- What are the seasonal and monthly sales patterns?  
- Which sales channel contributes the most revenue?  
- What are the best-selling products in each division?  

---

## 🗄️ Database Description
The database is structured into **dimension** and **fact** tables:

- **dim_customer** → Customer details including region, market, and channel. (**209 rows**)  
- **dim_product** → Product details such as segment, division, and variant. (**397 rows**)  
- **fact_sales_monthly** → Monthly sales quantity data. (**1,425,706 rows**)  
- **fact_gross_price** → Pricing details of products. (**1,182 rows**)  
- **fact_manufacturing_cost** → Manufacturing cost data. (**1,182 rows**)  
- **fact_pre_invoice_deductions** → Discounts and deductions offered to customers. (**1,045 rows**)  
- **fact_post_invoice_deductions** → Post-invoice deductions. (**2,063,076 rows**)  
- **fact_forecast_monthly** → Forecasted sales quantities. (**1,885,941 rows**)  
- **fact_freight_cost** → Freight cost details. (**135 rows**)  

📊 **Total Rows in Database → ~5.38 Million**  

This structure represents a typical **sales and distribution database** used in business reporting.

---

## 📌 Tasks Performed (Explained in STAR Methodology)

### 1. Identify markets for Atliq Exclusive in APAC region
- **Situation**: Atliq Exclusive is a premium customer brand in APAC.  
- **Task**: Find out in which APAC markets it operates.  
- **Action**: Queried the customer table filtering by region = "APAC" and customer = "Atliq Exclusive".  
- **Result**: Provided a list of APAC markets where Atliq Exclusive has a presence.  

---

### 2. Compare unique products in 2020 vs 2021 and calculate growth percentage
- **Situation**: Management wanted to assess product portfolio growth.  
- **Task**: Compare the count of unique products across 2020 and 2021.  
- **Action**: Counted distinct product codes per year and calculated % change.  
- **Result**: Showed how much the portfolio grew, indicating expansion.  

---

### 3. Find the number of products in each segment
- **Situation**: Product managers track the spread of products by segment.  
- **Task**: Calculate product count per segment.  
- **Action**: Grouped products by segment and counted unique codes.  
- **Result**: Identified which segments had the largest product range.  

---

### 4. Compare segment-wise product counts between 2020 and 2021
- **Situation**: The company wanted to know which segments gained or lost products year over year.  
- **Task**: Compare product counts per segment across two years.  
- **Action**: Aggregated sales data and compared counts between 2020 & 2021.  
- **Result**: Showed differences by segment, highlighting growth or decline.  

---

### 5. Identify the product with highest and lowest manufacturing cost
- **Situation**: Manufacturing costs vary widely across products.  
- **Task**: Identify extremes in cost structure.  
- **Action**: Queried manufacturing cost table, sorted high and low.  
- **Result**: Reported the most and least expensive products to manufacture.  

---

### 6. List the top 5 Indian customers with the highest average discounts in 2021
- **Situation**: Discounts directly impact profitability.  
- **Task**: Find which customers in India got the highest discounts in FY21.  
- **Action**: Averaged discount percentage by customer in 2021.  
- **Result**: Ranked the top 5 customers receiving the most discounts.  

---

### 7. Analyze month-on-month sales trend for Atliq Exclusive
- **Situation**: Management wanted to see sales patterns for a key customer.  
- **Task**: Track monthly revenue trends.  
- **Action**: Multiplied sold quantity with gross price and aggregated by month.  
- **Result**: Displayed revenue growth trend over time in millions.  

---

### 8. Calculate quarterly sales quantity in FY 2020
- **Situation**: Seasonal demand affects quarterly performance.  
- **Task**: Calculate sales quantity per quarter in FY 2020.  
- **Action**: Converted months to quarters and summed sold quantity.  
- **Result**: Revealed the quarter with the highest sales activity.  

---

### 9. Evaluate sales contribution by channel in 2021
- **Situation**: Sales are spread across multiple channels.  
- **Task**: Measure each channel’s contribution to total revenue.  
- **Action**: Summed sales by channel and computed percentage contribution.  
- **Result**: Identified the most important sales channels for 2021.  

---

### 10. Identify the top 3 best-selling products in each division for 2021
- **Situation**: Each division wanted to know their best performers.  
- **Task**: Rank products by sales within each division.  
- **Action**: Aggregated sales, used ranking functions per division.  
- **Result**: Reported the top 3 products by quantity in each division.  

---

## 📈 Key Business Insights
- **Atliq Exclusive** operates in multiple APAC markets.  
- The product portfolio **expanded from 2020 to 2021**, reflecting growth in offerings.  
- Certain segments saw an increase in products, while others declined, highlighting strategic shifts.  
- Some Indian customers received **heavy pre-invoice discounts** in 2021.  
- Sales patterns showed clear **seasonal and monthly demand fluctuations**.  
- **Wholesale and retail channels** accounted for the majority of revenue contribution.  
- Best-selling products differed by division, showing **diverse consumer preferences** across markets.  

---

## ⚙️ Tools & Technologies
- **SQL** (MySQL)  
- **Database**: Provided `.sql` dump file  
- **Platform**: MySQL Workbench  

---


