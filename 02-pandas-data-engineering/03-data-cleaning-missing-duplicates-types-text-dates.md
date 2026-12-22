# File 03: Data Cleaning (Missing Values, Duplicates, Types, Text, Dates)

**Phase 2, File 03** · Practice notebook: `03-data-cleaning-missing-duplicates-types-text-dates.ipynb`
Needs: File 01 (Series, DataFrame) and File 02 (filters, new columns).
Next: File 04 reads the `orders_clean.csv` that you save at the end of this file.

> All outputs below were run on **Pandas 3.0.5**. Text columns show dtype `str` (older Pandas shows `object`). Everything else is the same.

---

## 0. The Big Picture

Real data is dirty. Before you can group, merge or plot it, you fix five things:

1. **Missing values** (blank cells)
2. **Duplicate rows**
3. **Wrong data types** (numbers stored as text)
4. **Messy text** (extra spaces, mixed capitals)
5. **Dates stored as text**

**The one rule from File 02 still applies here:** almost every cleaning method **returns a NEW object**. If you do not assign the result back, nothing is cleaned. Most of your mistakes in this file came from this one rule.

```
x.method()          # computes, shows a result, throws it away
x = x.method()      # keeps the result
```

We use one small table for most examples (the same one as your quiz):

```python
import pandas as pd
import numpy as np

stock = pd.DataFrame({
    "item":  [" pen", "Book", "pen ", "Bag", None],
    "price": ["10", "50", "abc", "400", None],
    "qty":   [5, None, 2, 3, 4],
    "added": ["2024-02-01", "2024-02-15", "bad", "2024-03-10", "2024-03-11"],
})
print(stock)
#    item price  qty       added
# 0   pen    10  5.0  2024-02-01
# 1  Book    50  NaN  2024-02-15
# 2  pen    abc  2.0         bad
# 3   Bag   400  3.0  2024-03-10
# 4   NaN   NaN  4.0  2024-03-11
```

---

## 1. Missing Values

### 1.1 What "missing" looks like

| Name | Where it appears | Example |
|---|---|---|
| `NaN` | Missing number (or missing text in older versions) | `np.nan` |
| `None` | Python's "nothing"; Pandas turns it into `NaN` | `None` |
| `NaT` | Missing date or time ("Not a Time") | `pd.NaT` |
| `<NA>` | Missing value in the new nullable types (`Int64`, `string`) | `pd.NA` |

**Important points**
- `NaN` is **not equal to itself**: `np.nan == np.nan` gives `False`. So you can never find missing values with `== np.nan`. Use `isna()`.
- Pandas ignores `NaN` in `sum`, `mean`, `median`, `count`.
- **A column of whole numbers that has a missing value becomes `float64`**, because plain `int64` cannot hold `NaN`. This is why `qty` shows `5.0`, not `5`. The numbers were never "changed from int to float" by `fillna`: `qty` was already float the moment the table was built.

```python
print(pd.Series([5, None, 2]).dtype, pd.Series([5, 2]).dtype)   # float64 int64
print(np.nan == np.nan, pd.isna(np.nan), pd.isna(None), pd.isna(pd.NaT))
# False True True True
```

> **Interview:** "Why does a column turn float when it has a missing value?" Because the integer type has no way to store NaN. The fix is the nullable type `Int64` (section 3.4).

### 1.2 Finding missing values

**Syntax**
```
df.isna()           # True/False table, same shape as df
df.notna()          # the opposite
df.isna().sum()     # count of missing, PER COLUMN
df.isna().mean()    # share of missing, PER COLUMN (0 to 1)
df.info()           # shows "non-null" count for each column
```

```python
print(stock.isna())
#     item  price    qty  added
# 0  False  False  False  False
# 1  False  False   True  False
# 2  False  False  False  False
# 3  False  False  False  False
# 4   True   True  False  False

print(stock.isna().sum())
# item     1
# price    1
# qty      1
# added    0
# dtype: int64

print(stock.isna().sum().sum())      # 3  (the total, one number)
print(stock.isna().mean().round(2))  # item 0.2, price 0.2, qty 0.2, added 0.0
```

**Your quiz answer was `3`.** That is the *total*, which needs `.sum().sum()`. `isna().sum()` gives **one number per column**, so the answer is a small table: `item 1, price 1, qty 1, added 0`. Read the chain left to right:
`isna()` → table of True/False → `.sum()` adds each **column** (True counts as 1) → one number per column → another `.sum()` adds those into one total.

Other quick checks:
```python
stock.info()
#  #   Column  Non-Null Count  Dtype
#  0   item    4 non-null      str
#  1   price   4 non-null      str
#  2   qty     4 non-null      float64
#  3   added   5 non-null      str
# (info() prints directly and returns None, so never write print(df.info()))

print(stock["item"].value_counts(dropna=False))   # dropna=False also counts the NaN
#  pen    1
# Book    1
# pen     1      <- "pen " with a trailing space is a different string
# Bag     1
# NaN     1

print(stock.isna().any())    # item True, price True, qty True, added False
```

### 1.3 Filling missing values: `fillna`

**Syntax**
```
s.fillna(value)                     # one value for the whole Series
df.fillna({"col1": v1, "col2": v2}) # a different value per column
s.ffill()    # fill from the value ABOVE (forward fill)
s.bfill()    # fill from the value BELOW (backward fill)
```

```python
med = stock["qty"].median()
print(med)                                        # 3.5   (NaN is ignored: median of 5, 2, 3, 4)
print(stock["qty"].fillna(med).tolist())          # [5.0, 3.5, 2.0, 3.0, 4.0]

print(stock.fillna({"qty": 0, "item": "Unknown"}))
#       item price  qty       added
# 0      pen    10  5.0  2024-02-01
# 1     Book    50  0.0  2024-02-15
# 2      pen    abc  2.0         bad
# 3      Bag   400  3.0  2024-03-10
# 4  Unknown   NaN  4.0  2024-03-11

print(stock["qty"].ffill().tolist())   # [5.0, 5.0, 2.0, 3.0, 4.0]
print(stock["qty"].bfill().tolist())   # [5.0, 2.0, 2.0, 3.0, 4.0]
```

**Did `stock` change after `fillna`? No.**
```python
print("NaN left in stock qty:", stock["qty"].isna().sum())   # 1
```
`fillna` returned a new Series. To keep it: `stock["qty"] = stock["qty"].fillna(med)`.

**Which fill value should you use?**

| Column kind | Common fill | Why |
|---|---|---|
| Number with outliers (salary, price) | **median** | The median ignores extreme values |
| Number without outliers | mean | Fine when values are well spread |
| Category (city, status) | **mode** (`s.mode()[0]`) or `"Unknown"` | Keeps the column usable without inventing a fake value |
| Time-ordered data (sensor, stock price) | `ffill` | "Same as the last reading" makes sense |
| Not sure / cannot guess | leave NaN or drop | A wrong guess is worse than a blank |

```python
print(stock["qty"].mode().tolist())     # [2.0, 3.0, 4.0, 5.0]  (no repeated value, so all tie)
print(pd.Series([1.0, np.nan, 3.0]).interpolate().tolist())   # [1.0, 2.0, 3.0]  (straight-line guess, light topic)
```

> **Interview:** "Mean or median to fill?" Median when the column has outliers, because one huge value drags the mean. Also say: **fill only after you split train and test in ML**, using values from the train part only, otherwise test information leaks into training.

### 1.4 Dropping missing values: `dropna`

**Syntax**
```
df.dropna()                    # drop a row if ANY column is missing
df.dropna(how="all")           # drop a row only if ALL columns are missing
df.dropna(subset=["a", "b"])   # look only at these columns
df.dropna(thresh=n)            # keep a row only if it has at least n non-missing values
```

```python
print(stock.dropna())                      # only rows 0, 2, 3 survive
print(stock.dropna(subset=["qty"]))        # only row 1 is dropped (its qty is NaN)
#   item price  qty       added
# 0  pen    10  5.0  2024-02-01
# 2  pen    abc  2.0         bad
# 3  Bag   400  3.0  2024-03-10
# 4  NaN   NaN  4.0  2024-03-11

print(stock.dropna(how="all").shape)       # (5, 4)   no row is fully empty
print(stock.dropna(thresh=4).index.tolist())   # [0, 2, 3]
```

Notice the index after `dropna`: **`0, 2, 3, 4`**. The labels are not renumbered. Section 2.4 shows the fix.

**Drop or fill? A simple rule**
- Very few rows are missing and the column is important (like the target to predict): **drop** those rows.
- Many rows are missing: **fill**, or drop the whole column if it is mostly empty.
- Never fill silently: always `print(df.isna().sum())` **before and after**, so you know what you changed.

### 1.5 Missing values hidden as text

Sometimes a blank is written as `"-"`, `"N/A"`, `"?"`. Pandas reads these as normal text, so `isna()` misses them.

```python
import io
raw = "a,b\n1,NA\n2,-\n3,5\n"
print(pd.read_csv(io.StringIO(raw)))                         # b: NaN, '-', 5   ('-' is NOT seen as missing)
print(pd.read_csv(io.StringIO(raw), na_values=["-"]))        # now both become NaN, b becomes float
#    a    b
# 0  1  NaN
# 1  2  NaN
# 2  3  5.0

w = pd.Series(["N/A", "ok", "?", "ok"])
print(w.replace(["N/A", "?"], np.nan).tolist())              # [nan, 'ok', nan, 'ok']
```
`pd.read_csv(..., na_values=[...])` fixes it at reading time. `replace(..., np.nan)` fixes it later. (`io.StringIO` just lets us pretend a string is a file.)

---

## 2. Duplicates

### 2.1 Finding duplicates: `duplicated`

**Syntax**
```
df.duplicated()                       # True for every row that repeats an EARLIER row
df.duplicated(subset=["col"])         # compare only these columns
df.duplicated().sum()                 # how many repeated rows
```

By default the **first** copy is `False` and every later copy is `True`.

```python
e = pd.DataFrame({"id": [1, 1, 2], "v": [10, 10, 30]})
print(e.duplicated().tolist())                 # [False, True, False]

d = pd.DataFrame({"id": [1, 1, 2], "v": [10, 20, 30]})
print(d.duplicated().tolist())                 # [False, False, False]   rows differ in v
print(d.duplicated(subset=["id"]).tolist())    # [False, True, False]    only id decides "same"
```

### 2.2 Removing duplicates: `drop_duplicates`

**Syntax**
```
df.drop_duplicates()                           # compare ALL columns, keep the first copy
df.drop_duplicates(subset=["col"])             # "same" means: same value in these columns
df.drop_duplicates(subset=[...], keep="last")  # keep the last copy
df.drop_duplicates(subset=[...], keep=False)   # drop EVERY copy of anything that repeats
```

```python
print(d.drop_duplicates(subset=["id"]))                  # keeps labels 0 and 2
#    id   v
# 0   1  10
# 2   2  30

print(d.drop_duplicates(subset=["id"], keep="last"))     # keeps labels 1 and 2
#    id   v
# 1   1  20
# 2   2  30

print(d.drop_duplicates(subset=["id"], keep=False))      # id 1 repeats, so BOTH copies go
#    id   v
# 2   2  30
```

**The self-check question B3:** with `subset=["id"]` and `keep="last"`, the labels that stay are **1 and 2**.
- `subset=["id"]`: rows 0 and 1 count as duplicates even though `v` differs (10 vs 20).
- `keep="last"`: of the two copies of id 1, the **last one (label 1)** stays. Label 2 is the only copy of id 2.
- Memory trick: **`subset` decides who is "the same"; `keep` decides who survives.**

> **Interview:** "How do you remove duplicate records but keep the latest?" Sort by the date column, then `drop_duplicates(subset=[key], keep="last")`.

### 2.3 Clean the text BEFORE you look for duplicates

Quiz Q4, the part about `duplicated().sum()`:
```python
print(stock["item"].duplicated().sum())           # 0   BEFORE cleaning
c = stock["item"].str.strip().str.title()
print(c.tolist())                                 # ['Pen', 'Book', 'Pen', 'Bag', nan]
print(c.duplicated().sum())                       # 1   AFTER cleaning
```
Why the numbers differ: before cleaning, `" pen"` (space in front) and `"pen "` (space at the back) are **different strings**, so Pandas sees no repeat. After `strip()` both become `"Pen"`, and the second one is a duplicate.
Your reason "pen and pen are same" was correct for the *after* number. The full answer must also say the *before* number is 0 **because the hidden spaces made them different**.

**Rule:** clean text first, then look for duplicates. Otherwise duplicates hide behind spaces and capital letters.

### 2.4 Renumbering the index: `reset_index`

After `dropna` or `drop_duplicates` the labels have gaps (`0, 2, 3, 4`). `reset_index(drop=True)` renumbers them `0, 1, 2, 3` and throws away the old labels.

```python
q = stock.dropna(subset=["qty"])
print(q.index.tolist())                         # [0, 2, 3, 4]
q = q.reset_index(drop=True)                    # assigned!
print(q.index.tolist())                         # [0, 1, 2, 3]
```
`drop=True` means "do not keep the old index as a new column". Without it you get an extra `index` column.

---

## 3. Data Types

### 3.1 Check the types: `dtypes`

```python
print(stock.dtypes)
# item       str
# price      str       <- numbers stored as text
# qty    float64
# added      str       <- dates stored as text
```
A `str` price cannot be added, averaged or sorted as a number. So convert it.

### 3.2 Converting: `astype`

**Syntax**
```
s.astype("float")      # or float, int, str, "category", "Int64"
```
```python
print(pd.Series([1, 2, 3]).astype(float).tolist())   # [1.0, 2.0, 3.0]

try:
    pd.Series(["1", "x"]).astype(int)
except Exception as e:
    print(type(e).__name__, ":", e)
# ValueError : invalid literal for int() with base 10: 'x'
```
`astype` is strict. One bad value stops everything.

### 3.3 Converting safely: `pd.to_numeric`

**Syntax**
```
pd.to_numeric(series, errors="coerce")
```
- `errors="raise"` (default): stop with an error on a bad value.
- `errors="coerce"`: turn every bad value into `NaN` and continue.

```python
print(pd.to_numeric(stock["price"], errors="coerce").tolist())
# [10.0, 50.0, nan, 400.0, nan]        "abc" became NaN, None stayed NaN

try:
    pd.to_numeric(stock["price"])
except Exception as e:
    print(type(e).__name__, ":", e)
# ValueError : Unable to parse string "abc" at position 2
```
It becomes float because of the NaN. That is normal.

**Two slips from the quiz and the self-check (both explained here):**

**1. `to_numeric` lives on `pd`, not on the Series.**
```python
stock["price"].to_numeric(errors="coerce")
# AttributeError : 'Series' object has no attribute 'to_numeric'
```
Rule of thumb: tools that **build or convert** come from `pd` (`pd.to_numeric`, `pd.to_datetime`, `pd.read_csv`, `pd.concat`). Tools that **act on your data** come after the dot (`.astype`, `.fillna`, `.str`, `.dt`).

**2. Never put `.tolist()` at the end of a line that assigns to a column.**
Your quiz line:
```python
stock["price"] = pd.to_numeric(stock["price"], errors="coerce").astype("Int64").tolist()
print(stock["price"].dtype)       # object   <- the column is now a plain list of Python numbers
```
`.tolist()` turns the Series into a Python list. Putting that list back makes the column `object` type, so the clean number type is lost. The correct line has no `.tolist()`:
```python
stock["price"] = pd.to_numeric(stock["price"], errors="coerce").astype("Int64")
print(stock["price"].dtype)       # Int64
print(stock["price"].tolist())    # [10, 50, <NA>, 400, <NA>]   .tolist() only when PRINTING
```
Memory trick: **`.tolist()` is for looking, never for storing.** (The same slip happened in File 02 with `.tolist()` on a DataFrame.)

### 3.4 Whole numbers with missing values: `Int64`

`float64` shows `10.0`. The nullable integer type **`Int64`** (capital **I**) keeps `10` and uses `<NA>` for blanks.
```python
print(pd.Series([5, None, 2], dtype="Int64").tolist())       # [5, <NA>, 2]
```
Use `Int64` when the column is really a count or an ID. Plain float is fine for prices and measurements.

### 3.5 Saving memory: `category`

A column with few repeated values (city, status, gender) can use the `category` type. Pandas stores each distinct value once and keeps a small code per row.

```python
big = pd.DataFrame({"city": ["Pune", "Delhi", "Mumbai"] * 1000})
print(big["city"].memory_usage(deep=True))                       # 162132 bytes
print(big["city"].astype("category").memory_usage(deep=True))    # 3294 bytes
print(big["city"].astype("category").cat.categories.tolist())    # ['Delhi', 'Mumbai', 'Pune']
```
`memory_usage(deep=True)` counts the real size of the text. **About 50 times smaller here.**

> **Interview:** "How do you reduce DataFrame memory?" `category` for low-cardinality text, smaller number types, and read only the columns you need.

Also handy: `stock.select_dtypes(include="number").columns.tolist()` gives `['qty']` (the numeric columns only).

---

## 4. Text Cleaning with `.str`

### 4.1 The idea

`s.str.method()` applies a string method to **every value** of a text column at once. Missing values stay missing (no error).

### 4.2 The common ones

| Method | What it does | Example result |
|---|---|---|
| `s.str.strip()` | Removes spaces from both ends | `"  Hello World "` → `"Hello World"` |
| `s.str.lower()` / `.upper()` / `.title()` | Changes the case | `"pen"` → `"Pen"` with `.title()` |
| `s.str.len()` | Length of each text | `[14, 6, 5]` |
| `s.str.replace(old, new, regex=False)` | Replaces text | `"rs 100"` → `"100"` |
| `s.str.contains("text")` | True/False if text is inside | `[False, True, False]` |
| `s.str.split(sep)` | Splits into a list (or columns with `expand=True`) | `"A-B-C"` → `['A','B','C']` |
| `s.str.slice(0, 3)` | First 3 characters | `"rs 100"` → `"rs "` |
| `s.str.extract(r"(\d+)")` | Pulls out the part matching a pattern | `"a12"` → `12` |

```python
t = pd.Series(["  Hello World ", "rs 100", "A-B-C"])
print(t.str.strip().tolist())                          # ['Hello World', 'rs 100', 'A-B-C']
print(t.str.lower().tolist())                          # ['  hello world ', 'rs 100', 'a-b-c']
print(t.str.len().tolist())                            # [14, 6, 5]
print(t.str.replace("rs ", "", regex=False).tolist())  # ['  Hello World ', '100', 'A-B-C']
print(t.str.contains("rs").tolist())                   # [False, True, False]
print(t.str.split("-").tolist())                       # [['  Hello World '], ['rs 100'], ['A', 'B', 'C']]
print(t.str.slice(0, 3).tolist())                      # ['  H', 'rs ', 'A-B']

print(pd.Series(["a12", "b7"]).str.extract(r"(\d+)"))  #     0
                                                       # 0  12
                                                       # 1   7
```
`regex=False` tells `replace` to treat the text as plain text, not as a pattern. Always write it for simple replacing.

Turning a text column with a prefix into numbers:
```python
print(pd.Series(["Rs 100", "Rs 250"]).str.replace("Rs ", "", regex=False).astype(int).tolist())   # [100, 250]
```
Your `split(" ", expand=True)[1].astype(int)` also works. `replace` is safer: `split` breaks if the text has two spaces.

### 4.3 Chain them, and KEEP the result

```python
stock["item"] = stock["item"].str.strip().str.title()
print(stock["item"].tolist())       # ['Pen', 'Book', 'Pen', 'Bag', nan]
```
`.str.strip().str.title()` is a chain: `strip` first, `title` on the result. The `None` stayed missing.

**Quiz Q5: the two bugs.**
```python
stock["item"].str.strip().str.title()          # BUG 1: result thrown away
stock = stock.dropna(subset=["qty"])           # fine, assigned
stock.reset_index(drop=True)                   # BUG 2: result thrown away
print(stock.index.tolist())
```
- **Bug 1 (you missed this one):** the first line cleans the text, but nothing keeps it. `stock["item"]` is still `[' pen', 'Book', 'pen ', 'Bag', nan]` afterwards.
- **Bug 2 (you found this one):** `reset_index` returns a new table that is not kept. Printed index: `[0, 2, 3, 4]`. Your prediction was correct.
- Fixed version: `stock["item"] = ...` and `stock = stock.reset_index(drop=True)`. Index becomes `[0, 1, 2, 3]`.
- **Check every line like this: "where does the result go?"** If the answer is "nowhere", it is a bug.

---

## 5. Dates

### 5.1 Text to dates: `pd.to_datetime`

**Syntax**
```
pd.to_datetime(series)                                 # Pandas guesses the format
pd.to_datetime(series, format="%d/%m/%Y")              # you state the format (safer)
pd.to_datetime(series, errors="coerce")                # bad value becomes NaT
```

```python
dt = pd.to_datetime(stock["added"], errors="coerce")
print(dt)
# 0   2024-02-01
# 1   2024-02-15
# 2          NaT        <- "bad" became NaT (Not a Time)
# 3   2024-03-10
# 4   2024-03-11
# Name: added, dtype: datetime64[us]
print(dt.isna().sum())        # 1   (isna works on NaT too)
```
Without `errors="coerce"` the same call stops with `ValueError: time data "bad" doesn't match format "%Y-%m-%d"`.

**Format codes (for `format=`)**

| Code | Meaning | Code | Meaning |
|---|---|---|---|
| `%Y` | 4-digit year (2024) | `%d` | day (05) |
| `%m` | month number (01) | `%b` | short month name (Jan) |
| `%H:%M` | hour and minute | `%A` | full weekday name |

**Always give `format=` for dates like `05/01/2024`.** Pandas reads that as month first:
```python
print(pd.to_datetime(pd.Series(["05/01/2024"])).iloc[0])        # 2024-05-01 00:00:00   (May 1st!)
print(pd.to_datetime(pd.Series(["05/01/2024", "06/01/2024"]), format="%d/%m/%Y").tolist())
# [Timestamp('2024-01-05 00:00:00'), Timestamp('2024-01-06 00:00:00')]   (5 January, 6 January)
```

### 5.2 Taking parts out: the `.dt` accessor

**Syntax**
```
s.dt.year   s.dt.month   s.dt.day   s.dt.dayofweek   s.dt.day_name()   s.dt.strftime(fmt)
```
(`.dt` works only on a real datetime column, just like `.str` works on text.)

```python
print(dt.dt.month.tolist())            # [2.0, 2.0, nan, 3.0, 3.0]
print(dt.dt.day_name().tolist())       # ['Thursday', 'Thursday', nan, 'Sunday', 'Monday']
print(dt.dt.dayofweek.tolist())        # [3.0, 3.0, nan, 6.0, 0.0]   Monday = 0 ... Sunday = 6
print(dt.dt.strftime("%d-%b-%Y").tolist())   # ['01-Feb-2024', '15-Feb-2024', nan, '10-Mar-2024', '11-Mar-2024']
print(dt.iloc[0].day_name())           # Thursday   (a single date uses .day_name() without .dt)
```
**Quiz Q6 (the dates question):** NaT count = **1**, weekday of the first date (2024-02-01) = **Thursday**.

**Why do the month numbers show `2.0` and not `2`?** The `NaT` row has no month, so the result column holds a missing value and becomes float. This is the same rule as section 1.1. To get whole numbers: `dt.dt.month.astype("Int64")`.

**Date maths** works directly:
```python
print((dt.iloc[1] - dt.iloc[0]).days)     # 14   (15 Feb minus 1 Feb)
```

> **Interview:** "Why use `errors='coerce'` on dates?" One bad row should not crash the whole load. Coerce turns it into NaT, and you then **count and log** those rows instead of losing them silently.

---

## 6. Outliers (simple IQR check)

An **outlier** is a value far away from the rest. Check with the **IQR rule**:

```
Q1 = 25th percentile      Q3 = 75th percentile      IQR = Q3 - Q1
low  = Q1 - 1.5 * IQR     high = Q3 + 1.5 * IQR
anything below low or above high is flagged as an outlier
```

```python
s = pd.Series([10, 12, 11, 13, 12, 300])
q1, q3 = s.quantile(0.25), s.quantile(0.75)
iqr = q3 - q1
low, high = q1 - 1.5 * iqr, q3 + 1.5 * iqr
print(q1, q3, iqr, low, high)                    # 11.25 12.75 1.5 9.0 15.0
print(s[(s < low) | (s > high)].tolist())        # [300]
print(s.clip(lower=low, upper=high).tolist())    # [10, 12, 11, 13, 12, 15]
```
- `quantile(0.25)` gives the 25th percentile.
- `clip(lower, upper)` cuts values to the limits (300 became 15). It returns a new Series, so assign it if you keep it.
- **Flag first, decide later.** A huge value may be an error (price 10000000) or a real VIP order. Do not delete it blindly.

---

## 7. `.copy()` and Copy-on-Write

Two things surprise beginners.

**Case 1: a plain assignment is NOT a copy.**
```python
df = pd.DataFrame({"a": [1, 2, 3], "b": [10, 20, 30]})
same = df                  # same is just a second name for the SAME table
same["a"] = 99
print(df["a"].tolist())    # [99, 99, 99]   df changed too
```

**Case 2: `.copy()` makes an independent table.**
```python
cp = df.copy()
cp["a"] = 0
print(df["a"].tolist(), cp["a"].tolist())    # [99, 99, 99] [0, 0, 0]   df is safe
```

**Case 3: changing a filtered piece.** In Pandas 3 (**copy-on-write**), a filtered result is its own object, so changing it never touches the original:
```python
sub = df[df["a"] > 1]
sub["b"] = 0
print(df["b"].tolist(), sub["b"].tolist())    # [10, 20, 30] [0, 0]   df unchanged
```
To change the original rows, use `loc` with a condition (File 02):
```python
df.loc[df["a"] > 1, "b"] = 0
print(df["b"].tolist())                       # [10, 0, 0]
```
In older Pandas (before 3) the same `sub["b"] = 0` could show a **`SettingWithCopyWarning`**. The rule that works on every version: **want an independent table → `.copy()`; want to change the original → `df.loc[mask, col] = value`.**

---

## 8. The Cleaning Order (and why)

```
 read the file  (use na_values for "-", "N/A")
        |
        v
 fix types      (to_numeric / to_datetime with errors="coerce")
        |
        v
 clean text     (strip, lower / title)
        |
        v
 drop duplicates   (after text is clean)
        |
        v
 handle missing    (fillna / dropna, after coerce created its NaNs)
        |
        v
 new columns       (total, month, ...)
        |
        v
 save              (to_csv(..., index=False))
```

**Why this order?**
- Types before missing: `coerce` creates new NaNs, so count missing **after** it.
- Text before duplicates: `" pen"` and `"pen "` only match after `strip()` (section 2.3).
- Duplicates before filling: do not fill values on rows you are about to delete.
- Save last, with `index=False`, or you get an extra `Unnamed: 0` column on reading (File 01).

### 8.1 The full pipeline on `orders_raw.csv`

```python
df = pd.read_csv("orders_raw.csv")
print(df.shape)                                              # (12, 7)

df["price"] = pd.to_numeric(df["price"], errors="coerce")             # "abc" -> NaN, was text
df["order_date"] = pd.to_datetime(df["order_date"], errors="coerce")  # "not a date" -> NaT

for col in ["customer", "city", "status"]:
    df[col] = df[col].str.strip()
df["customer"] = df["customer"].str.title()
df["city"] = df["city"].str.title()
df["status"] = df["status"].str.lower()

df = df.drop_duplicates()
print(df.shape)                                              # (11, 7)   order 7 was repeated

df["city"] = df["city"].fillna("Unknown")
df["qty"] = df["qty"].fillna(df["qty"].median())

df["total"] = df["qty"] * df["price"]
df["order_month"] = df["order_date"].dt.month
df = df.reset_index(drop=True)
print(df.shape)                                              # (11, 9)

df.to_csv("orders_clean.csv", index=False)
```
Result:
```
    order_id customer     city  qty  price order_date     status  total  order_month
0          1     Asha     Pune  2.0  100.0 2024-01-05       paid  200.0          1.0
1          2     Bala    Delhi  1.0  400.0 2024-01-06       paid  400.0          1.0
2          3   Chitra     Pune  5.0    NaN 2024-01-07    pending    NaN          1.0
3          4      Dev   Mumbai  2.0  200.0 2024-01-08       paid  400.0          1.0
4          5     Asha    Delhi  4.0   75.0 2024-01-09    unknown  300.0          1.0
5          6     Esha     Pune  2.0  300.0        NaT       paid  600.0          NaN
6          7     Bala   Mumbai  6.0   40.0 2024-01-11       paid  240.0          1.0
7          8      Dev    Delhi  1.0  500.0 2024-01-12    pending  500.0          1.0
8          9    Farah  Unknown  3.0  150.0 2024-01-13       paid  450.0          1.0
9         10    Gopal     Pune  2.0    NaN 2024-01-14       paid    NaN          1.0
10        11     Hina    Delhi  1.0   90.0 2024-01-15  cancelled   90.0          1.0
```
Your own version can differ in small choices (what to fill, what to drop). The check is `df.shape == (11, 9)` and the order of steps.

**Rows 3 and 10 (price NaN) and row 6 (date NaT) are kept on purpose.** We cannot guess a price or a date. In File 06 (validation) we decide: send such rows to a "rejected" file, or fix them.

**File 04 reads `orders_clean.csv`.** Save it before moving on.

---

## Quick Revision

- **Rule 1:** cleaning methods return a NEW object, so **assign it back** (`df["c"] = df["c"].fillna(0)`). Check every line: "where does the result go?"
- **Missing:** `isna()` finds, `.sum()` counts **per column**, `.sum().sum()` gives the total. `NaN != NaN`, so never use `== np.nan`.
- **A column with NaN is float.** Use `Int64` (capital I) to keep whole numbers.
- **fillna:** median for numbers with outliers, `"Unknown"` or mode for categories, `ffill` for time order. `fillna` does not change the original until you assign.
- **dropna:** `how`, `subset`, `thresh`. Index gets gaps, so follow with `reset_index(drop=True)`.
- **Hidden blanks** like `"-"`: use `na_values=[...]` in `read_csv` or `replace(..., np.nan)`.
- **Duplicates:** `subset` decides who is "the same", `keep` decides who survives (`"first"`, `"last"`, `False`). **Clean text first.**
- **Types:** `astype` is strict. `pd.to_numeric(s, errors="coerce")` is safe (`pd.`, not `s.`). Never end an assignment with `.tolist()`.
- **category** saves memory on repeated text.
- **Text:** `s.str.strip().str.title()`, `replace(..., regex=False)`, `contains`, `split`, `extract`. Missing values pass through.
- **Dates:** `pd.to_datetime(s, errors="coerce")`, give `format=` for `05/01/2024`. Parts come from `.dt` (`month`, `day_name()`). NaT makes `.dt` results float.
- **Outliers:** IQR rule (`Q1 - 1.5*IQR`, `Q3 + 1.5*IQR`), `clip` to cap. Flag first, decide later.
- **Copy:** `df2 = df` is the same table. Use `df.copy()` for independence and `df.loc[mask, col] = v` to change the original.
- **Order:** read → types → text → duplicates → missing → new columns → save.

---

## Video Resources (free, to recall the topic if you forget)

Search these titles on YouTube (a title may differ slightly).
- **Corey Schafer, "Pandas Tutorial" series, Part 9** (cleaning data: casting data types and handling missing values): `dropna`, `fillna`, `astype`, `na_values` in one video, English.
- **Corey Schafer, "Pandas Tutorial" series, Part 10** (working with dates and time series data): `to_datetime`, `.dt`, date filtering, English.
- **Data School (Kevin Markham), "Easier data analysis with pandas" playlist:** short videos on missing values, removing duplicate rows, changing data types, and string methods. Each is 5 to 10 minutes, good for one concept at a time.