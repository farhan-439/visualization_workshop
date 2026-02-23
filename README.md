# Walmart Sales — Data Visualization Workshop

Real retail data. Real holiday trends. Real insights.

## Overview

A hands-on Python data visualization workshop using Walmart's weekly store sales data from 2010–2012. You'll work through the full analyst workflow — loading, cleaning, and visualizing real retail data — and answer four questions that Walmart's own data teams care about.

**Stack:** NumPy · Pandas · Matplotlib
**Time:** ~1 hour

## Questions We Answer

- Does Thanksgiving or Christmas drive more Walmart sales?
- Does the Super Bowl actually move the needle?
- Which stores are Walmart's biggest earners?
- Does cold weather push people to shop more?

## Dataset

| Column | Description |
|---|---|
| `Store` | Store number |
| `Date` | Week start date |
| `Weekly_Sales` | Total sales for the week (in dollars) |
| `Holiday_Flag` | 1 = holiday week, 0 = regular week |
| `Temperature` | Average temperature near the store (°F) |
| `Fuel_Price` | Local gas price (dollars per gallon) |
| `CPI` | Consumer Price Index (measure of inflation) |
| `Unemployment` | Local unemployment rate (%) |

**Holiday weeks tracked:** Super Bowl (Feb), Labor Day (Sep), Thanksgiving (Nov), Christmas (Dec) — across 2010, 2011, and 2012.

## Files

```
├── DataViz_Workshop_Colab.ipynb   # Main workshop notebook
├── Walmart.csv                    # Walmart sales dataset
└── superstore_workshop_data.csv   # Supplementary dataset
```

## Notebook Flow

The notebook is structured so the data reveals itself — nothing is told upfront.

1. **Setup** — imports and chart style
2. **Load** — read the CSV, print row count and column headers
3. **Null removal** — `dropna()` to clean missing values (best practice even on clean data)
4. **Discovery** — `if` statements loop through every column and classify it by type, revealing unique values, ranges, and flags from the data itself
5. **Column guide** — definitions for what each column means, shown *after* you've seen the data
6. **Inspect** — `df.info()` and `df.describe()`
7. **Clean** — parse dates, label holiday weeks by name
8. **NumPy stats** — quick summary numbers
9. **Four charts** — see below
10. **Exercises** — open-ended extensions

## Getting Started

1. Open `DataViz_Workshop_Colab.ipynb` in [Google Colab](https://colab.research.google.com/) or Jupyter
2. Upload `Walmart.csv` (or place it in the same directory as the notebook)
3. Run each cell in order

## What You'll Build

### Chart A — Sales Over Time
Total weekly sales across all stores, with holiday weeks marked. The seasonal spikes become immediately visible.

### Chart B — Holiday Impact Comparison
A ranked bar chart comparing average store sales during each holiday vs a regular week, with percentage lift labels.

### Chart C — Top Performing Stores
The top 10 stores by average weekly sales, revealing that the best store can outsell the worst by 5–10x.

### Chart D — Temperature vs Sales
A scatter plot of temperature against weekly sales, with holiday weeks highlighted in color and a trend line fitted using NumPy.

## Key Takeaways

| Chart | Insight |
|---|---|
| Timeline | Thanksgiving and Christmas cause visible spikes; the pattern repeats every year |
| Holiday comparison | Thanksgiving typically beats Christmas week; Super Bowl effect is smaller than expected |
| Store rankings | Location matters enormously — top stores far outperform the bottom |
| Temperature vs sales | Mild negative relationship — colder weeks trend slightly higher in sales |

## Exercises

After completing the main charts, try one of these extensions:

- **Option 1:** Plot weekly sales for a single store over time
- **Option 2:** Plot average fuel price by year
- **Option 3:** Scatter plot unemployment vs weekly sales
- **Option 4:** Compare Thanksgiving sales across the top 5 stores
- **Challenge:** Annotate a specific outlier or peak on any chart

## What to Learn Next

- `seaborn` — statistical charts (box plots, heatmaps) in fewer lines
- `plotly` — interactive charts with hover and zoom
- `scikit-learn` — build a model to predict next week's sales
