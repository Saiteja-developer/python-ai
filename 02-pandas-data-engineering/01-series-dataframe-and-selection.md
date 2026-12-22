# File 01: Series, DataFrame and Selection

Phase 2 · Pandas + Data Engineering

**Setup used in every notebook**
```python
import pandas as pd
import numpy as np
```

**Table used in this file**
```python
orders = pd.DataFrame({
    "order_id": [101, 102, 103, 104, 105],
    "customer": ["Asha", "Bala", "Chitra", "Dev", "Asha"],
    "amount":   [250, 400, 150, 600, 300],
    "city":     ["Pune", "Delhi", "Pune", "Mumbai", "Delhi"],
})
print(orders)
#    order_id  customer  amount    city
# 0       101      Asha     250    Pune
# 1       102      Bala     400   Delhi
# 2       103    Chitra     150    Pune
# 3       104       Dev     600  Mumbai
# 4       105      Asha     300   Delhi
```

---

## 1. What is Pandas

- **Pandas** is a Python library to work with table-like data (rows and columns).
- **Pandas = NumPy + labels.** Every row and every column has a name.
- Think of it as an Excel sheet inside Python.
- Real data (CSV files, SQL tables, API results) almost always looks like a table.

---

## 2. Series (one labelled column)

**Definition**
- A **Series** is a **1D array with a label (index) on every value**.
- It is like one Excel column.
- It holds a NumPy array inside, **but it also carries the labels**. That is the big difference from a plain NumPy array.

**Syntax**
```python
pd.Series(data, index=labels)
```

**Example**
```python
marks = pd.Series([80, 65, 92], index=["Ravi", "Sita", "Amit"])
print(marks["Sita"])    # 65
print(marks.values)     # [80 65 92]
print(marks.index)      # Index(['Ravi', 'Sita', 'Amit'], dtype='object')
print(marks * 2)
# Ravi    160
# Sita    130
# Amit    184
# dtype: int64
```

**From a dict (keys become the index)**
```python
pd.Series({"Ravi": 80, "Sita": 65})
# Ravi    80
# Sita    65
# dtype: int64
```

**Key points**
- Without `index=...`, the labels are 0, 1, 2, ...
- Maths works on the whole Series at once (vectorization), like NumPy.

> **Interview point:** *Series vs NumPy array?* A Series has an **index and aligns by label**. An ndarray only has positions.

---

## 3. DataFrame (the table)

**Definition**
- A **DataFrame** is a **2D table** with row labels (index) and column names.
- **Each column is a Series.** A DataFrame is many Series sharing one index.
- Each column can have a different type (text, numbers, dates).

**Syntax**
```python
pd.DataFrame(dict_of_lists)      # keys = column names
pd.DataFrame(list_of_dicts)      # each dict = one row
```

**List of dicts (each dict is one row)**
```python
rows = [{"name": "Ravi", "age": 20}, {"name": "Sita", "age": 21}]
print(pd.DataFrame(rows))
#    name  age
# 0  Ravi   20
# 1  Sita   21
```

**Basic attributes (NO brackets)**
```python
print(orders.shape)       # (5, 4)    -> (rows, columns)
print(orders.columns)     # Index(['order_id', 'customer', 'amount', 'city'], dtype='object')
print(orders.index)       # RangeIndex(start=0, stop=5, step=1)
print(orders.dtypes)
# order_id     int64
# customer    object
# amount       int64
# city        object
# dtype: object
```
- `object` means text. In newer Pandas (3.x) you may see `str`. Both mean text.

**Small extras**
```python
print(len(orders))                  # 5     (number of rows)
print(orders.size)                  # 20    (rows x columns)
print(orders.ndim)                  # 2     (always 2 for a DataFrame)
print(orders.columns.tolist())      # ['order_id', 'customer', 'amount', 'city']
```

> **Mistake to avoid: `orders.shape()` gives `TypeError: 'tuple' object is not callable`.**
> `shape` is an **attribute** (a ready value, it is already the tuple `(5, 4)`), so you must not add brackets.
> **Easy rule:** if it *does work* (head, info, describe, sample), it is a **method** and needs `()`. If it is *just a stored fact* (shape, columns, index, dtypes), it is an **attribute** and has **no** `()`.

---

## 4. First look at a dataset

On every new dataset, run these first.

| Command | What it shows |
|---|---|
| `df.head(n)` | first n rows (default 5) |
| `df.tail(n)` | last n rows |
| `df.sample(n)` | n random rows |
| `df.shape` | (rows, columns) |
| `df.info()` | columns, types, non-null count per column |
| `df.describe()` | count, mean, std, min, quartiles, max of numeric columns |

```python
print(orders.head(2))
#    order_id customer  amount   city
# 0       101     Asha     250   Pune
# 1       102     Bala     400  Delhi

print(orders.tail(1))
#    order_id customer  amount   city
# 4       105     Asha     300  Delhi
```

**`info()`**
```python
orders.info()
# RangeIndex: 5 entries, 0 to 4
# Data columns (total 4 columns):
#  #   Column    Non-Null Count  Dtype
# ---  ------    --------------  -----
#  0   order_id  5 non-null      int64
#  1   customer  5 non-null      object
#  2   amount    5 non-null      int64
#  3   city      5 non-null      object
```
**Read it for:** number of rows, any column whose non-null count is less than the rows (missing values), and wrong types.

> **Mistake to avoid: `print(orders.info())` prints an extra `None` at the end.**
> `info()` prints the report by itself and returns nothing. `print(...)` then prints that "nothing". **Just write `orders.info()`.** The same is true for any method that prints by itself.

**`describe()`**
```python
print(orders.describe().round(2))
#        order_id  amount
# count      5.00    5.00
# mean     103.00  340.00
# std        1.58  171.03
# min      101.00  150.00
# 25%      102.00  250.00
# 50%      103.00  300.00
# 75%      104.00  400.00
# max      105.00  600.00
```
- It shows **only numeric columns**. Here `customer` and `city` are text, so they are skipped.
- `50%` is the median.
- **Trap:** `order_id` appears too, because it is a number. **But the mean or std of an ID is meaningless.** An ID is a label, not a quantity. Always ask "does this number make sense to add or average?" before trusting `describe()`.

**Counting unique values**
```python
print(orders["customer"].nunique())              # 4
print(orders["customer"].unique().tolist())      # ['Asha', 'Bala', 'Chitra', 'Dev']
```

> **Interview point:** *What do you do first on a new dataset?* `head`, `shape`, `info`, `describe`. They give a quick picture of size, types, missing values and the numeric range.

---

## 5. Reading and writing CSV

**Syntax**
```python
df.to_csv("file.csv", index=False)
df = pd.read_csv("file.csv")
```

```python
orders.to_csv("orders.csv", index=False)
orders = pd.read_csv("orders.csv")
```

**What happens if you forget `index=False`?**
```python
orders.to_csv("orders.csv")            # index written as a first column
print(pd.read_csv("orders.csv").head(1))
#    Unnamed: 0  order_id  customer  amount   city
# 0           0       101      Asha     250   Pune
```
- The row numbers 0, 1, 2... were saved as a **column with no name**. When you read the file back, Pandas calls it **`Unnamed: 0`**.
- It is a useless extra column. **Use `index=False` unless the index really means something.**

---

## 6. Selecting columns

**Syntax**
```python
df["col"]             # one column  -> Series
df[["col1", "col2"]]  # many columns -> DataFrame (DOUBLE brackets)
```

```python
print(orders["city"])
# 0      Pune
# 1     Delhi
# 2      Pune
# 3    Mumbai
# 4     Delhi
# Name: city, dtype: object

print(orders[["customer", "amount"]])
#   customer  amount
# 0     Asha     250
# 1     Bala     400
# 2   Chitra     150
# 3      Dev     600
# 4     Asha     300

print(type(orders["city"]))       # <class 'pandas.Series'>
print(type(orders[["city"]]))     # <class 'pandas.DataFrame'>
print(orders["amount"].mean())    # 340.0
```

**Key points**
- **One bracket gives a Series. A list inside the brackets gives a DataFrame.**
- `orders[["city"]]` is still a table, just with one column.
- A wrong column name gives `KeyError`.

**Why `orders["city"]` is safer than `orders.city`**
- `orders.city` works only when the column name is a simple word.
- It **fails when the name clashes with a built-in method**. For example, a column called `count` is read as `df.count`, which is the **method** `count()`, not your column.
- It also fails when the name has a space (`"order id"`).
- Square brackets work for every name, so **always use `df["col"]`**.

---

## 7. Selecting rows: `loc` and `iloc` (very important)

**Story:** think of a hostel.
- **`loc` = the name tag.** You ask for a person **by label**.
- **`iloc` = the seat number.** You ask **by position** (0, 1, 2...).

With the default index 0, 1, 2... the labels and positions look the same, and that is why people get confused.

**Syntax**
```python
df.loc[row_label, col_label]      # by LABEL
df.iloc[row_pos, col_pos]         # by POSITION (like NumPy)
```

| | `loc` | `iloc` |
|---|---|---|
| Uses | labels and column names | integers only |
| Slice end | **included** | **excluded** |

**iloc**
```python
print(orders.iloc[3, 2])        # 600           (row position 3, column position 2)
print(orders.iloc[1:4])         # positions 1, 2, 3  -> 3 rows
#    order_id customer  amount    city
# 1       102     Bala     400   Delhi
# 2       103   Chitra     150    Pune
# 3       104      Dev     600  Mumbai
print(orders.iloc[:3, [0, 2]])  # first 3 rows, columns at position 0 and 2
#    order_id  amount
# 0       101     250
# 1       102     400
# 2       103     150
```

**loc**
```python
print(orders.loc[3, "amount"])  # 600
print(orders.loc[1:3])          # labels 1, 2 AND 3 -> 3 rows (end included)
print(orders.loc[0:1])          # labels 0 and 1   -> 2 rows
```
> `iloc[1:3]` gives **2 rows** (positions 1, 2). `loc[1:3]` gives **3 rows** (labels 1, 2, 3). **To get exactly 2 rows with `loc`, write `loc[0:1]`.**

**Using a column as the index with `set_index`**
```python
orders3 = orders.set_index("order_id")      # order_id becomes the row label
print(orders3.loc[103])                     # the whole row of order 103
# customer  Chitra
# amount       150
# city        Pune
# Name: 103, dtype: object

print(orders3.loc[104, "amount"])           # 600
```

> **Mistake to avoid (label vs position):** after `set_index("order_id")`, the labels are 101, 102, 103, 104, 105, **but the positions are still 0 to 4**.
> - To get order **104** you must use the **label**: `orders3.loc[104, "amount"]` gives 600.
> - `orders3.iloc[4]` is **position 4**, which is order **105**, not 104. It also returns the whole row, not just the amount.
>
> **Rule: if you are thinking of a name or ID, use `loc`. If you are thinking of "the 5th row", use `iloc`.**

> **Mistake to avoid: `iloc` never takes a name.** `orders.iloc["Asha"]` is an error because `iloc` only takes integers.
> To find Asha by name, make `customer` the index and use `loc`:
> ```python
> by_name = orders.set_index("customer")
> by_name.loc["Asha"]
> ```
> **Careful:** Asha appears **twice** in `customer`, so this returns a small table with both of her rows, not a single row. A label does not have to be unique. (`orders.iloc[0]` would give only the first row, which is position-based and not a search by name.)

- To go back to the normal 0, 1, 2... index, use `orders3.reset_index()`.

> **Interview point:** *loc vs iloc?* `loc` is label-based and **includes** the slice end. `iloc` is position-based and **excludes** the slice end.

---

## 8. Series maths aligns by label (and NaN makes it float)

```python
s1 = pd.Series([10, 20, 30], index=["a", "b", "c"])
s2 = pd.Series([1, 2, 3], index=["b", "c", "d"])
print(s1 + s2)
# a     NaN
# b    21.0
# c    32.0
# d     NaN
# dtype: float64
```
- Pandas adds **by label, not by position**. Only `b` and `c` exist in both, so only those get added.
- Labels missing from one side (`a` and `d`) become **NaN** (a missing value).
- **Why the dtype is float64:** `NaN` is a float value, and a normal integer column cannot hold it. So Pandas changes the **whole** Series to float, and that is why you see `21.0`, not `21`.
- Missing values are handled fully in File 03.

---

## Quick Revision

- **Series** = 1D with labels. **DataFrame** = 2D table, and each column is a Series.
- `shape`, `columns`, `index`, `dtypes` are **attributes (no brackets)**. `head()`, `tail()`, `info()`, `describe()`, `sample()` are **methods (brackets)**.
- `info()` prints by itself, so don't wrap it in `print()`. `describe()` shows only numeric columns, and IDs are numeric too, so don't trust their mean.
- `to_csv("f.csv", index=False)` avoids the extra `Unnamed: 0` column.
- `df["a"]` gives a Series. `df[["a", "b"]]` gives a DataFrame. Prefer brackets over `df.a`.
- `loc` = labels, end **included**. `iloc` = positions, end **excluded**. After `set_index`, use `loc` for IDs.
- Series maths aligns by label. Missing labels give `NaN`, and `NaN` turns the dtype into float.

---

## Video resources (free)

- **Corey Schafer: "Python Pandas Tutorial (Part 2): DataFrame and Series Basics - Selecting Rows and Columns"** (English). It covers Series and DataFrame, selecting columns, and `loc` / `iloc` with row and column slicing. Search the exact title on YouTube.
- **"Python Pandas Tutorial in Hindi"** (the "Machine Learning Hands-on Python Course in Hindi" playlist). Part 2 covers the Series, Part 3 the DataFrame, Part 4 `read_csv`, and Part 15 `loc` and `iloc`. Search the playlist name on YouTube.