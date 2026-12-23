# NumPy and pandas

## NumPy
NumPy provides efficient arrays and vectorized calculations.
```python
import numpy as np
values = np.array([10, 20, 30, 40])
print(values.mean())
print(values * 1.10)
```
Learn array shape, dtype, indexing, slicing, boolean masks, aggregation and broadcasting.

## pandas
A Series is one-dimensional; a DataFrame is a labelled table.
```python
import pandas as pd
df = pd.read_csv("orders.csv")
print(df.head())
print(df.shape)
print(df.info())
print(df.describe(include="all"))
```

## Transform and summarize
```python
df["revenue"] = df["quantity"] * df["unit_price"]
by_region = df.groupby("region", as_index=False)["revenue"].sum()
joined = orders.merge(customers, on="customer_id", how="left")
```

Missing values and duplicates:
```python
df.isna().sum()
df.duplicated().sum()
df = df.drop_duplicates()
```
Do not fill missing values with zero unless zero is meaningful.

Dates and export:
```python
df["order_date"] = pd.to_datetime(df["order_date"], errors="coerce")
df["month"] = df["order_date"].dt.to_period("M").astype(str)
df.to_csv("cleaned_orders.csv", index=False)
```

Practice loading, inspecting, cleaning, deriving revenue, grouping by month/region, merging product details and exporting. Guide: https://pandas.pydata.org/docs/getting_started/index.html
