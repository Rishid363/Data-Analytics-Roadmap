# Python for Data Analysts

Learn variables, strings, numbers, booleans, lists, tuples, sets, dictionaries, conditions, loops, functions, modules and exceptions.

## Example
```python
sales = [1200, 1800, 900, 2500]
total = sum(sales)
average = total / len(sales)
print(total, average)
```

## Conditions and loops
```python
for amount in sales:
    if amount >= 1500:
        print("High sale:", amount)
```

## Functions
Parameters receive inputs; return sends a result back.
```python
def calculate_revenue(quantity, price):
    return quantity * price

print(calculate_revenue(3, 250))
```

Useful built-ins: len, sum, min, max, sorted, range, enumerate, zip and type.

## Read a CSV
```python
import csv
with open("orders.csv", newline="", encoding="utf-8") as file:
    rows = list(csv.DictReader(file))
print(len(rows))
```

Use try/except for expected errors and useful messages. Analyst workflow: read → inspect → validate/clean → summarize → visualize → communicate.

Practice functions for revenue, discounts and average order value; then practise lists, dictionaries, comprehensions and file handling before pandas.
