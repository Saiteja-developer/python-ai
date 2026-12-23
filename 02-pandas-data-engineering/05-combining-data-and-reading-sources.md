# File 05: Combining Tables and Reading Sources

**Phase 2, File 05** · Practice notebook: `05-combining-data-and-reading-sources.ipynb`
Needs: File 03 (clean keys) and File 04 (groupby).
Next: File 06 (validation and EDA), then File 07 (Project 1).

> Outputs were run on **Pandas 3.0.5**. Parquet needs the extra library `pyarrow`, which was not installed where these examples were run, so the parquet part is explained but not run.

---

## 0. The Big Picture

Real data lives in **several tables and files**. Two jobs:

1. **Combine** tables: `merge` (side by side, matched by a key), `concat` (stacked), `join` (merge on the index).
2. **Read and write** other sources: more CSV options, big files in pieces, JSON, SQL, Excel, Parquet, APIs.

The rule from the earlier files still applies: every result is a **new object**. Keep it with `x = ...`.

We use two sets of tables.

```python
import pandas as pd
import numpy as np

# Set 1: the cleaned orders from File 03 and a customer list
customers = pd.DataFrame({
    "customer": ["Asha", "Bala", "Chitra", "Dev", "Farah", "Hina", "Ivan"],
    "segment":  ["Gold", "Silver", "Silver", "Gold", "Bronze", "Bronze", "Gold"],
})
df = pd.read_csv("orders_clean.csv", parse_dates=["order_date"])
small = df[["order_id", "customer", "city", "total"]]

# Set 2: tiny tables from the quiz
orders = pd.DataFrame({"oid": [1, 2, 3, 4], "cid": ["c1", "c2", "c2", "c9"], "amt": [100, 200, 50, 70]})
cust   = pd.DataFrame({"cid": ["c1", "c2", "c3"], "name": ["Asha", "Bala", "Chitra"]})
```
On purpose: Esha and Gopal have orders but **no customer card**; Ivan has a card but **no orders**. In Set 2, `c9` has an order but no customer, and `c3` has a customer but no order.

---

## 1. merge (the SQL JOIN of Pandas)

**Story.** Two paper lists: order slips (with a customer id) and customer cards (with the name). You match each slip to a card **by the id**. That is a join, and in Pandas it is `merge`.

**Syntax**
```
left.merge(right, on="key", how="inner")
left.merge(right, left_on="a", right_on="b", how="left")     # key has different names
left.merge(right, on="key", how="outer", indicator=True)     # adds a _merge column
left.merge(right, on="key", validate="m:1")                  # check the key relationship
```

| SQL | Pandas | Keeps |
|---|---|---|
| `INNER JOIN` | `how="inner"` | Only keys found in **both** tables |
| `LEFT JOIN` | `how="left"` | **All rows of the left**, plus matches (no match gives NaN) |
| `RIGHT JOIN` | `how="right"` | All rows of the right, plus matches |
| `FULL OUTER JOIN` | `how="outer"` | All rows of both (the union of left and right) |

```python
for how in ["inner", "left", "right", "outer"]:
    print(how, orders.merge(cust, on="cid", how=how).shape)
# inner (3, 4)    left (4, 4)    right (4, 4)    outer (5, 4)
```
Read the numbers (this was Quiz Q1):
- **inner = 3:** `c1`, `c2`, `c2`. The order of `c9` has no customer, and customer `c3` has no order, so both are dropped.
- **left = 4:** all 4 orders. The order of `c9` stays with `name = NaN`.
- **right = 4:** all 3 customers; `c2` appears twice because it has 2 orders, and `c3` stays with `oid = NaN`.
- **outer = 5:** everything from both. **`outer` has more rows than `left` because it also keeps the right-only row (`c3` / Chitra, who has no order).** Your line "outer is the union of the left and right join" says the same.

### 1.1 `indicator=True`: where did each row come from?
```python
print(orders.merge(cust, on="cid", how="outer", indicator=True))
#    oid cid    amt    name      _merge
# 0  1.0  c1  100.0    Asha        both
# 1  2.0  c2  200.0    Bala        both
# 2  3.0  c2   50.0    Bala        both
# 3  NaN  c3    NaN  Chitra  right_only
# 4  4.0  c9   70.0     NaN   left_only
```
`_merge` says `both`, `left_only` or `right_only`. `oid` turned into float because of the NaN (File 01).

### 1.2 Finding rows with no match
```python
both = orders.merge(cust, on="cid", how="left")
print(both[both["name"].isna()])
#    oid cid  amt name
# 3    4  c9   70  NaN
```
**Filter first, choose columns last.** To see only some columns: `both[both["name"].isna()][["oid", "cid"]]`.

Mistakes to avoid (these came up in practice):
- **`both["name"] == np.nan`** matches nothing, because NaN never equals anything (File 03). Use `isna()`.
- Put the **filter first**: `m[m["segment"].isna()][["order_id", "customer"]]`. Choosing columns first and then filtering by a column you dropped gives an error.
- On the orders data the same idea finds the two orders without a card:
```python
m = small.merge(customers, on="customer", how="left")
print(m[m["segment"].isna()][["order_id", "customer"]])
#    order_id customer
# 5         6     Esha
# 9        10    Gopal
```

### 1.3 groupby after a merge: keep the NaN group
`groupby` **drops rows whose key is NaN** by default. After a left merge, those are exactly the rows with no match, so they vanish from the report.
```python
print(m.groupby("segment")["total"].sum())                 # Esha's 600 is missing
# Bronze     540.0
# Gold      1400.0
# Silver     640.0

print(m.groupby("segment", dropna=False)["total"].sum())   # dropna=False keeps the NaN group
# Bronze     540.0
# Gold      1400.0
# Silver     640.0
# NaN        600.0
```
Use `dropna=False` whenever missing keys matter.

### 1.4 Different key names, and clashing column names
```python
c2 = customers.rename(columns={"customer": "name"})
small.merge(c2, left_on="customer", right_on="name", how="left")     # both key columns stay: drop one with .drop(columns="name")
```
If the key has the **same name** in both tables, `on="key"` is shorter, and (as in your Q2) `left_on="cid", right_on="cid"` also works but is not needed.

If both tables have a non-key column with the same name (like `city`), Pandas adds `_x` and `_y`. Choose your own endings with `suffixes`:
```python
small.merge(c3, on="customer", how="left").columns.tolist()
# ['order_id', 'customer', 'city_x', 'total', 'segment', 'city_y']
small.merge(c3, on="customer", how="left", suffixes=("_order", "_home")).columns.tolist()
# ['order_id', 'customer', 'city_order', 'total', 'segment', 'city_home']
```

### 1.5 The danger: duplicate keys (explained step by step)
A merge matches **every** left row with **every** right row that has the same key. If the right table has a key **twice**, each matching left row is **copied twice**.

```python
cust_dup = pd.concat([cust, pd.DataFrame({"cid": ["c1"], "name": ["Asha B"]})], ignore_index=True)
print(cust_dup)
#   cid    name
# 0  c1    Asha
# 1  c2    Bala
# 2  c3  Chitra
# 3  c1  Asha B          <- c1 is in the customer list TWICE

print(orders.merge(cust_dup, on="cid", how="left"))
#    oid cid  amt    name
# 0    1  c1  100    Asha
# 1    1  c1  100  Asha B       <- order 1 appears twice
# 2    2  c2  200    Bala
# 3    3  c2   50    Bala
# 4    4  c9   70     NaN

print(orders.merge(cust_dup, on="cid", how="left").shape)    # (5, 4)    4 orders became 5 rows
```
There is **no error** and the report looks normal. But the sales of order 1 are now counted twice. This is how wrong totals reach reports.

**The safety check: `validate`.** `validate="m:1"` means "**m**any rows on the left, **1** row on the right for each key". If the right table breaks that, Pandas stops:
```python
orders.merge(cust_dup, on="cid", how="left", validate="m:1")
# MergeError: Merge keys are not unique in right dataset; not a many-to-one merge
```
Other values: `"1:1"`, `"1:m"`, `"m:m"`.

**Always compare row counts before and after a merge.** (Quiz Q4: the answer was **5 rows**, and the argument is **`validate="m:1"`**.)

> **Interview:** "Why did my row count change after a merge?" Duplicate keys in one table (one-to-many repeats rows), or `inner` dropping unmatched rows. Use `validate=` and compare shapes.

### 1.6 Another danger: keys that look the same but are not
`"Asha "` (with a space) does not match `"Asha"`. The merge silently gives NaN. This is File 03 again: **strip and fix the case of key columns before merging.**
```python
# customers has "Asha " (trailing space): unmatched orders = 4   (Asha x2, Esha, Gopal)
# after customers["customer"].str.strip():     unmatched orders = 2   (Esha, Gopal)
```

---

## 2. concat and join

`merge` matches rows by a key. `concat` just **stacks** tables, like putting February's slips under January's.

**Syntax**
```
pd.concat([t1, t2])                          # stack rows (axis=0)
pd.concat([t1, t2], ignore_index=True)       # renumber the index 0, 1, 2, ...
pd.concat([t1, t2], axis=1)                  # side by side, matched by index
t1.join(t2)                                  # merge on the INDEX (a shortcut)
```
```python
jan = pd.DataFrame({"oid": [1, 2], "amt": [100, 200]})
feb = pd.DataFrame({"oid": [3], "amt": [50]})

print(pd.concat([jan, feb]).index.tolist())                      # [0, 1, 0]   the index repeats
print(pd.concat([jan, feb], ignore_index=True).index.tolist())   # [0, 1, 2]
```
**Quiz Q3, the bug:** `all_orders.reset_index(drop=True)` returns a new table that was **not kept**, so the printed index stayed `[0, 1, 0]`. Two fixes: assign it (`all_orders = all_orders.reset_index(drop=True)`), or, better, **`pd.concat([jan, feb], ignore_index=True)`**, which renumbers while stacking (you chose this one, with the reset line removed).

Columns are matched **by name**. A column missing in one table becomes NaN:
```python
a = pd.DataFrame({"x": [1, 2]})
b = pd.DataFrame({"x": [9], "z": [7]})
print(pd.concat([a, b], ignore_index=True))
#    x    z
# 0  1  NaN
# 1  2  NaN
# 2  9  7.0
```
`axis=1` puts tables side by side, matched by row label. `join` is a left merge **on the index**:
```python
small.set_index("customer").join(customers.set_index("customer")).head(3)
#           order_id   city  total segment
# customer
# Asha             1   Pune  200.0    Gold
# Bala             2  Delhi  400.0  Silver
# Chitra           3   Pune    NaN  Silver
```

> **Interview:** "`merge` vs `concat`?" `merge` combines tables **side by side by matching keys** (like SQL JOIN). `concat` **stacks** tables (like SQL UNION ALL) or places them side by side by index.

---

## 3. Reading and Writing Sources

### 3.1 More `read_csv` options
**Syntax**
```
pd.read_csv("f.csv", usecols=["a", "b"])             # read only these columns
pd.read_csv("f.csv", nrows=100)                      # read only the first 100 rows
pd.read_csv("f.csv", dtype={"id": "string"})         # force a type (IDs stay text, leading zeros are kept)
pd.read_csv("f.csv", sep=";")                        # a different separator
pd.read_csv("f.csv", skiprows=1)                     # skip junk lines at the top
pd.read_csv("f.csv", header=None, names=["a", "b"])  # the file has no header row
pd.read_csv("f.csv", parse_dates=["d"], na_values=["-"])
```
```python
print(pd.read_csv("orders_clean.csv", usecols=["order_id", "city", "total"], nrows=3))
#    order_id   city  total
# 0         1   Pune  200.0
# 1         2  Delhi  400.0
# 2         3   Pune    NaN
```
`usecols` and `dtype` also **save memory** on big files.

### 3.2 Files bigger than memory: `chunksize`
**Story.** Instead of loading a 5 GB file, you read it **a few thousand rows at a time**, use each piece, and throw it away.

**Syntax**
```
for chunk in pd.read_csv("big.csv", usecols=["amt"], chunksize=100000):
    ...                       # chunk is a normal small DataFrame
```
```python
total = 0
sizes = []
for chunk in pd.read_csv("orders_clean.csv", chunksize=4):
    sizes.append(len(chunk))
    total += chunk["total"].sum()
print(sizes, total)       # [4, 4, 3] 3180.0
```
This works for **sums, counts and filters** (each piece gives a partial answer you add up). It does not work directly for things that need all rows at once, like a median.

**Quiz Q5.** Your loop was right (`total = 0`, add `chunk["amt"].sum()` in the loop). Two key words in the question were missed: **"reading only that column"** needs `usecols=["amt"]`, and **"pieces of 100000 rows"** needs `chunksize=100000`:
```python
total = 0
for chunk in pd.read_csv("big.csv", usecols=["amt"], chunksize=100000):
    total += chunk["amt"].sum()
print(total)
```
`usecols` means Pandas never loads the other columns, which saves a lot of memory.

### 3.3 JSON (nested data)
APIs return JSON: dictionaries inside dictionaries, and lists. `pd.DataFrame(data)` leaves the inner parts as raw dictionaries, so use **`pd.json_normalize`**.

**Syntax**
```
pd.json_normalize(data)                                    # flatten nested dictionaries
pd.json_normalize(data, record_path="items", meta=["id"])  # one row per item in a list
pd.read_json(io.StringIO(text))                            # simple JSON text to a table
df.to_json(orient="records")                               # table to JSON text
```
```python
data = [
    {"id": 1, "user": {"name": "Asha", "city": "Pune"},  "items": [{"sku": "pen", "qty": 2}, {"sku": "book", "qty": 1}]},
    {"id": 2, "user": {"name": "Bala", "city": "Delhi"}, "items": [{"sku": "bag", "qty": 4}]},
]
print(pd.json_normalize(data))
#    id                                   items user.name user.city
# 0   1  [{'sku': 'pen', 'qty': 2}, {'sku': ...      Asha      Pune
# 1   2                  [{'sku': 'bag', 'qty': 4}]      Bala     Delhi

print(pd.json_normalize(data, record_path="items", meta=["id", ["user", "name"]]))
#     sku  qty id user.name
# 0   pen    2  1      Asha
# 1  book    1  1      Asha
# 2   bag    4  2      Bala
```
- Nested dictionaries become **`user.name`**-style columns. (Quiz Q6: `pd.json_normalize([{"id": 1, "user": {"name": "Asha"}}])` gives the columns **`id`** and **`user.name`**.)
- **`record_path="items"`** makes **one row per item** (a list becomes rows).
- **`meta=[...]`** copies parent fields onto each row. A nested field is written as a list: `["user", "name"]`.

### 3.4 Light topics

**SQL** (`sqlite3` is built into Python):
```python
import sqlite3
conn = sqlite3.connect(":memory:")                       # a temporary database in memory
df.drop(columns=["order_date"]).to_sql("orders", conn, index=False)    # DataFrame -> SQL table
print(pd.read_sql("SELECT city, SUM(total) AS revenue FROM orders GROUP BY city ORDER BY revenue DESC", conn))
#       city  revenue
# 0    Delhi   1290.0
# 1     Pune    800.0
# 2   Mumbai    640.0
# 3  Unknown    450.0
conn.close()
```
`read_sql(query, connection)` turns the result of a SQL query into a DataFrame. With MySQL you use another connection (for example from SQLAlchemy), and the same `read_sql` call.

**Excel** (needs `openpyxl`):
```python
df[["order_id", "city", "total"]].to_excel("o.xlsx", index=False, sheet_name="orders")
print(pd.read_excel("o.xlsx", sheet_name="orders").head(2))
#    order_id   city  total
# 0         1   Pune  200.0
# 1         2  Delhi  400.0
```

**Parquet** (needs `pyarrow`):
```python
df.to_parquet("orders.parquet", index=False)
back = pd.read_parquet("orders.parquet", columns=["order_id", "total"])    # reads only these columns
```
- Parquet stores **column types** (dates stay dates), is **compressed**, and is **fast when you need only some columns**. CSV is plain text with no types. Data teams usually keep processed data as Parquet.
- **`ImportError`** on these lines is **not a code mistake**: `pyarrow` is not installed. Install it in the notebook with `%pip install pyarrow` and restart the kernel. A very new Python version may not have a `pyarrow` build yet; if the install fails, skip parquet and save CSV (fine for Project 1).

**API to DataFrame** (needs internet):
```python
import requests
r = requests.get("https://jsonplaceholder.typicode.com/users", timeout=10)
r.raise_for_status()                      # a failed request (status 4xx or 5xx) becomes an error you can see
users = pd.json_normalize(r.json())
```
`timeout=10` stops waiting after 10 seconds, so your program never hangs forever.

### 3.5 When is Pandas not enough?
When the data does not fit in memory even with `usecols`, `dtype` and `chunksize`, or the work is too slow. The next tools are **DuckDB** (SQL on files), **Polars** (a faster DataFrame library) and **Spark** (many machines). For now, know the names and when to reach for them.

---

## 4. Project 1 dataset (to confirm)

Project 1 needs **several related tables**, so you practise merges. Suggested: the **Olist Brazilian E-Commerce dataset** on Kaggle (`olistbr/brazilian-ecommerce`): about **100,000 orders** from 2016 to 2018 in **9 CSV files** (orders, order items, payments, reviews, customers, sellers, products, geolocation, category-name translation).
Planned tables for Project 1: `orders`, `order_items`, `customers`, `products`, `order_payments`.
Decision pending: to be confirmed after File 05.

---

## Quick Revision

- **merge:** `left.merge(right, on="key", how=...)`. `inner` = in both, `left` = all left rows, `right` = all right rows, `outer` = everything (the union).
- **indicator=True** adds `_merge` (`both`, `left_only`, `right_only`). Find unmatched rows with `isna()`, never `== np.nan`.
- **Filter first, choose columns last:** `m[m["col"].isna()][["a", "b"]]`.
- **groupby drops NaN keys.** Use `dropna=False` to keep them.
- **Duplicate keys copy rows.** Compare row counts before and after. `validate="m:1"` raises `MergeError` when the right table has repeated keys.
- **Clean the key columns** (strip spaces, same case) before merging.
- **Different key names:** `left_on` and `right_on`. **Same extra column name:** `suffixes=("_a", "_b")`.
- **concat:** stacks rows; use **`ignore_index=True`** (a bare `reset_index(drop=True)` must be assigned). `axis=1` goes side by side. **join** = merge on the index.
- **read_csv:** `usecols`, `nrows`, `dtype`, `sep`, `skiprows`, `header=None, names=`.
- **chunksize:** read big files in pieces, add up partial answers; pair it with `usecols`. Read the question's key words (which column, how many rows).
- **JSON:** `json_normalize` flattens (`user.name`); `record_path` makes one row per list item; `meta` copies parent fields.
- **Light:** `read_sql` (with `sqlite3`), `read_excel` (`openpyxl`), parquet (`pyarrow`, keeps types), API with `requests` (`timeout`, `raise_for_status`).
- **Not enough Pandas?** DuckDB, Polars, Spark.

---

## Video Resources (free, to recall the topic if you forget)

Search these titles on YouTube (a title may differ slightly).
- **Corey Schafer, "Pandas Tutorial" series, Part 11** (working with different data sources: CSV, JSON, Excel, SQL): reading and writing, English.
- **Data School (Kevin Markham), "Easier data analysis with pandas" playlist:** short videos, one idea each, including reading files and combining tables.
- Search **"pandas merge vs join vs concat"** for a visual explanation of the join types with Venn diagrams (many creators cover it; pick any short one).