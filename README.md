# Part 1: Business Data Cleaning, Validation & Excel Reporting

## Problem Summary 

This project focuses on cleaning and validating a retail sales dataset exported from multiple business systems. The raw data contained missing values, duplicate records, inconsistent text formatting, date issues, discount errors and calculation mismatches. The goal was to prepare a clean and reliable dataset for business analysis and reporting.

---

## Dataset Description

The dataset contains order-level retail transaction data, including - 

- Order Details
- Customer Information
- Product Categories
- Region and Location Data
- Shipping Information
- Payment Status
- Order Status
- Sales, Cost, Discount and Profit Data

Two files were maintained -

- raw_orders.xlsx (original dataset)
- cleaned_orders.xlsx (cleaned dataset)

---

## Tools Used

- Microsoft Excel
- Excel Formulas
- Pivot Tables
- Conditional Formatting
- Data Validation

---

## Cleaning Steps Performed

### Text Cleaning
- Removed extra spaces and unwanted characters.
- Standardized text formatting and capitalization.
- Corrected inconsistent category names.

### Date Validation
- Standardized date formats.
- Identified missing, valid and invalid dates in the order_date _status and ship_date_status. 
- Flagged ship dates earlier than order dates as invalid shipping record. 

### Missing Value Handling
- Filled missing Region values with "Unknown".
- Filled missing Ship Mode values with "Unknown".
- Treated eligible missing Discount values as 0.

### Duplicate Handling
- Identified and removed exact duplicate records.
- Flagged duplicate Order IDs with conflicting information as review required. 

### Calculated Columns Added
- cleaned_discount
- calculated_sales
- calculated_profit
- profit_margin
- shipping_delay_days
- order_month
- order_year
- data_quality_flag

---

## Business Rules Applied

|         Business Rules       |                Action Taken               |
|------------------------------|-------------------------------------------|
| Missing Region               |   Unknown                                 |
| Missing Ship Mode            |   Unknown                                 |
| Missing Discount             |   0 when valid                            |
| Negative Discount            |   Invalid                                 |
| Discount Above Allowed Range |   Invalid                                 |
| Ship Date Before Order Date  |   Invalid Shipping Record                 |
| Cancelled Orders             |   Excluded from completed sales analysis  |
| Failed Payments              |   Excluded from completed sales analysis  |
| Refunded Orders              |   Reported separately                     | 

---

## Summary of Data Quality Issues Found

- Missing values
- Duplicate records
- Duplicate Order IDs
- Invalid discounts
- Shipping inconsistencies
- Sales calculation mismatches, created sales_validation column 
- Profit calculation mismatches, created profit_validation column.
- Order status issues

Detailed findings are available in data_quality_report.xlsx.

--

## Summary of Pivot Reports

1. Sales and Profit by Region
2. Sales and Profit by Category and Sub-Category
3. Order Count by Ship Mode
4. Profit Margin by Customer Segment
5. Refunded, Cancelled and Failed Orders by Region
6. Monthly Sales Trend

---

## Key Business Insights

- Identified top-performing regions by sales and profit. 
- Evaluated the most profitable product categories.
- Analyzed customer segment profitability.
- Compared shipping method usage.
- Reviewed refunded and cancelled order patterns.
- Observed monthly sales trends.

---

## Assumptions and Limitations

### Assumptions
- Missing Region and Ship Mode values were replaced with "Unknown".
- Missing Discount values were treated as 0 when appropriate.
- Conflicting duplicate Order IDs were flagged for review.

### Limitations
- Some records require manual business verification.
- Source-system corrections were unavailable.
- Results depend on the quality of the original dataset.

---

## Screenshots Included

- raw_data_preview.png
- cleaned_data_preview.png
- pivot_summary_1.png
- pivot_summary_2.png
- pivot_summary_3.png
- pivot_summary_4.png
- pivot_summary_5.png
- pivot_summary_6.png

---

## Important 

The dataset was successfully cleaned, validated and transformed into an analysis-ready format. The final reports provide reliable business insights and support better decision-making.