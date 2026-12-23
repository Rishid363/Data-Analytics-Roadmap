# Data Cleaning and Exploratory Data Analysis

Keep an untouched raw copy. Record source, received date, row count, columns and grain (what one row represents).

## Data quality
Completeness, validity, uniqueness, consistency, accuracy and timeliness.

## Cleaning checklist
1. Inspect rows, columns, types and sample records.
2. Standardize column names and category spelling.
3. Parse dates and numeric fields safely.
4. Check missing values and duplicates.
5. Validate primary/foreign keys.
6. Check impossible values (negative quantity, invalid percentage).
7. Investigate outliers; do not delete automatically.
8. Document every transformation.

## EDA questions
What does one row represent? How are values distributed? Are there trends, seasonal patterns or group differences? Which variables appear related? Are groups under-represented? What limitations affect conclusions?

## pandas checks
```python
print(df.shape)
print(df.dtypes)
print(df.isna().sum())
print(df.duplicated().sum())
print(df.nunique())
print(df.describe(include="all"))
```

Deliver a data dictionary, cleaning log (issue/action/reason/rows affected), EDA charts and findings summary. Make the process reproducible.
