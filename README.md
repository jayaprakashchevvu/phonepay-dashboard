# PhonePe Recharge Transactions Dashboard (Power BI)

## Project Overview
This project focuses on analyzing PhonePe recharge transaction data using Power BI.
The objective is to understand transaction trends, success and failure patterns,
top-performing services, and user-driven insights through interactive dashboards.

The dashboard is designed to support business decision-making by providing
clear KPIs, trend analysis, and dynamic Top-N filtering based on user selection.

---

## Tools & Technologies
- Power BI Desktop
- Power Query (Data Cleaning & Transformation)
- DAX (Measures & Calculations)
- GitHub (Project Hosting)

---

## Dataset Description
The dataset contains recharge transaction-level data with the following key fields:
- Transaction_ID
- User_ID
- Date
- Amount
- Payment_Status (Success / Failed)
- Recharge_Type
- Failure Reason

---

## Data Cleaning (Power Query)
Data preparation was performed using Power Query:
- Removed unnecessary and unused columns
- Fixed data types (Date, Numeric, Text)
- Removed null and invalid values
- Filtered inconsistent records
- Optimized columns to reduce file size

No SQL was used, as the dataset size was manageable within Power BI.

---

## Data Modeling
- Single fact table design (`Recharge_Bills`)
- Optimized for performance by avoiding unnecessary calculated columns
- Measures were used instead of stored calculations wherever possible

---

## DAX Measures Used
Key DAX concepts applied in this project:
- `SUM`
- `DISTINCTCOUNT`
- `CALCULATE`
- `FILTER`
- `RANKX`
- `SELECTEDVALUE`

### Sample Measures
```DAX
Total Amount = SUM(Recharge_Bills[Amount])

Success Transactions =
CALCULATE(
    DISTINCTCOUNT(Recharge_Bills[Transaction_ID]),
    Recharge_Bills[Payment_Status] = "Success"
)

Failed Transactions =
CALCULATE(
    DISTINCTCOUNT(Recharge_Bills[Transaction_ID]),
    Recharge_Bills[Payment_Status] = "Failed"
)
