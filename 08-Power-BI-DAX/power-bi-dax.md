# Power BI, Data Modelling and DAX

Workflow: connect data → transform in Power Query → model relationships → define measures → build reports → validate → publish/maintain.

## Power Query
Set data types, rename columns, remove errors, split/merge columns, replace values, group, merge and append queries. Applied steps repeat on refresh.

## Data model
Prefer a star schema: fact tables store events/measures (sales); dimensions describe Date, Product, Customer and Region. Connect dimension keys to fact foreign keys, usually one-to-many. Use a proper Date table for time intelligence.

## DAX measures
```dax
Total Sales = SUM(Sales[SalesAmount])
Total Units = SUM(Sales[Quantity])
Total Orders = DISTINCTCOUNT(Sales[OrderID])
Average Order Value = DIVIDE([Total Sales], [Total Orders])
```

A measure is evaluated in filter context. A calculated column is computed row by row and stored. DIVIDE safely handles zero denominators.

Slicers and visual/page/report filters affect measures. CALCULATE changes filter context. Later learn SUMX, COUNTROWS, FILTER, ALL, RELATED and time intelligence.

## Report design
Page 1: executive overview/KPIs. Page 2: product/category/customer analysis. Page 3: time, region and operational detail. Use clear titles, consistent spacing, restrained colors and useful slicers.

Reconcile totals with SQL/Excel and test filters, relationships, blanks and date ranges. Microsoft Learn: https://learn.microsoft.com/en-us/training/paths/prepare-visualize-data-power-bi/
