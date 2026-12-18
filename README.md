# RetailPulse 360 – Retail Sales & Inventory Management Intelligence

An end-to-end retail Business Intelligence and MIS reporting project. It turns a raw 350-row retail dataset into validated data, structured Excel MIS reports, reconciled procurement metrics and interactive Power BI dashboards.

**Tools:** Microsoft Excel · Power Query · Microsoft Power BI (DAX)

---

## Business Problem

- Retail sales performance needs consistent monitoring against targets.
- Procurement teams need to track ordered, received and invoiced quantities.
- Inventory availability and reorder requirements need monitoring.
- Inconsistencies between purchase orders (PO), goods receipt notes (GRN) and invoices affect reporting accuracy.
- Decision-makers need consolidated reporting instead of manual comparisons.

## Project Goals

1. Develop structured Sales and Inventory MIS reports.
2. Validate and reconcile operational data.
3. Measure sales and procurement performance.
4. Identify business gaps and opportunities.
5. Build interactive Power BI dashboards for decision-making.

## Dataset

A synthetic 350-row retail dataset with 17 columns:

`Date, Month, Region, City, Supplier, Category, Product, PO_No, PO_Qty, GRN_Qty, Invoice_Qty, Sales_Qty, Target_Qty, Unit_Cost, Unit_Price, Stock_On_Hand, Reorder_Level`

## Workflow

Raw Data → Data Validation → Power Query → MIS Report Preparation → Analysis → Reconciliation → Power BI Dashboards

## Excel MIS Reporting & Analysis

- Data validation: row counts, duplicate PO numbers, blank cells, numeric checks on all quantity fields, unique value checks.
- Six Sales MIS views: product, region, supplier, category, month and city.
- Six Inventory MIS views.
- Formulas used: XLOOKUP/VLOOKUP, SUMIFS, SUMIF, IFERROR, RANK.EQ, UNIQUE, FILTER, SORTBY.
- Dynamic report views built with dropdown selections and multi-criteria formulas.
- Actual vs target analysis: achievement %, variance and ranking.
- PO, GRN and Invoice quantity reconciliation.

Excel was used for validation, structured MIS reporting and analysis. It was not used to build a separate dashboard.

## Reconciliation Results (dataset level)

| Metric | Value |
|---|---|
| PO Quantity | 35,324 |
| GRN Quantity | 34,092 |
| Invoice Quantity | 33,761 |
| Sales Quantity | 16,401 |
| Target Quantity | 16,999 |
| Sales Value | ₹18,72,44,496.80 |
| PO − GRN | 1,232 units |
| GRN − Invoice | 331 units |
| Sales − Target | −598 units |
| Sales Achievement | 96.48% |
| GRN Achievement (GRN ÷ PO) | 96.51% |

> This is a quantity-level reconciliation. It is not a complete financial three-way match, because price, tax and invoice amounts are not matched.

## Power BI Dashboards

### 1. Sales Performance Dashboard (completed)

![Sales Performance Dashboard](screenshots/sales-performance-dashboard.png)

- **KPI cards:** Total Sales Value, Total Sales Qty, Sales Variance, YTD Sales, Achievement %
- **Visuals:** Top 5 cities and products by sales value, monthly sales value vs achievement %, monthly sales qty vs target qty, region-wise sales value, category matrix (Sales Qty, Target Qty, MTD Sales)
- **Slicers:** Month, Region, Category, Product (with Edit Interactions configured)

### 2. Inventory & Procurement Dashboard (in progress)

![Inventory and Procurement Dashboard (draft)](screenshots/inventory-procurement-dashboard.png)

- **Planned KPIs:** Inventory Value (Stock On Hand × Unit Cost), Inventory Sales Value (Stock On Hand × Unit Price), GRN Value, GRN Achievement %, Invoice Value
- **Planned visuals:** PO vs GRN, GRN vs Invoice, supplier-wise GRN value, product-wise stock, category-wise inventory value, reorder monitoring
- **Planned slicers:** Month, Region, Supplier, Category, Product
- **Status note:** inventory values are provisional. Stock On Hand and Reorder Level must be checked at the correct data grain to avoid double-counting before they are treated as validated.

## Key DAX Measures

```DAX
Total Sales Qty = SUM(Raw_Data[Sales_Qty])
Total Target Qty = SUM(Raw_Data[Target_Qty])
Sales Variance = [Total Sales Qty] - [Total Target Qty]
Achievement % = DIVIDE([Total Sales Qty], [Total Target Qty], 0)
Total Sales Value = SUMX(Raw_Data, Raw_Data[Sales_Qty] * Raw_Data[Unit_Price])
Average Unit Price = DIVIDE([Total Sales Value], [Total Sales Qty], 0)
MTD Sales = TOTALMTD([Total Sales Value], 'Date Calender'[Date])
YTD Sales = TOTALYTD([Total Sales Value], 'Date Calender'[Date])
```

## Limitations

- The dataset has no expected or actual delivery dates, so on-time delivery is not calculated.
- It has no budgeted cost, so purchase-cost variance is not calculated.
- It has no stock receipt date, so stock ageing is not calculated.
- It has no profit or discount fields, so those KPIs are not included.

## Skills Demonstrated

Advanced Excel · Power Query · Power BI · DAX · Data Modelling · Data Validation · Data Reconciliation · MIS Reporting · Business Analysis

## Next Steps

- Complete and validate the Inventory & Procurement dashboard.
- Sort month labels chronologically and finalise formatting.
- Validate dashboard totals against the Excel MIS reference totals.

## Author

**Hanraj Hari Krishna** – Data Analyst | MIS Analyst | BI Analyst (5.3 years)
Hyderabad, India
📧 hanrajharikrishna@gmail.com
🔗 [LinkedIn](https://linkedin.com/in/hari-krishna-178397145) · [GitHub](https://github.com/harikrishna-analytics)
