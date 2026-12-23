# Excel for Data Analysts

Excel helps inspect, clean, summarize and report data. Learn workbooks, worksheets, Tables, cell references, sorting/filtering, freeze panes, data validation and conditional formatting.

## Essential formulas
| Purpose | Example |
|---|---|
| Sum | `=SUM(E2:E100)` |
| Average | `=AVERAGE(E2:E100)` |
| Count numbers / non-empty | `=COUNT(A2:A100)` / `=COUNTA(A2:A100)` |
| Condition | `=IF(E2>=5000,"High","Low")` |
| Lookup | `=XLOOKUP(H2,A2:A100,C2:C100,"Not found")` |
| Legacy lookup | `=VLOOKUP(H2,A2:C100,3,FALSE)` |
| Error handling | `=IFERROR(A2/B2,0)` |
| Clean spaces | `=TRIM(B2)` |
| Conditional total | `=SUMIFS(E:E,B:B,H2)` |
| Conditional count | `=COUNTIFS(B:B,H2)` |

Use absolute references like `$A$2` when a reference must not move during copying.

## PivotTables
Convert source to a Table → Insert PivotTable → put categories in Rows, dates in Columns, metrics in Values → verify Sum/Count/Average → add slicers → refresh after changes.

## Charts
Line = time trend; bar = category comparison; scatter = relationship; histogram = distribution. Label axes and units.

## Practice
For an orders table, calculate sales (quantity × unit price), total sales, order count, sales by region, product lookup and monthly trend. Investigate duplicates, blanks, negative quantities and totals that fail to reconcile.
