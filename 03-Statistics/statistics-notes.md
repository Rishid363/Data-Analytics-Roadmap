# Statistics for Data Analytics

## Descriptive statistics
- Mean: sum divided by count; sensitive to extreme values.
- Median: middle sorted value; often robust to outliers.
- Mode: most frequent value.
- Range: maximum minus minimum.
- Variance: average squared deviation from mean.
- Standard deviation: square root of variance, in original units.
- Quartiles and percentiles describe positions; IQR = Q3 - Q1.

A common potential-outlier flag is below Q1 - 1.5×IQR or above Q3 + 1.5×IQR. Investigate rather than automatically deleting.

## Probability and sampling
Probability ranges from 0 to 1. A sample is part of a population. Random sampling can reduce selection bias; a large biased sample remains biased.

## Relationships
Correlation describes association, not causation. Confounders may explain an apparent relationship. Use scatter plots for numeric relationships.

## Hypothesis testing
H0 is the baseline claim; H1 is the competing claim. A p-value describes how surprising the observed (or more extreme) data would be if H0 were true. It is not the probability H0 is true. Statistical significance is not automatically business importance.

## Practice
For delivery times, report median/IQR and mean/standard deviation, plot a histogram, investigate outliers and explain limitations.
