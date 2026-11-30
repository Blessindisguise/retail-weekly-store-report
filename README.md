# Weekly Store Performance Report – Excel

A weekly sales dashboard that a retail Operations team can update in about 15 minutes, plus an insight report on Black Friday week.

Built in Excel only: formulas, PivotTables, PivotCharts and conditional formatting.

![Weekly dashboard, week 48](images/dashboard_week48.png)

---

## Business question

Store managers and the Operations team need one page each week that answers:

1. **How did each store do against target** this week and so far this quarter?
2. **Why** did sales move: more or fewer customers (footfall), fewer of them buying (conversion), or smaller baskets (ATV)?
3. **Which categories and products** drove the change?

## Data

Simulated Q4 2025 data (29 Sep – 28 Dec 2025) for an electronics retail chain: **5 stores, 62 SKUs, 8 categories**. Store and product master data come from the public *Global Electronics Retailer* dataset; transactions, footfall, targets, stock and customer feedback are simulated. Currency: USD.

| Table | Rows | Content |
|---|---|---|
| Sales | 8,120 | Order lines: date, store, SKU, quantity, price, discount, net sales, promotion |
| Traffic | 455 | Daily footfall and transactions per store |
| Targets | 65 | Weekly sales target per store |
| Products / Stores | 62 / 5 | Master data: category, unit cost, list price / country, format, size |
| Stock_Weekly | 3,539 | End-of-week stock per store × SKU |
| Customer_Feedback | 143 | Complaints, compliments and suggestions |

Full column list: [docs/data_dictionary.md](docs/data_dictionary.md).

## What's in the workbook

| Sheet | What it does |
|---|---|
| **Dashboard** | One-page weekly report. Pick a week in cell **C3** and every number, ranking and chart updates. |
| **Calc** | All calculations behind the dashboard (SUMIFS by store, category and week; QTD; weekly trend; category × week table for sparklines). |
| **W48_analysis** | PivotTables and PivotCharts used as evidence for the Black Friday report. |
| Data sheets | Sales, Traffic, Targets, Products, Stores, Stock_On_Hand, Stock_Weekly, Customer_Feedback, Promo_Checks. All are Excel Tables (`tblSales`, `tblTraffic`, …), so formulas extend automatically when new rows are pasted. |

**Dashboard contents**

- 6 KPI cards: Net sales, % to target (+ QTD), Footfall, Conversion, ATV, Gross margin, each with a week-over-week change
- Store ranking table: sales vs target, WoW, footfall, conversion, ATV, QTD %, with conditional formatting (below 95% of target in red, conversion below chain average highlighted)
- % to Target by Store chart
- Top 10 SKUs of the week with WoW change in the label
- Category performance table with data bars and icon-set arrows

## Excel skills used

- **Formulas:** SUMIFS, COUNTIFS, XLOOKUP, INDEX/MATCH, RANK.EQ (with tie-break), ISOWEEKNUM, IFERROR, MINIFS/MAXIFS
- **Structured references** on Excel Tables, mixed references (`$A5`, `B$4`) for 2-D tables
- **PivotTables:** calculated field (Conversion = Transactions ÷ Footfall), item grouping (weeks 44–47 as "Normal"), report filters, Show Values As
- **PivotCharts** and regular charts: combo chart with secondary axis, bar charts, line charts
- **Conditional formatting:** highlight rules, formula-based rules, data bars, icon sets, colour scales; custom number formats (▲/▼ with colours, `$#,##0,"K"`)
- **Data validation** (week selector), sparklines
- Correct totals: ratios on total rows are recomputed from totals, never averaged

## Key findings – Black Friday week (W48, 24–30 Nov 2025)

Full report: [report/Weekly_Insight_Report_W48.pdf](report/Weekly_Insight_Report_W48.pdf)

1. **Sales rose 38% week over week to $235.7K, but reached only 69.6% of target.** The target was almost double a normal week and assumed conversion would hold.
2. **Twice as many customers came in, but fewer bought.** Footfall +103%, conversion down 3.1 pp. The drop came from three stores (Berlin −5.5 pp, Wyoming −5.0 pp, Belfast −4.4 pp) and was worst on Black Friday itself (4.5× normal traffic, 19.3% conversion). Complaints nearly tripled (16 vs ~5.6 a week).
3. **The 20% discount cut gross margin from 57.3% to 46.6%.** Gross profit grew only 12%.
4. **Cell phones grew least (+17%).** A best-selling phone was out of stock in 4 of 5 stores.

| Conversion by store: normal vs W48 | Daily footfall and conversion, W48 |
|---|---|
| ![Conversion by store](images/conversion_by_store_w48.png) | ![Daily footfall and conversion](images/daily_footfall_conversion_w48.png) |

**Recommended actions:** extra staff and tills for peak days, pre-build stock on top SKUs (especially phones), set event targets from expected footfall × realistic conversion, review category-level discounts.

## How to update it each week

1. Paste the new week's rows at the bottom of the Sales and Traffic tables (helper columns fill automatically).
2. **Data → Refresh All** (for the PivotTables).
3. Pick the new week in **Dashboard!C3**.
4. Read the dashboard, write 3–4 lines of comments, export to PDF.

## Repository structure

```
├── excel/Weekly_Store_Report.xlsx         workbook: dashboard, calculations, pivots, data
├── report/Weekly_Insight_Report_W48.pdf   Black Friday insight report (also .docx)
├── images/                                screenshots used in this README and the report
└── docs/data_dictionary.md                tables and columns
```

> Note: the data is simulated for portfolio purposes; it does not describe a real company.
