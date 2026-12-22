# File 04: Groupby, Pivot and Time Series

**Phase 2, File 04** · Practice notebook: `04-groupby-pivot-and-time-series.ipynb`
Needs: File 02 (filters, new columns) and File 03 (clean data, `orders_clean.csv`).
Next: File 05 (combining tables with `merge`, reading other file types).

> Outputs were run on **Pandas 3.0.5**. The "month end" code for `resample` is `"ME"` (older Pandas writes `"M"`).

---

## 0. The Big Picture

Cleaning (File 03) makes data correct. Now we ask questions about it:

- Total sales **per city**? (`groupby`)
- Each order's **share of its city**? (`transform`)
- City **by** status in one grid? (`pivot_table`)
- Sales **per day**, and a **3-day average**? (`resample`, `rolling`)

**Rule from Files 02 and 03 still applies:** every result is a **new object**. If you want to use it later, assign it (`x = x.sort_values(...)`).

We use two tables.

```python
import pandas as pd
import numpy as np

# 1) the cleaned orders from File 03
df = pd.read_csv("orders_clean.csv", parse_dates=["order_date"])
print(df.shape)        # (11, 9)

# 2) a tiny table from the quiz
sales = pd.DataFrame({
    "shop": ["A", "A", "B", "B", "B", "C"],
    "item": ["pen", "book", "pen", "pen", "bag", "book"],
    "qty":  [2, 3, 5, 1, 4, 6],
    "day":  ["2024-03-01", "2024-03-01", "2024-03-02", "2024-03-04", "2024-03-04", "2024-03-05"],
})
sales["day"] = pd.to_datetime(sales["day"])
```
`parse_dates=["order_date"]` in `read_csv` turns that column into real dates while reading, so you do not need `to_datetime` afterwards.

---

## 1. groupby: Split, Apply, Combine

**Story.** You have 6 sales slips on a desk. You sort them into piles by shop (**split**), add up each pile (**apply**), and write one total per pile on a new list (**combine**). That is `groupby`.

**Syntax**
```
df.groupby("key")["value"].func()                    # one value column, one function
df.groupby("key")["value"].agg(["sum", "mean"])      # several functions at once
df.groupby(["key1", "key2"])["value"].sum()          # two keys
```
Common functions: `sum`, `mean`, `median`, `min`, `max`, `count`, `size`, `nunique`.

```python
print(sales.groupby("shop")["qty"].sum())
# shop
# A     5
# B    10
# C     6
# Name: qty, dtype: int64

print(sales.groupby("shop")["qty"].agg(["min", "max"]))
#       min  max
# shop
# A       2    3
# B       1    5
# C       6    6

print(sales.groupby("item")["shop"].nunique())      # how many DIFFERENT shops sell each item
# bag     1
# book    2
# pen     2
```

**Important points**
- The **group keys become the index** of the result (`A`, `B`, `C` above).
- A single value column (`["qty"]`) gives a **Series**. Several functions (`agg([...])`) give a **DataFrame**. This matters for sorting (section 3).
- `sum` **skips NaN**. On the orders table, Pune has 4 orders, but 2 have `total = NaN` (missing price), so Pune's total adds only 2 values:

```python
print(df.groupby("city")["total"].sum())
# Delhi      1290.0
# Mumbai      640.0
# Pune        800.0
# Unknown     450.0
```
A group with **only** NaN values gives `0.0` for `sum` (but `NaN` for `mean`).

### count vs size

```python
print(df.groupby("city")["price"].count())    # Pune 2    counts NON-missing values
print(df.groupby("city").size())              # Pune 4    counts ROWS
```

> **Interview:** "Difference between `count` and `size` in groupby?" `count` ignores NaN in that column. `size` counts every row of the group.

---

## 2. Named Aggregation (what `orders=("qty", "count")` means)

When you want several results with **your own column names**, write them as `new_name=("column", "function")`.

**Syntax**
```
df.groupby("key").agg(
    new_name_1=("column_a", "function_1"),
    new_name_2=("column_b", "function_2"),
)
```
Read each piece like a sentence: **"make a column called `new_name`, by taking `column` and applying `function`."**

```python
by_item = sales.groupby("item").agg(orders=("qty", "count"),
                                    units=("qty", "sum"))
print(by_item)
#       orders  units
# item
# bag        1      4
# book       2      9
# pen        3      8
```
- **`orders`** is **only a name I chose** (not a Pandas word). It holds the **number of rows (slips) in each item's pile**: pen appears on 3 slips, so `orders = 3`. You could call it `rows` or `n` and nothing changes.
- **`units`** is also a name I chose. It holds the **sum of `qty`** for the pile: pen 2 + 5 + 1 = 8.
- The second part `("qty", "count")` is the only part Pandas reads: which column, which function.

**Quiz Q2, the full answer** (one row per item, `item` as a normal column, kept):
```python
by_item = sales.groupby("item").agg(orders=("qty", "count"), units=("qty", "sum")).reset_index()
print(by_item)
#    item  orders  units
# 0   bag       1      4
# 1  book       2      9
# 2   pen       3      8
```
`.reset_index()` moves `item` from the index back to a normal column. It returns a new table, so the line starts with `by_item =`.

**Why use named aggregation?** Without it, `agg(["sum", "count"])` gives columns named `sum` and `count`, which tell you nothing about what they measure. Named columns are readable in reports and in later code.

---

## 3. Sorting and Keeping the Result (Series vs DataFrame)

**Quiz Q3.** The snippet:
```python
by_shop = sales.groupby("shop")["qty"].sum()
by_shop.reset_index()                    # BUG 1: result thrown away
by_shop.sort_values(ascending=False)     # BUG 2: result thrown away
print(by_shop)
```
Printed output (unchanged, A 5, B 10, C 6):
```
shop
A     5
B    10
C     6
Name: qty, dtype: int64
```
Both bugs are the same rule: **a method returns a NEW object, and you did not keep it.** (You found both.) The fixed version:
```python
by_shop = by_shop.sort_values(ascending=False)
print(by_shop)
# shop
# B    10
# C     6
# A     5
```

**Your question: "which column is not specified for sorting?"** It depends on **what the object is**.

| Object | Example | How to sort |
|---|---|---|
| **Series** (one column of values, keys in the index) | `sales.groupby("shop")["qty"].sum()` | `s.sort_values(ascending=False)` (no column name, there is only one) |
| **DataFrame** (several columns) | `by_item` above | `df.sort_values("units", ascending=False)` (you **must** give the column, called `by`) |

```python
print(by_item.sort_values("units", ascending=False))
#    item  orders  units
# 1  book       2      9
# 2   pen       3      8
# 0   bag       1      4

by_item.sort_values(ascending=False)
# TypeError: DataFrame.sort_values() missing 1 required positional argument: 'by'
```
Check what you have with `type(x).__name__` (`Series` or `DataFrame`). A groupby with **one value column and one function** gives a Series. With `agg([...])`, named aggregation or several columns, you get a DataFrame.

### reset_index on a Series

On a Series, `reset_index()` turns the keys into a column and gives a **DataFrame**:
```python
print(by_shop.reset_index())
#   shop  qty
# 0    A    5
# 1    B   10
# 2    C    6

print(by_shop.reset_index(name="total"))     # name= renames the value column
#   shop  total
# 0    A      5
# 1    B     10
# 2    C      6
```
Shortcut with the same result: `sales.groupby("shop", as_index=False)["qty"].sum()`. `as_index=False` tells groupby not to make the keys the index.

### Top results quickly
```python
print(by_shop.idxmax())      # B         the KEY with the largest value
print(by_shop.nlargest(2))   # B 10, C 6 the top 2 values (nsmallest for the bottom)
```

---

## 4. Two Keys and Counting Categories

**Two keys**
```python
print(df.groupby(["city", "status"])["total"].sum())
# city     status
# Delhi    cancelled     90.0
#          paid         400.0
#          pending      500.0
#          unknown      300.0
# Mumbai   paid         640.0
# Pune     paid         800.0
#          pending        0.0
# Unknown  paid         450.0
```
The result has **two index levels** (city, then status). `Pune / pending` is `0.0` because its only pending orders have NaN totals. Section 6 turns this into a grid.

**value_counts: counting categories**
```
s.value_counts()                    # how many times each value appears, biggest first
s.value_counts(normalize=True)      # shares that add up to 1
```
```python
print(df["status"].value_counts())
# paid         7
# pending      2
# unknown      1
# cancelled    1

print(df["status"].value_counts(normalize=True).round(2))
# paid         0.64        (7 out of 11 = 0.636...)
# pending      0.18
# unknown      0.09
# cancelled    0.09
```
`value_counts` is a shortcut for `groupby(col).size().sort_values(ascending=False)`.

---

## 5. transform: a Group Value Beside Every Row

**Story.** `agg` gives **one row per pile**. Sometimes you want to keep **all the slips** and write the **pile total on each slip**, so you can ask "what share of its shop is this row?". That is `transform`.

**Syntax**
```
df.groupby("key")["value"].transform("sum")     # same length as df: one value per ORIGINAL row
```
```python
print(sales.groupby("shop")["qty"].sum().shape)             # (3,)   one per shop
print(sales.groupby("shop")["qty"].transform("sum").shape)  # (6,)   one per row

sales["shop_total"] = sales.groupby("shop")["qty"].transform("sum")
sales["pct"] = (sales["qty"] / sales["shop_total"] * 100).round(1)
print(sales[["shop", "qty", "shop_total", "pct"]])
#   shop  qty  shop_total    pct
# 0    A    2           5   40.0
# 1    A    3           5   60.0
# 2    B    5          10   50.0
# 3    B    1          10   10.0
# 4    B    4          10   40.0
# 5    C    6           6  100.0
```

**Quiz Q4, what was missing.** You wrote `shop_total` correctly (the `.round(1)` was not needed, because sums of whole numbers are already whole). The `pct` column and the one-line reason were missing. The reason in one line:
**`agg` returns one value per shop (3 values), which cannot sit beside 6 rows. `transform` returns one value per original row (6 values), so it lines up with `sales` and can be stored as a column.**

> **Interview:** "`agg` vs `transform`?" `agg` **shrinks** (one row per group). `transform` **keeps the length** (the group value is repeated on every row). Use `transform` for "share of group total", "difference from group average", "rank within group".

Another use, compare with the group average:
```python
df["city_avg"] = df.groupby("city")["total"].transform("mean")
df["above_avg"] = df["total"] > df["city_avg"]
```
Rows with `total = NaN` give `False`, because any comparison with NaN is `False`.

*Light topic:* `filter` keeps **whole groups** that pass a test.
```python
big = df.groupby("city").filter(lambda g: g["total"].sum() > 600)    # drops every order of city "Unknown"
```
`lambda g: ...` is a tiny function that receives each city's small table `g` and returns True (keep) or False (drop).

---

## 6. pivot_table (an Excel Pivot in One Line)

**Story.** `groupby` with two keys gave a long list. A pivot table puts one key down the **rows**, the other across the **columns**, and the totals in the grid.

**Syntax**
```
pd.pivot_table(df, index="row_col", columns="col_col", values="value_col",
               aggfunc="sum", fill_value=0, margins=True)
```
| Argument | Meaning |
|---|---|
| `index` | What goes down the rows |
| `columns` | What goes across |
| `values` | What to add up |
| `aggfunc` | The function: `"sum"`, `"mean"`, `"count"`, or a list |
| `fill_value=0` | Put 0 in cells with no data (otherwise `NaN`) |
| `margins=True` | Add an `All` row and column with totals |

**Quiz Q5**
```python
pi = pd.pivot_table(sales, index="shop", columns="item", values="qty", aggfunc="sum", fill_value=0)
print(pi)
# item  bag  book  pen
# shop
# A       0     3    2
# B       4     0    6
# C       0     6    0
```
Your code was correct. Read it: shop B sold 4 bags and 6 pens (5 + 1) and no books, so `B / book` is 0 (empty cell, filled by `fill_value=0`).

On the orders table, with totals added:
```python
p = pd.pivot_table(df, index="city", columns="status", values="total", aggfunc="sum", fill_value=0, margins=True)
print(p)
# status   cancelled    paid  pending  unknown     All
# city
# Delhi         90.0   400.0    500.0    300.0  1290.0
# Mumbai         0.0   640.0      0.0      0.0   640.0
# Pune           0.0   800.0      0.0      0.0   800.0
# Unknown        0.0   450.0      0.0      0.0   450.0
# All           90.0  2290.0    500.0    300.0  3180.0
```
For counts of orders use `values="order_id", aggfunc="count"`.

> **Interview:** "`groupby` vs `pivot_table`?" A pivot table is a `groupby` on two keys, reshaped so the second key becomes columns.

**Light topics**
```python
print(pd.crosstab(df["city"], df["status"]))        # counts of rows for each pair (a count-only pivot)
# status   cancelled  paid  pending  unknown
# city
# Delhi            1     1        1        1
# Mumbai           0     2        0        0
# Pune             0     3        1        0
# Unknown          0     1        0        0

print(df[["order_id", "qty", "price"]].head(3).melt(id_vars="order_id", var_name="field", value_name="value"))
#    order_id  field  value
# 0         1    qty    2.0
# 1         2    qty    1.0
# 2         3    qty    5.0
# 3         1  price  100.0
# 4         2  price  400.0
# 5         3  price    NaN
```
`melt` is wide to long (the opposite of pivot): the columns `qty` and `price` become rows under one `field` column.

---

## 7. Time Series

### 7.1 Dates as the index

**Syntax**
```
ts = df.dropna(subset=["order_date"]).set_index("order_date").sort_index()
ts.loc["2024-01-08":"2024-01-10"]      # slice by date text (end date INCLUDED, like loc)
ts.loc["2024-01"]                      # everything in January 2024
```
- Drop the `NaT` rows first, because a blank date in the index causes trouble.
- `sort_index()` puts the dates in order.
- Each step returns a new object, so assign: `ts = ...`.

```python
ts = df.dropna(subset=["order_date"]).set_index("order_date").sort_index()
print(ts.shape)                                              # (10, 8)    order 6 had no date
print(ts.loc["2024-01-08":"2024-01-10", ["order_id", "total"]])
#             order_id  total
# order_date
# 2024-01-08         4  400.0
# 2024-01-09         5  300.0
```

### 7.2 resample: groupby for time

**Story.** `resample` is `groupby` for dates: "put the rows into day piles (or week piles, or month piles), then add up each pile".

**Syntax**
```
series.resample("D").sum()      # per day
series.resample("W").sum()      # per week (weeks end on Sunday)
series.resample("ME").sum()     # per month (month-end)
```
```python
daily = ts["total"].resample("D").sum()
print(daily)
# order_date
# 2024-01-05    200.0
# 2024-01-06    400.0
# 2024-01-07      0.0       <- order 3 has NaN total, so the day adds up to 0
# 2024-01-08    400.0
# 2024-01-09    300.0
# 2024-01-10      0.0       <- no order on this day at all, but the day is still listed
# 2024-01-11    240.0
# 2024-01-12    500.0
# 2024-01-13    450.0
# 2024-01-14      0.0
# 2024-01-15     90.0
```
**`resample` creates the missing days**, which a plain `groupby` would skip. It needs a **date index** to work.

Quiz Q6 on the small table:
```python
daily = sales.set_index("day")["qty"].resample("D").sum()
print(daily.tolist())      # [5, 5, 0, 5, 6]      Mar 3 has no slip, so 0
```
Weekly and monthly totals on the orders:
```python
print(ts["total"].resample("W").sum())     # 2024-01-07: 600.0   2024-01-14: 1890.0   2024-01-21: 90.0
print(ts["total"].resample("ME").sum())    # 2024-01-31: 2580.0
```

> **Interview:** "`groupby` vs `resample`?" `groupby` makes piles by a **column value**. `resample` makes piles by **time period** on a date index, and it also fills in empty periods.

### 7.3 rolling: a moving window

**Story.** "Average of the last 3 days" smooths the ups and downs.

**Syntax**
```
series.rolling(window).mean()                       # window = number of rows
series.rolling(window, min_periods=1).mean()        # allow shorter windows at the start
```
```python
print(daily.rolling(2).mean().tolist())    # [nan, 5.0, 2.5, 2.5, 5.5]
```
- The first value is `NaN`: a 2-row window needs 2 rows.
- Each value is the mean of **the current row and the one before it**: Mar 3 is (5 + 0) / 2 = 2.5.
- With `min_periods=1` the first value would be just 5.0.
- The window counts **rows**, not days. This is safe because `resample` already made one row per day.

**Light topics** (one line each)
```python
daily.shift(1)         # yesterday's value on today's row           [nan, 5, 5, 0, 5]
daily.diff()           # today minus yesterday                      [nan, 0, -5, 5, 1]
daily.pct_change()     # change as a fraction of yesterday          gives inf when yesterday was 0
```

---

## Quick Revision

- **groupby = split, apply, combine.** The keys become the index. Result with one column and one function is a **Series**; with `agg([...])` or named aggregation it is a **DataFrame**.
- **`count` ignores NaN, `size` counts rows. `sum` skips NaN** (all-NaN group gives 0).
- **Named aggregation:** `agg(new_name=("column", "function"))`. The new name is yours; only the column and function are read.
- **Every result is a new object.** `sort_values`, `reset_index`, `dropna` do nothing unless you assign: `x = x.sort_values(...)`.
- **Series sort:** `s.sort_values(ascending=False)`. **DataFrame sort:** `df.sort_values("col", ascending=False)` (column required).
- **`reset_index()`** on a groupby result brings the keys back as a column (`name=` renames a Series' value column). `as_index=False` does the same inside `groupby`.
- **`agg` shrinks, `transform` keeps the length** (use it for shares and "vs group average").
- **`value_counts(normalize=True)`** gives shares. **`nunique`** counts different values.
- **`pivot_table(index, columns, values, aggfunc, fill_value, margins)`** = Excel pivot. **`crosstab`** = count-only pivot. **`melt`** = wide to long.
- **Time series:** `parse_dates` → `dropna(subset=[date])` → `set_index` → `sort_index`. **`resample("D"/"W"/"ME")`** groups by time and fills empty periods. **`rolling(n).mean()`** has `NaN` in the first `n - 1` rows.
- **Light:** `shift`, `diff`, `pct_change` (inf when the old value is 0).

---

## Video Resources (free, to recall the topic if you forget)

Search these titles on YouTube (a title may differ slightly).
- **Corey Schafer, "Pandas Tutorial" series, Part 8** (grouping and aggregating: analyzing and exploring your data): `groupby`, `agg`, `value_counts`, English.
- **Corey Schafer, "Pandas Tutorial" series, Part 10** (working with dates and time series data): date index, slicing, `resample`, English.
- **Data School (Kevin Markham), "Easier data analysis with pandas" playlist:** short videos, one idea each, including groupby and pivot-style summaries.