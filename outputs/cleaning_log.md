# Data Cleaning Log

## Project Overview

This document records all data cleaning, validation and transformation activities performed on the retail order dataset. The objective was to prepare a clean, consistent and analysis-ready dataset for business reporting and decision-making.

---

## 1. Issues Identified

The following data quality issues were identified during the assessment of the raw dataset -

### Missing Values
- Region: 26 missing values found
- Ship Mode: 22 missing values found
- Discount: 18 missing values found
- Order Date: 0 missing and invalid values found
- Ship Date: 0 missing and invalid values found

### Text Formatting Issues
- Leading and trailing spaces
- Multiple spaces between words
- Inconsistent capitalization
- Inconsistent category and sub-category naming conventions

### Date Issues
- Invalid date formats: Set accurate date format
- Ship dates occurring before order dates: Set as invalid shipping record, total 91 values found

### Duplicate Issues
- Exact duplicate records: Total 20 duplicates values found
- Duplicate Order IDs with conflicting information: Total 12 Order IDs found

### Discount Issues
- Negative discount values: Total 15 values found
- Discount values exceeding the allowed range: 0 values found
- Missing discount values: Total 18 blank values found

### Business Rule Violations
- Failed payment transactions: Total 69 values found
- Cancelled orders: Total 145 values found
- Refunded orders requiring separate reporting
- Invalid shipping records: Total 91 values found

### Calculation Issues
- Invalid Sales validation: Actual sales values vs calculated sales values difference
- Invalid Profit validation: Actual profit values vs calculated profit values difference

---

## 2. Cleaning Actions Performed

### Text Standardization
- Applied TRIM function to remove leading and trailing spaces.
- Applied CLEAN function to remove non-printable characters.
- Standardized text capitalization using PROPER formatting.
- Corrected inconsistent category and sub-category labels.
- Removed unwanted special characters where applicable.

### Date Standardization
- Converted all valid dates into a consistent format.
- Validated Order Date and Ship Date fields.
- Check missing and invalid date but no record found.
- Identified and flagged records where Ship Date was earlier than Order Date.

### Missing Value Treatment
- Replaced missing Region values with "Unknown".
- Replaced missing Ship Mode values with "Unknown".
- Replaced missing Discount values with 0 when other sales-related fields were valid.

### Duplicate Handling
- Identified exact duplicate rows.
- Removed confirmed exact duplicate records.
- Flagged duplicate Order IDs with conflicting information for manual review.

### Validation Checks
- Validated discount values against business rules.
- Validated date relationships.
- Verified sales and profit calculations.
- Created data quality flag indicators.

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

## 3. Business Rules Applied

|           Business Rule             |           Action Taken                    |
|-------------------------------------|-------------------------------------------|
|  Missing Region                     |    Filled with "Unknown"                  |
|  Missing Ship Mode                  |    Filled with "Unknown"                  |
|  Missing Discount                   |    Treated as 0 when applicable           |
|  Negative Discount                  |    Flagged as Invalid                     |
|  Discount Above Allowed Range       |    Flagged as Invalid                     |
|  Ship Date Before Order Date        |    Flagged as Invalid Shipping Record     |
|  Failed Payments                    |    Excluded from completed sales analysis |
|  Cancelled Orders                   |    Excluded from completed sales analysis |
|  Refunded Orders                    |    Included in separate summary reporting |
|  Duplicate Order IDs with Conflicts |    Flagged for manual review              |

---

## 4. Assumptions Made

1. Discount values should remain within the accepted business range.
2. Missing Region values were treated as Unknown due to insufficient information.
3. Missing Ship Mode values were treated as Unknown due to insufficient information.
4. Missing discounts were assumed to be 0 only when supporting sales information was available.
5. Duplicate Order IDs with conflicting information were not removed automatically.
6. Sales and profit calculation differences beyond acceptable tolerance were considered Invalid.
7. Refunded orders remain valid records but require separate business reporting.

---

## 5. Records Removed

|          Description            | Count |
|---------------------------------|-------|
| Exact Duplicate Records Removed |  20   |

---

## 6. Records Flagged

|             Description                 | Count |
|-----------------------------------------|-------|
| Duplicate Order IDs for Review Required |  24   |
| Invalid Discount Records                |  15   |
| Invalid Shipping Records                |  91   |
| Invalid Sales Validation                |  64   |
| Invalid Profit Validation               |  64   |
| Total Flagged Records                   |  208  |

---

## 7. Limitations

1. Some conflicting duplicate Order IDs require manual business review.
2. Missing source-system information limits validation accuracy.
3. Business-specific discount thresholds were assumed based on available data.
4. Historical corrections from source systems were not available for verification.
5. Data quality findings are dependent on the completeness and accuracy of the original dataset.

---

## Conclusion

The dataset was cleaned, standardized, validated and enhanced with calculated fields to create an analysis-ready version suitable for business reporting, dashboard creation and decision-making.
