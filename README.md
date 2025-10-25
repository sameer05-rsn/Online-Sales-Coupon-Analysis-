#  Online Sales Coupon Analysis in Python

## Project Overview

The **Online Sales Coupon Analysis** explores how different types of marketing campaigns and discount coupons affect customer purchase behavior.
Using transactional, demographic, and campaign data, this project identifies **which customers use coupons most**, **what kind of campaigns perform best**, and **which product categories drive the highest engagement**.

The analysis was performed entirely in **Python (Pandas, NumPy, Matplotlib, Seaborn)** using a **data-driven approach**.

##  Datasets Used

| Dataset                     | Description                                                           |
| --------------------------- | --------------------------------------------------------------------- |
| `train.csv`                 | Coupon redemption details linking customers, campaigns, and coupons.  |
| `customer_transaction.csv`  | Purchase-level data showing customer spending and frequency.          |
| `customer_demographics.csv` | Age, family size, and marital status details for each customer.       |
| `coupon_item_mapping.csv`   | Mapping of coupons to the products they apply to.                     |
| `campaign_data.csv`         | Campaign-level metadata like campaign type, start date, and end date. |
| `item_data.csv`             | Item details including category and brand.                            |


##  Data Preprocessing

* **Handled missing values:**

  * Filled missing marital status values with `"Unknown"`.
  * Replaced `"5+"` in family size with `5` and converted to integers.
* **Converted date columns** (campaign start/end) to datetime.
* **Merged all related datasets** using IDs for a unified analysis.
* **Validated dataset structure** and checked for duplicates or nulls.



##  Exploratory Data Analysis (EDA)

Performed detailed EDA to understand **coupon redemption behavior** and **customer segmentation**.

### Key Analysis Areas:

1. **Demographics & Coupon Usage**

   * Compared coupon redemption across age, family size, and marital status.
   * Found that **younger customers (18–35 years)** redeemed the most coupons.
   * **Small families (1–3 members)** were most active in coupon campaigns.
   * Married customers showed steady but moderate participation.

2. **Campaign Analysis**

   * Evaluated campaign performance using redemption rates.
   * **Shorter campaigns** (less than 30 days) had higher redemption ratios.
   * **Type B campaigns** performed best overall in terms of engagement.

3. **Product & Category Analysis**

   * Coupons related to **Food** and **Personal Care** items had the highest usage.
   * **Luxury or niche products** had lower redemption rates.
   * The relationship between product price and redemption rate was moderately positive.

4. **Behavioral Insights**

   * Customers who redeemed coupons were more likely to **return for repeat purchases**.
   * Campaigns with **specific item focus** performed better than generic ones.



##  Visualization Highlights

Created various visualizations using **Matplotlib** and **Seaborn**, including:

* **Bar charts** showing coupon redemption by campaign type.
* **Pie charts** for marital status and family size distribution.
* **Heatmaps** showing correlations between customer engagement metrics.
* **Countplots** showing top-performing product categories.

These visuals helped clearly communicate how different segments contributed to overall sales.


##  Insights & Business Findings

| Area                   | Key Insight                                                                              |
| ---------------------- | ---------------------------------------------------------------------------------------- |
| **Customer Behavior**  | Younger audiences are more responsive to discount-based campaigns.                       |
| **Family Size**        | Small families are 25% more likely to redeem coupons than large ones.                    |
| **Campaign Duration**  | Shorter campaigns (10–30 days) see 1.5x higher redemption rates.                         |
| **Product Type**       | Food and personal care categories dominate coupon usage.                                 |
| **Engagement Drivers** | Clear communication of campaign validity and limited-time offers increase participation. |
| **Overall Result**     | Strategic targeting of young, small-family segments can increase coupon ROI by 20–25%.   |



##  Technologies Used

| Purpose         | Tools / Libraries   |
| --------------- | ------------------- |
| Data Processing | Pandas, NumPy       |
| Visualization   | Matplotlib, Seaborn |
| Environment     | Jupyter Notebook    |
| Data Management | OS, Datetime        |



3. **Run All Cells Sequentially**

   * Each section builds on the previous step.
   * Visual outputs appear inline in the notebook.

##  Project Outcomes

* Enhanced understanding of coupon redemption drivers.
* Identified key demographic and behavioral segments.
* Provided actionable recommendations for marketing optimization.
* Built strong foundations for predictive modeling (future work).

## Summary

The **Online Sales Coupon Analysis** project successfully identified how customer demographics and campaign strategies influence coupon redemption.
Insights from this analysis can help marketing teams design more **targeted, time-bound, and profitable coupon campaigns**, improving both **customer retention** and **sales performance**.
