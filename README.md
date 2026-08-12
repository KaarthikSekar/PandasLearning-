# 🐼 Pandas Learning Notes

A personal reference repo documenting my journey learning **pandas** — core concepts, syntax, and practical examples using simple sample dataframes.

## 📌 About

This repo contains notes, code snippets, and practice questions covering the fundamentals of pandas for data analysis. Each topic includes explanations, runnable examples, and expected output.

## 📚 Topics Covered

### Basics
- DataFrame & Series creation
- Setting, resetting, and changing the index
- Accessing rows and columns (`loc`, `iloc`, boolean indexing)

### Columns
- Renaming columns (single, multiple, all at once)
- Changing column position / reordering
- Changing column name case (upper, lower, capitalize)
- Adding new columns and rows

### Filtering & Inspection
- `df.query()` for readable filtering
- `unique()` and `nunique()`
- Duplicate detection and removal (`duplicated()`, `drop_duplicates()`)

### Missing Data
- Detecting nulls (`isnull()`, `notnull()`)
- Dropping nulls (`dropna()`)
- Filling nulls (`fillna()`, mean/median fill, random fill)
- Forward fill (`ffill()`) and backward fill (`bfill()`)

### Grouping & Aggregation
- `groupby()` — single and multiple keys
- `agg()` with multiple functions and named aggregations
- `pd.cut()` for binning continuous values
- `apply()` with custom and lambda functions

### Reshaping Data
- `pivot_table()` — summarizing data into a grid
- `melt()` — wide to long format
- `stack()` / `unstack()` — reshaping with MultiIndex

### Combining Data
- `concat()` — stacking rows or columns
- `merge()` — SQL-style joins (`inner`, `left`, `outer`)

### Sampling
- `sample()` — random rows, fractional sampling, reproducible sampling with `random_state`



## 🧪 Sample Dataset Used

Most examples use a small employee dataframe like this:

```python
import pandas as pd

df = pd.DataFrame({
    'emp_id':   [1, 2, 3, 4, 5],
    'name':     ['Alice', 'Bob', 'Carol', 'Dan', 'Eve'],
    'dept':     ['Sales', 'Sales', 'IT', 'IT', 'HR'],
    'gender':   ['F', 'M', 'F', 'M', 'F'],
    'salary':   [50000, 55000, 60000, 58000, 45000],
    'age':      [25, 30, 28, 35, 26],
    'bonus':    [5000, 4000, 6000, 5500, 3000]
})
```



## 🛠️ Requirements

```
pandas
numpy
jupyter
```

Install with:
```bash
pip install pandas numpy jupyter
```

## 📝 Status

🚧 Work in progress — adding more topics as I learn (time series, string methods, visualization, multi-indexing, performance optimization).

---

*Maintained as a personal learning log. Feel free to fork and use for your own pandas practice.*
