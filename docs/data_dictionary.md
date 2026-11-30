# Data dictionary

All tables are Excel Tables in `excel/Weekly_Store_Report.xlsx`. Keys: `Store_Code` links stores, `SKU` links products. Weeks are ISO weeks (Monday–Sunday); Q4 2025 = weeks 40–52.

## Sales (`tblSales`) – one row per order line

| Column | Description |
|---|---|
| Order_ID | Order number; one order can have several lines |
| Order_Date | Sale date |
| Store_Code | Store |
| SKU | Product |
| Quantity | Units sold |
| Unit_Price | List price (USD) |
| Discount_Pct | Promotion discount |
| Net_Sales | Quantity × Unit_Price × (1 − Discount_Pct) |
| Promotion | Promotion name (blank if none) |
| *Helper columns* | Week number, Month, Category, Unit_Cost, Gross_Sales, Discount_Amt, Gross_Profit |

## Traffic (`tblTraffic`) – one row per store per day

| Column | Description |
|---|---|
| Date | Day |
| Store_Code | Store |
| Footfall | Visitors counted at the entrance (0 = closed) |
| Transactions | Number of orders that day |

## Targets (`tblTargets`) – one row per store per week

| Column | Description |
|---|---|
| Week_No | ISO week |
| Week_Start / Week_End | Monday / Sunday |
| Store_Code | Store |
| Sales_Target | Weekly net sales target (USD) |

## Products (`tblProducts`) and Stores (`tblStores`)

| Column | Description |
|---|---|
| SKU, Product_Name, Brand | Product identity |
| Category, Subcategory | Product hierarchy |
| Unit_Cost, List_Price | USD |
| Status | Active, New or Discontinued |
| Store_Code, Store_Name, Country | Store identity |
| Store_Format, Size_m2 | Small / Medium / Large, sales floor area |

## Stock_Weekly (`tblStockWeekly`) – one row per store × SKU × week

| Column | Description |
|---|---|
| Week_No, Week_End | ISO week and its Sunday |
| Store_Code, SKU | Keys |
| Opening_Qty, Received_Qty, Sold_Qty, Adjustment_Qty | Stock movements in the week |
| Closing_Qty | End-of-week stock (0 = out of stock) |

## Customer_Feedback (`tblFeedback`)

| Column | Description |
|---|---|
| Feedback_ID, Received_Date, Store_Code | Identity, date, store |
| Channel | In-store survey, hotline, email, review site, social |
| Feedback_Type | Complaint, Compliment or Suggestion |
| Category | Topic (staff attitude, store environment, stock availability, …) |
| Rating | 1–5 |
| Status, Resolved_Date | Follow-up |

## Key metrics

| Metric | Formula |
|---|---|
| Conversion | Transactions ÷ Footfall |
| ATV | Net sales ÷ Transactions |
| UPT | Units ÷ Transactions |
| Gross margin % | (Net sales − Units × Unit cost) ÷ Net sales |
| WoW % | This week ÷ last week − 1 |
| QTD % to target | Net sales from week 40 to selected week ÷ target for the same weeks |
