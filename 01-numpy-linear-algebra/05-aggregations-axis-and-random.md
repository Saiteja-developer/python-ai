# 05 - Aggregations, axis and Random (Final Notes)

Phase 1 : NumPy + Linear Algebra

```python
import numpy as np
```

# Part A: Aggregations and axis

---

## 1. What is an aggregation?

- **Aggregation** = squeezing many numbers into **one** number (a total, an average, the biggest).
- Two ways to write it: `np.sum(arr)` or `arr.sum()`. Both are the same.

**Syntax**

```python
np.sum(arr)      arr.sum()
np.mean(arr)     arr.mean()
np.min(arr)      arr.min()
np.max(arr)      arr.max()
np.median(arr)               # no arr.median() form
np.prod(arr)     arr.prod()  # multiply all items
```

```python
a = np.array([4, 8, 15, 16, 23, 42])

print(a.sum())           # 108
print(a.mean())          # 18.0
print(a.min())           # 4
print(a.max())           # 42
print(np.median(a))      # 15.5   -> average of the middle two (15 and 16)
print(np.array([1, 2, 3, 4]).prod())    # 24
```

- **Median** = the middle value when sorted. With an even count, it is the average of the two middle values.
- **`np.max(a)` vs `np.maximum(a, b)`:** `max` finds the biggest item **inside one array**. `maximum` compares **two arrays** item by item (File 04).

---

## 2. Variance and standard deviation

- **Variance** = the average of the squared distances from the mean. It tells how **spread out** the data is.
- **Standard deviation (std)** = the square root of the variance.

```python
x = np.array([2, 4, 4, 4, 5, 5, 7, 9])

print(x.mean())    # 5.0
print(x.var())     # 4.0
print(x.std())     # 2.0
```

### ddof (important for interviews)

- `np.std` divides by **n** by default (`ddof=0`, "population").
- For a **sample** you divide by **n - 1**: `ddof=1`.
- Dividing by a **smaller** number gives a **bigger** result, so the `ddof=1` answer is larger.

```python
print(x.std())           # 2.0
print(x.std(ddof=1))     # about 2.138   -> a little bigger
```

- Pandas `.std()` uses `ddof=1` by default. NumPy uses `ddof=0`. The same data can give different answers.

---

## 3. axis (the key idea)

**Story:** think of a **table of marks**. Rows are students, columns are subjects.
- **axis=0** means "go **down** the rows", so you get **one answer per column**.
- **axis=1** means "go **across** the columns", so you get **one answer per row**.

**Syntax:** `arr.sum(axis=0)`, `arr.mean(axis=1)`

```python
m = np.array([[1, 2, 3],
              [4, 5, 6]])         # shape (2, 3)

print(m.sum())            # 21         -> no axis: everything into one number
print(m.sum(axis=0))      # [5 7 9]    -> column totals
print(m.sum(axis=1))      # [ 6 15]    -> row totals

print(m.mean())           # 3.5        -> mean of everything
print(m.mean(axis=0))     # [2.5 3.5 4.5]
print(m.mean(axis=1))     # [2. 5.]
print(m.max(axis=0))      # [4 5 6]
print(m.min(axis=1))      # [1 4]
```

### How to choose the axis: ask "one answer per WHAT?"

- "Per **student**" (rows) means squeeze the columns, so use **`axis=1`**.
- "Per **subject**" (columns) means squeeze the rows, so use **`axis=0`**.
- **No axis = one number for the whole array.** This is the common slip: forgetting `axis` when the question says "per ...".

```python
marks = np.array([[70, 80, 90, 60],      # student 1
                  [50, 60, 70, 80],      # student 2
                  [90, 85, 75, 95]])     # student 3     shape (3, 4)

print(marks.sum(axis=1))       # [300 260 345]            -> total PER STUDENT
print(marks.mean(axis=0))      # [70.  75.  78.33 78.33]  -> average PER SUBJECT
print(marks.max(axis=1))       # [90 80 95]               -> highest PER STUDENT
print(marks.sum())             # 905                      -> one number (everything)
print(marks.mean())            # 75.41...                 -> one number (everything)
```

**Shape rule (easy to remember):** *the axis you name disappears from the shape.*

| Array shape | Call | Result shape |
|---|---|---|
| `(2, 3)` | `sum(axis=0)` | `(3,)` |
| `(2, 3)` | `sum(axis=1)` | `(2,)` |
| `(3, 4)` | `sum(axis=1)` | `(3,)` |
| `(4, 7)` | `sum(axis=1)` | `(4,)` |

**For 3D** the same rule works:

```python
x3 = np.arange(24).reshape(2, 3, 4)
print(x3.sum(axis=0).shape)    # (3, 4)
print(x3.sum(axis=1).shape)    # (2, 4)
print(x3.sum(axis=2).shape)    # (2, 3)
```

- `axis=-1` means the **last** axis.

---

## 4. keepdims

- `keepdims=True` keeps the axis as size **1**, so the shape stays 2D.

```python
print(m.sum(axis=1))                   # [ 6 15]       shape (2,)
print(m.sum(axis=1, keepdims=True))
# [[ 6]
#  [15]]                               shape (2, 1)
```

- You will use this in **broadcasting** (File 06), for example to divide each row by its own total.

---

## 5. argmax and argmin (position of the biggest/smallest)

- `max` gives the **value**. `argmax` gives the **index** of that value.

```python
a = np.array([3, 9, 2, 9, 5])

print(a.max())       # 9
print(a.argmax())    # 1   -> first position of the max
print(a.argmin())    # 2

m = np.array([[1, 2, 3],
              [4, 5, 6]])
print(m.argmax(axis=1))    # [2 2]      -> best column in each row
print(m.argmax(axis=0))    # [1 1 1]    -> best row in each column
print(m.argmax())          # 5          -> position in the flattened array
```

- If the max appears twice, `argmax` returns the **first** one.
- **Mistake to avoid:** the function form needs the array. `np.argmax(axis=1)` is an error. Write `np.argmax(m, axis=1)` or `m.argmax(axis=1)`.

**Example: best day for each shop**

```python
sales = np.array([[5, 9, 3],      # shop 1
                  [7, 2, 8]])     # shop 2       shape (2, 3)
print(sales.argmax(axis=1))       # [1 2]   -> shop 1 best on day 1, shop 2 on day 2
```

> **Why this matters:** in ML, `argmax` turns model scores into a predicted class.

---

## 6. sort and argsort

| Function | Returns |
|---|---|
| `np.sort(a)` | A **sorted copy** |
| `a.sort()` | Sorts **in place** (returns `None`) |
| `np.argsort(a)` | The **indexes** that would sort `a` |

```python
a = np.array([7, 3, 9, 1, 5])

print(np.sort(a))              # [1 3 5 7 9]
print(np.sort(a)[::-1])        # [9 7 5 3 1]   -> descending
print(np.argsort(a))           # [3 1 4 0 2]   -> index of 1, then 3, 5, 7, 9
print(a[np.argsort(a)])        # [1 3 5 7 9]
```

**Sort a 2D array along an axis:**

```python
c = np.array([[9, 1],
              [3, 7]])
print(np.sort(c, axis=1))     # [[1 9] [3 7]]   -> each row sorted
print(np.sort(c, axis=0))     # [[3 1] [9 7]]   -> each column sorted
```

- Default is `axis=-1` (each row).

**Top-k pattern (very common):**

```python
scores = np.array([55, 80, 42, 91, 60])
names = np.array(["A", "B", "C", "D", "E"])

top3 = np.argsort(scores)[::-1][:3]
print(top3)                   # [3 1 4]        -> indexes of the 3 highest
print(scores[top3])           # [91 80 60]
print(names[scores.argmax()])         # D       -> the topper
print(names[np.argsort(scores)[:2]])  # ['C' 'A']   -> the 2 lowest scorers
```

- `argsort(...)[::-1]` reverses to **descending**. `[:k]` keeps the first `k`.

---

## 7. any, all and counting

| Function | Meaning |
|---|---|
| `np.any(cond)` | Is **at least one** True? |
| `np.all(cond)` | Are **all** True? |
| `(cond).sum()` | **Counts** the True items |
| `(cond).mean()` | **Fraction** that is True |

```python
a = np.array([3, 9, 2, 5])

print((a > 8).any())      # True    -> 9 is above 8
print((a > 1).all())      # True
print((a > 3).all())      # False

print((a > 3).sum())      # 2       -> True counts as 1
print((a > 3).mean())     # 0.5     -> half the items
print(np.count_nonzero(a > 3))    # 2   -> same count
```

- **Trick:** `True` is 1 and `False` is 0, so `sum` counts and `mean` gives the fraction.

```python
s = np.array([55, 80, 42, 91, 60])
print((s >= 60).sum())            # 3       -> how many passed
print((s >= 60).mean() * 100)     # 60.0    -> percentage who passed
print(np.all(s > 40))             # True    -> everyone is above 40
```

- With `axis`:

```python
m = np.array([[1, 2, 3], [4, 5, 6]])
print((m > 3).any(axis=1))    # [False  True]
```

---

## 8. cumsum, cumprod and diff

- `cumsum` = **running total**. `diff` = **difference between neighbours**.

```python
a = np.array([1, 2, 3, 4])

print(np.cumsum(a))     # [ 1  3  6 10]
print(np.cumprod(a))    # [ 1  2  6 24]

sales = np.array([100, 150, 120, 200])
print(np.cumsum(sales))     # [100 250 370 570]   -> cumulative sales
print(np.diff(sales))       # [ 50 -30  80]       -> day-to-day change

m = np.array([[1, 2, 3], [4, 5, 6]])
print(m.cumsum(axis=1))
# [[ 1  3  6]
#  [ 4  9 15]]
```

- `diff` gives **one fewer** item than the input.

---

## 9. unique, percentile and NaN-safe functions

### np.unique

- Finds the different values (sorted). Add `return_counts=True` to count them.

```python
y = np.array([1, 0, 2, 1, 1, 0])

print(np.unique(y))                                # [0 1 2]
vals, counts = np.unique(y, return_counts=True)
print(vals)      # [0 1 2]
print(counts)    # [2 3 1]      -> 0 appears 2 times, 1 appears 3 times, 2 appears once
```

- It is used all the time to see the classes in a dataset and how often each appears.

### np.percentile and np.quantile

- **Percentile** = the value below which that percent of the data falls. `50` is the median.

**Syntax:** `np.percentile(arr, q)` with q from 0 to 100, or `np.quantile(arr, p)` with p from 0 to 1.

```python
a = np.array([10, 20, 30, 40, 50])

print(np.percentile(a, 50))      # 30.0    -> median
print(np.percentile(a, 25))      # 20.0
print(np.percentile(a, 90))      # 46.0    -> between 40 and 50
print(np.quantile(a, 0.25))      # 20.0    -> same as percentile 25
```

### NaN problem

- A single `nan` ("not a number", a missing value) ruins normal aggregations. It does **not** give an error and does **not** give `None`. It gives `nan`.

```python
d = np.array([1, np.nan, 3])

print(np.mean(d))        # nan
print(np.sum(d))         # nan
print(np.nansum(d))      # 4.0
print(np.nanmean(d))     # 2.0

z = np.array([4.0, np.nan, 8.0])
print(np.nanmean(z))     # 6.0
```

- The `nan` versions (`nansum`, `nanmean`, `nanmax`, `nanmin`) **ignore** the missing values.

---

# Part B: Random numbers

---

## 10. Why random numbers?

- Used to **make test data**, **shuffle data**, **split data into train and test**, and **initialise model weights**.

---

## 11. The generator (`default_rng`) and seeds

**Story:** a **seed** is like a starting page of a "random" book. The same seed gives the **same numbers every time**, so your results can be **repeated** (reproducible).

**Syntax**

```python
rng = np.random.default_rng(seed)
```

```python
rng = np.random.default_rng(42)
print(rng.random(3))      # [0.77395605 0.43887844 0.85859792]
```

- Run it again with `default_rng(42)` and you get the **same three numbers**.
- A **different seed** gives different numbers.
- **Without a seed**, the numbers change on every run.

```python
r1 = np.random.default_rng(5)
r2 = np.random.default_rng(5)
r3 = np.random.default_rng(6)

print(np.array_equal(r1.random(4), r2.random(4)))    # True    -> same seed
r1 = np.random.default_rng(5)
print(np.array_equal(r1.random(4), r3.random(4)))    # False   -> different seed
```

### Generator is not a Python generator

- NumPy's object is called a `Generator`, but it is **not** the Python `yield` kind of generator from Phase 0.
- It is an object with methods (`.random()`, `.integers()`, ...) that produce random numbers. The name is the same, but they are different things.

---

## 12. Common random functions

| Method | Gives | Syntax |
|---|---|---|
| `rng.random(size)` | Decimals from **0 up to 1** (1 not included) | `rng.random(5)` |
| `rng.integers(low, high, size)` | Whole numbers, **high is NOT included** | `rng.integers(1, 7, size=5)` |
| `rng.normal(mean, std, size)` | Bell-curve numbers | `rng.normal(50, 10, 1000)` |
| `rng.choice(a, size, replace)` | Picks from `a` | `rng.choice(arr, 3)` |
| `rng.shuffle(arr)` | Shuffles `arr` **in place** | `rng.shuffle(arr)` |
| `rng.permutation(n)` | A shuffled `0 ... n-1` | `rng.permutation(10)` |

```python
rng = np.random.default_rng(1)

print(rng.integers(1, 10, size=3))    # 3 numbers from 1 to 9  (10 is NOT possible)
print(rng.random((2, 3)).shape)       # (2, 3)

data = rng.normal(50, 10, 1000)
print(data.mean())                    # close to 50
print(data.std())                     # close to 10
```

### choice: replace=True vs replace=False

- `replace=True` (default): the **same item can be picked again**.
- `replace=False`: **no repeats**, every pick is different.

```python
names = np.array(["Asha", "Ravi", "Mia", "Leo", "Zoe"])
print(rng.choice(names, 3, replace=False))    # 3 different names
print(rng.choice(names, 3, replace=True))     # 3 names, repeats possible
```

### shuffle (changes the original)

```python
arr = np.arange(5)
rng.shuffle(arr)
print(arr)                            # the numbers 0-4 in a random order
```

- `shuffle` changes the **same array**. `permutation(n)` gives a **new** shuffled array.
- **`integers` stops before `high`**, like `arange`.

**Roll a die 600 times:**

```python
rolls = rng.integers(1, 7, size=600)
faces, counts = np.unique(rolls, return_counts=True)
print(faces)     # [1 2 3 4 5 6]
print(counts)    # six numbers, each near 100
```

---

## 13. Train / test split (key ML pattern)

- **Step 1:** shuffle the **indexes** `0 ... n-1`.
- **Step 2:** the first 80% are train indexes, the rest are test indexes.
- **Step 3:** use the indexes to pick the data.

```python
rng = np.random.default_rng(3)
idx = rng.permutation(10)             # shuffled 0..9
n_train = int(0.8 * 10)               # 8

train_idx = idx[:n_train]
test_idx = idx[n_train:]
print(len(train_idx), len(test_idx))  # 8 2

data = np.arange(100, 110)            # [100 101 ... 109]
train_data = data[train_idx]          # indexes -> actual data
test_data = data[test_idx]
print(train_data.shape, test_data.shape)    # (8,) (2,)
```

- **`idx[:8]` holds indexes, not data.** Use `data[train_idx]` to get the data.
- **Mistake to avoid:** do **not** name a variable `id`. `id` is a Python built-in function, and your variable would hide it. Use `idx` or `perm`.
- Using a seed makes the **same split every run**.

**Old style you will see in tutorials:**

| Old | Modern |
|---|---|
| `np.random.seed(42)` | `rng = np.random.default_rng(42)` |
| `np.random.rand(3)` | `rng.random(3)` |
| `np.random.randint(1, 7, 5)` | `rng.integers(1, 7, 5)` |
| `np.random.randn(3)` | `rng.standard_normal(3)` |

- **Prefer `default_rng`.** The old style still works, but it uses one hidden global generator, which is harder to control.

---

## Quick Revision

- **Aggregations:** `sum`, `mean`, `min`, `max`, `median`, `std`, `var`, `prod`.
- **`np.std` divides by n** (`ddof=0`). **`ddof=1`** divides by n - 1 and gives a **bigger** result.
- **axis:** ask "one answer per WHAT?" Per row means `axis=1`. Per column means `axis=0`. **No axis = one number.**
- **The named axis disappears from the shape.**
- `keepdims=True` keeps the axis as size 1.
- **`argmax` / `argmin`** give positions. The function form needs the array: `np.argmax(m, axis=1)`.
- `np.sort` copies. `a.sort()` is in place. `argsort` gives indexes. **Top-k:** `np.argsort(a)[::-1][:k]`.
- **`(cond).sum()`** counts. **`(cond).mean()`** gives the fraction.
- `cumsum` = running total. `diff` = difference between neighbours (one fewer item).
- `np.unique(a, return_counts=True)` gives classes and counts.
- `np.percentile(a, q)`, q from 0 to 100. `np.quantile(a, p)`, p from 0 to 1.
- **A `nan` makes `mean` and `sum` give `nan`.** Use `nanmean` and `nansum`.
- **Seed** = repeatable randomness. Same seed gives the same numbers. Different seed gives different numbers.
- `rng.integers(1, 10)` gives 1 to 9. **High is excluded.**
- `replace=True` can repeat. `replace=False` cannot.
- **Train/test split:** `rng.permutation(n)`, slice the indexes, then `data[train_idx]`.
- Don't name a variable `id`. NumPy's `Generator` is not a Python generator.

---

## Video resources (if you forget this file)

Why this file: your axis choice was the most repeated weak spot, so a short visual refresher is worth it.

| Video | Language | What it contains |
|---|---|---|
| NumPy axis (Hindi), in the playlist "Data Analysis and Visualization in Hindi" | Hindi | How axis=0 and axis=1 work with sum and mean, with small examples. |
| "Complete Numpy Tutorial In Hindi" (channel: codeitup, 22 videos) | Hindi | Full NumPy basics in order; use it to revisit aggregations. |
| "Numpy Tutorial in Hindi" (channel: CodeWithHarry) | Hindi | Beginner-friendly NumPy walkthrough. |
| Official guide: numpy.org/doc/stable/user/absolute_beginners.html | English | Written reference, free, always correct. |

Note: I could not open the exact YouTube links, so search the title plus the channel name. The first result is normally the right one.