# File 02: Filtering, Sorting and New Columns

Phase 2 · Pandas + Data Engineering

**Tables used in this file**
```python
import pandas as pd
import numpy as np

sales = pd.DataFrame({
    "order_id": [1, 2, 3, 4, 5, 6, 7, 8],
    "customer": ["Asha", "Bala", "Chitra", "Dev", "Asha", "Esha", "Bala", "Dev"],
    "city":     ["Pune", "Delhi", "Pune", "Mumbai", "Delhi", "Pune", "Mumbai", "Delhi"],
    "qty":      [2, 1, 5, 3, 4, 2, 6, 1],
    "price":    [100, 400, 50, 200, 75, 300, 40, 500],
})

emp = pd.DataFrame({
    "emp_id": [1, 2, 3, 4, 5, 6, 7],
    "name":   ["Anil", "Bhavna", "Chetan", "Divya", "Eshan", "Farah", "Gopal"],
    "dept":   ["IT", "HR", "IT", "Sales", "Sales", "IT", "HR"],
    "salary": [50000, 40000, 65000, 45000, 52000, 70000, 38000],
    "years":  [2, 5, 8, 3, 6, 10, 1],
})
```

---

## The most important rule of this file (read first)

> **Most Pandas methods do NOT change the table. They return a NEW table.**
> This covers `sort_values`, `reset_index`, `rename`, `drop`, `nlargest`, `map`, `apply`, `query`, filters, and more.
>
> A method on its own line, with no `=` and no `print(...)`, **does nothing you can keep.**

```python
top = emp.sort_values("salary", ascending=False)
top.reset_index(drop=True)                 # WRONG: result is thrown away, `top` is unchanged
print(top[["name", "salary"]].head(2))
#      name  salary
# 5   Farah   70000
# 2  Chetan   65000          <- index labels are still 5 and 2, NOT 0 and 1

top = top.reset_index(drop=True)           # RIGHT: assign it back
print(top[["name", "salary"]].head(2))
#      name  salary
# 0   Farah   70000
# 1  Chetan   65000
```
- **Fix pattern:** `x = x.method(...)` to keep it, or chain it: `emp.sort_values(...).head(3).reset_index(drop=True)`.
- A mistake made in practice: `reset_index` was applied to the **whole table** on a separate line, and the 3-row result was never renumbered. Always put `reset_index` **on the result you want to renumber**.

> **Notebook tip:** in a Jupyter cell, only the **last line** shows its value automatically. A bare expression in the middle (like `emp.shape` or a `map(...)`) shows nothing. Use `print(...)` for every line you want to see.

---

## 1. Boolean filtering (the mask)

**Definition**
- A **mask** is a Series of `True`/`False`, one value per row.
- `df[mask]` keeps only the rows where the mask is `True`.
- Story: a mask is a **stencil**. You lay it over the table and only the `True` rows show through.

**Syntax**
```python
mask = df["col"] > value
df[mask]
df[df["col"] > value]        # same thing in one line
```

```python
mask = sales["qty"] > 2
print(mask.tolist())
# [False, False, True, True, True, False, True, False]

print(sales[mask])
#    order_id  customer    city  qty  price
# 2         3    Chitra    Pune    5     50
# 3         4       Dev  Mumbai    3    200
# 4         5      Asha   Delhi    4     75
# 6         7      Bala  Mumbai    6     40
```
- Comparison operators: `==`, `!=`, `>`, `<`, `>=`, `<=`.
- The original index (2, 3, 4, 6) is kept. Pandas does not renumber.

**Combining conditions**

| Meaning | Symbol |
|---|---|
| AND | `&` |
| OR | `\|` |
| NOT | `~` |

```python
# IT AND salary above 55000
x = emp[(emp["dept"] == "IT") & (emp["salary"] > 55000)]
print(len(x), x["name"].tolist())          # 2 ['Chetan', 'Farah']

# Asha OR Dev
print(len(sales[(sales["customer"] == "Asha") | (sales["customer"] == "Dev")]))   # 4

# NOT Mumbai
print(len(sales[~(sales["city"] == "Mumbai")]))      # 6
```

**Why brackets are a must (precedence)**
- In Python, `&` is stronger than `==` and `>`, so it runs **first**.
- `emp["dept"] == "IT" & emp["salary"] > 55000` is read as `"IT" & emp["salary"]` first. That mixes text and numbers, so it **raises an error** (a `TypeError`). It does not just give a wrong answer.
- **Put every condition in its own brackets.**
- Use `&`, `|`, `~`. Do **not** use `and`, `or`, `not`. They give `ValueError: truth value of a Series is ambiguous`.

> **Read the numbers in the question.** If the question says "above 55000", use 55000. A threshold like 50000 can give the same count by luck and still be wrong.

---

## 2. `isin`, `between`, `query`, and `loc` with a mask

**Syntax**
```python
df["col"].isin([v1, v2])             # True if the value is in the list
df["col"].between(low, high)         # True if low <= value <= high (both ends included)
df.query("condition as a string")
df.loc[mask, ["col1", "col2"]]       # filter rows AND choose columns
```

```python
# isin: the value must match one of the list items (shorter than many "or"s)
print(emp[emp["dept"].isin(["HR", "Sales"])]["name"].tolist())
# ['Bhavna', 'Divya', 'Eshan', 'Gopal']

# between: a RANGE, both ends included
print(emp[emp["years"].between(3, 6)]["name"].tolist())
# ['Bhavna', 'Divya', 'Eshan']

# query: write the filter like a sentence
print(sales.query("city == 'Delhi' and qty == 1")["order_id"].tolist())    # [2, 8]

min_qty = 3
print(sales.query("qty > @min_qty")["order_id"].tolist())                  # [3, 5, 7]   (@ uses a Python variable)

# loc with a mask: rows from the mask, columns by name
print(emp.loc[emp["years"] >= 5, ["name", "salary"]])
#      name  salary
# 1  Bhavna   40000
# 2  Chetan   65000
# 4   Eshan   52000
# 5   Farah   70000
```
**Key points**
- **`isin` = exact matches from a list** (any type). **`between` = a continuous range** (numbers, dates).
- Inside `query`, text values go in quotes: `'Pune'`. Reading the question's wording matters: Delhi and qty 1 means `city == 'Delhi' and qty == 1`.
- **"Show only name and salary" means you must choose the columns** with `loc[mask, ["name", "salary"]]`. Returning all columns does not answer it.

---

## 3. Sorting

**Syntax**
```python
df.sort_values("col")                                    # small to large
df.sort_values("col", ascending=False)                   # large to small
df.sort_values(["col1", "col2"], ascending=[True, False])
df.nlargest(n, "col")      /     df.nsmallest(n, "col")
df.reset_index(drop=True)                                # renumber 0, 1, 2...
```

```python
print(emp.sort_values("salary", ascending=False)[["name", "salary"]].head(3))
#      name  salary
# 5   Farah   70000
# 2  Chetan   65000
# 4   Eshan   52000

# sort by qty high to low; for the same qty, price low to high
print(sales.sort_values(["qty", "price"], ascending=[False, True])[["qty", "price"]].head(3))
#    qty  price
# 6    6     40
# 2    5     50
# 4    4     75

# nsmallest = "sort ascending, then head" in one step
print(emp.nsmallest(2, "salary")[["name", "salary"]])
#      name  salary
# 6   Gopal   38000
# 1  Bhavna   40000
```

**Key points**
- **Sorting does not change the original table.** `emp.sort_values("salary")` leaves `emp` as it was. Keep it with `emp = emp.sort_values(...)`.
- After sorting, the index is jumbled (5, 2, 4...). Renumber the **result** with `.reset_index(drop=True)`. `drop=True` throws away the old numbers instead of saving them as a column.
- `ascending=[False, True]` is a list with one True/False per sort column.

**`tolist()` works on a Series, not on a DataFrame**
```python
print(emp.nsmallest(2, "salary")["name"].tolist())    # ['Gopal', 'Bhavna']   (one column = Series)
# emp.nsmallest(2, "salary").tolist()                 # ERROR: a DataFrame has no tolist()
```
Pick **one column first** (a Series), then use `.tolist()`.

---

## 4. New columns

**Syntax**
```python
df["new"] = df["a"] * df["b"]
df["new"] = np.where(condition, value_if_true, value_if_false)
df["new"] = np.select([cond1, cond2], [val1, val2], default=val3)
df.loc[mask, "col"] = value                       # change only some rows
```

```python
# maths on whole columns
sales["amount"] = sales["qty"] * sales["price"]
print(sales[["order_id", "qty", "price", "amount"]].head(3))
#    order_id  qty  price  amount
# 0         1    2    100     200
# 1         2    1    400     400
# 2         3    5     50     250

# np.where: two choices
sales["size"] = np.where(sales["amount"] >= 400, "big", "small")
print(sales["size"].tolist())
# ['small', 'big', 'small', 'big', 'small', 'big', 'small', 'big']
```
**Note:** if the result is just True/False, you do not need `np.where`. `sales["qty"] > 3` is already a True/False Series. `np.where(sales["qty"] > 3, True, False)` gives the same thing with extra work.

**np.select: three or more choices**
```python
conditions = [emp["years"] >= 8, emp["years"] >= 3]
choices = ["senior", "mid"]
emp["level"] = np.select(conditions, choices, default="junior")
print(emp["level"].tolist())
# ['junior', 'mid', 'senior', 'mid', 'mid', 'senior', 'junior']
```
- `np.select` checks conditions **in order, left to right, and the first `True` wins**. The later ones are skipped for that row.
- That is why `years >= 8` comes **before** `years >= 3`. If you swapped them, a person with 10 years would match `>= 3` first and become `"mid"`.

**Change only some rows (`loc` assignment)**
```python
emp["bonus"] = emp["salary"] // 10                    # // = whole-number division
emp.loc[emp["dept"] == "HR", "bonus"] = 0             # HR gets 0
print(emp["bonus"].tolist())
# [5000, 0, 6500, 4500, 5200, 7000, 0]
```
- Writing to a column name that does not exist **creates** it. If it exists, it is **overwritten**.
- Use `df.loc[mask, "col"] = value`. Avoid `df[mask]["col"] = value`, which may change only a temporary copy.

---

## 5. `map` and `apply`

**Syntax**
```python
df["col"].map({old: new, ...})        # swap values using a dictionary
df["col"].apply(function)             # run a function on every value
df.apply(function, axis=1)            # run a function on every ROW
```

```python
# map: dictionary lookup; a value NOT in the dictionary becomes NaN
print(emp["dept"].map({"HR": "Human Resources", "Sales": "Sales", "IT": "Information Technology"}).tolist())
# ['Information Technology', 'Human Resources', 'Information Technology', 'Sales', 'Sales',
#  'Information Technology', 'Human Resources']

print(emp["dept"].map({"IT": "Information Technology"}).tolist())
# ['Information Technology', nan, 'Information Technology', nan, nan, 'Information Technology', nan]

# apply with your own function
def tag(q):
    return "bulk" if q >= 4 else "normal"

print(sales["qty"].apply(tag).tolist())
# ['normal', 'normal', 'bulk', 'normal', 'bulk', 'normal', 'bulk', 'normal']

# apply with a lambda (a small one-line function)
print(sales["qty"].apply(lambda q: q * 2).tolist())        # doubled
# [4, 2, 10, 6, 8, 4, 12, 2]

# apply on each row: the function receives one whole row
print(sales.apply(lambda row: row["customer"] + "-" + row["city"], axis=1).tolist())
# ['Asha-Pune', 'Bala-Delhi', 'Chitra-Pune', 'Dev-Mumbai', 'Asha-Delhi', 'Esha-Pune', 'Bala-Mumbai', 'Dev-Delhi']
```
**Key points**
- `map` = swap with a dictionary. `apply` = run a function.
- **`axis=1` only decides what the function receives: a whole row (`axis=1`) or a whole column (`axis=0`, the default for a DataFrame).** It is **not** the reason `apply` is slow. (A Series has no `axis`; it gives one value at a time.)
- **Why `apply` is slow:** it calls a Python function **once per value**, in a Python loop. A vectorized operation runs once, in fast compiled code, over the whole column.
- **Read the operation in the question.** "Doubled" is `q * 2`. Squaring (`q ** 2`) is a different thing, even though 2 gives 4 in both.

```python
print((emp["salary"] * 2).tolist())          # the vectorized way (use this, not apply)
# [100000, 80000, 130000, 90000, 104000, 140000, 76000]
```

> **Interview point:** *When should you avoid `apply`?* When a vectorized operation (`+`, `*`, `np.where`, `np.select`) can do the same job. Vectorized code is much faster than a Python loop.

---

## 6. `rename`, `drop`, `copy`

**Syntax**
```python
df.rename(columns={"old": "new"})
df.drop(columns=["col1", "col2"])         # remove columns
df.drop(index=[0, 1])                     # remove rows by label
new_df = df[["a", "b"]].copy()            # an independent copy
```

```python
e = emp[["emp_id", "name", "dept", "salary", "years"]].copy()
print(e.shape)                                   # (7, 5)

e.rename(columns={"years": "experience"})        # result thrown away: e did NOT change
print(e.columns.tolist())
# ['emp_id', 'name', 'dept', 'salary', 'years']

e = e.rename(columns={"years": "experience"})    # assigned: e changes
e = e.drop(columns=["emp_id"])                   # assigned: e changes
print(e.columns.tolist())
# ['name', 'dept', 'salary', 'experience']
print(e.shape)                                   # (7, 4)
```
**Key points**
- Same rule as the start of this file: **assign it back to keep the change.**
- `.copy()` makes a table that is independent of the original. Use it when you take part of a table and plan to change it. (The deeper reason, `SettingWithCopyWarning`, is in File 11.)
- `drop` needs `columns=` for columns and `index=` for rows. A wrong name gives `KeyError`.
- `shape` counts **all** current columns. If you added columns earlier (like `level` and `bonus`), the shape includes them.

---

## Quick Revision

- **Mask** = True/False per row. `df[mask]` keeps the `True` rows.
- Use `&`, `|`, `~` with **brackets around each condition**. Without brackets, `&` runs first and you get an error.
- `isin` = exact match from a list. `between` = range, both ends included. `query("...")` is a sentence-style filter. `loc[mask, [cols]]` filters rows and picks columns.
- `sort_values`, `nlargest`, `nsmallest` return a **new** sorted table. Renumber the **result** with `reset_index(drop=True)`.
- `tolist()` works on a **Series**, not on a DataFrame. Pick one column first.
- New column: `df["new"] = ...`. Two choices use `np.where`. Many choices use `np.select` (**first True wins**, so order matters). Some rows use `loc[mask, "col"] = value`.
- `map` swaps values with a dict (missing keys give `NaN`). `apply` runs a function. `axis=1` = one row at a time. Avoid `apply` when a vectorized way exists.
- **Methods return a new table. Assign it back (`x = x.method()`) or chain it, or the change is lost.**
- In a notebook, use `print(...)` for every line you want to see.

---

## Video resources (free)

- **Corey Schafer, Pandas series (English):** Part 4 "Filtering - Using Conditionals to Filter Rows and Columns" (masks, `&`, `|`, `~`, `isin`, `between`).
- **Part 5** "Updating Rows and Columns - Modifying Data Within DataFrames" (changing values, `loc` assignment, `apply`, `map`).
- **Part 6** "Add/Remove Rows and Columns From DataFrames" (new columns, `drop`, `rename`).
- **Part 7** "Sorting Data" (`sort_values`, multiple columns, `nlargest`).
- Search each exact title on YouTube.