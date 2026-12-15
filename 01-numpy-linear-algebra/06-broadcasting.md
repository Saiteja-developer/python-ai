# 06 - Broadcasting (Final Notes)

Phase 1 : NumPy + Linear Algebra

```python
import numpy as np
```

---

## 1. What is broadcasting?

**Story:** you have a photo (a big array) and one small sticker (a small array). Instead of printing 1000 copies of the sticker, NumPy **virtually stretches** the sticker to fit the photo. **No copies are made.**

- **Broadcasting** = NumPy's rule for doing math between arrays of **different shapes**, by stretching the smaller one.
- The simplest case is an array with a **single number**:

```python
a = np.array([1, 2, 3])
print(a + 10)          # [11 12 13]   -> the 10 is "stretched" to [10 10 10]
```

---

## 2. A row added to every row

```python
m = np.array([[1, 2, 3],
              [4, 5, 6]])            # shape (2, 3)
r = np.array([10, 20, 30])           # shape (3,)

print(m + r)
# [[11 22 33]
#  [14 25 36]]
```

- `r` is **stretched down** to match both rows:

```
 m (2,3)         r (3,) stretched to (2,3)
 [1  2  3]       [10 20 30]
 [4  5  6]   +   [10 20 30]     <- same row repeated (virtually)
```

---

## 3. The 3 broadcasting rules (memorise this)

To combine two shapes, NumPy compares them **from the RIGHT side**:

1. **Line up** the shapes on the right.
2. If one shape is shorter, **pad it with 1s on the LEFT**.
3. For each position: the two numbers must be **equal**, or **one of them must be 1**. Otherwise it is an **error**.

The result shape takes the **bigger** number at each position.

**Worked example 1:** `(2, 3)` with `(3,)`

```
 (2, 3)
 (   3)   -> pad left with 1 -> (1, 3)
 ------
 (2, 3)   3 vs 3: equal, ok.   2 vs 1: one is 1, ok.   Result (2, 3)
```

**Worked example 2:** `(3, 1)` with `(1, 4)`

```
 (3, 1)
 (1, 4)
 ------
 (3, 4)   3 vs 1: ok.   1 vs 4: ok.   Result (3, 4)
```

**Worked example 3 (error):** `(2, 3)` with `(2,)`

```
 (2, 3)
 (   2)   -> pad left -> (1, 2)
 ------
 3 vs 2: not equal, neither is 1 -> ERROR
```

**Worked example 4 (longer shapes):** `(8, 1, 6, 1)` with `(7, 1, 5)`

```
 (8, 1, 6, 1)
 (   7, 1, 5)   -> pad left -> (1, 7, 1, 5)
 ------------
 (8, 7, 6, 5)   every position has an equal pair or a 1
```

**Quick table**

| Shapes | Works? | Result |
|---|---|---|
| `(2, 3)` and `(3,)` | Yes | `(2, 3)` |
| `(4, 3)` and `(4,)` | **Error** | 3 vs 4 |
| `(2, 3)` and `(2, 1)` | Yes | `(2, 3)` |
| `(4, 1)` and `(1, 5)` | Yes | `(4, 5)` |
| `(3, 1)` and `(3,)` | Yes | `(3, 3)` (surprising!) |
| `(6,)` and `(6, 1)` | Yes | `(6, 6)` |
| `(1,)` and `(3, 4)` | Yes | `(3, 4)` |
| `(5, 1, 4)` and `(3, 1)` | Yes | `(5, 3, 4)` |
| `(2, 1, 3)` and `(4, 1)` | Yes | `(2, 4, 3)` |
| `(2, 3)` and `(3, 2)` | **Error** | 2 vs 3 |
| `(5,)` and `(4,)` | **Error** | 5 vs 4 |

**Check a pair of shapes without making arrays:**

```python
print(np.broadcast_shapes((3, 1), (1, 4)))     # (3, 4)
# np.broadcast_shapes((2, 3), (3, 2))          # ValueError
```

---

## 4. Row vs column: fixing the error with newaxis

- A 1D array stretches **across** (as a row). To make it go **down** (a column), turn it into shape `(n, 1)`.
- `arr[:, np.newaxis]` gives `(n, 1)`, a **column** (one number per row).
- `arr[np.newaxis, :]` gives `(1, n)`, a **row**.

```python
c = np.array([100, 200])
print(c.shape)                     # (2,)
print(c[:, np.newaxis].shape)      # (2, 1)   -> NOT (1, 2)
print(c[np.newaxis, :].shape)      # (1, 2)
```

```python
m = np.array([[1, 2, 3],
              [4, 5, 6]])            # (2, 3)

# m + np.array([10, 20])    -> ValueError: operands could not be broadcast
#                              together with shapes (2,3) (2,)

print(m + np.array([10, 20, 30]))              # a row: added to EVERY row
# [[11 22 33]
#  [14 25 36]]

print(m + np.array([100, 200])[:, np.newaxis]) # a column: row 0 gets 100, row 1 gets 200
# [[101 102 103]
#  [204 205 206]]
```

---

## 5. Row + column makes a full table

```python
a = np.array([1, 2, 3])

print(a[:, np.newaxis] + a)       # (3,1) + (3,) -> (3,3)
# [[2 3 4]
#  [3 4 5]
#  [4 5 6]]

x = np.arange(1, 4)
print(x[:, np.newaxis] * x)       # multiplication table
# [[1 2 3]
#  [2 4 6]
#  [3 6 9]]
```

- A **column** `(3, 1)` and a **row** `(3,)` together make a `(3, 3)` grid. Each cell is one pair.

**Flowchart for `x[:, np.newaxis] * x`:**

```
 x          = [1 2 3]            shape (3,)
    |
    v   x[:, np.newaxis]
 column     = [[1],[2],[3]]      shape (3,1)
    |
    v   (3,1) * (3,)  -> pad (3,) to (1,3)
 stretch:   column -> 3 columns,  row -> 3 rows
    |
    v
 result     (3,3)  cell [i, j] = x[i] * x[j]
```

**Two different lengths** (a table of every pair):

```python
a = np.array([1, 2, 3])
b = np.array([10, 20])

print(a[:, np.newaxis] + b)       # (3,1) + (2,) -> (3,2)
# [[11 21]
#  [12 22]
#  [13 23]]

print(b[:, np.newaxis] * a)       # (2,1) * (3,) -> (2,3)
# [[10 20 30]
#  [20 40 60]]
```

- The column's length gives the **rows**. The row's length gives the **columns**.

---

## 6. Real use: per-column and per-row operations (the axis + broadcasting rule)

This is where `axis` (File 05) and broadcasting meet. Most mistakes happen here.

**The rule:**

| You want | Use | Shape you get | Broadcasts? |
|---|---|---|---|
| **One value per column** | `axis=0` | `(columns,)` | Yes, directly |
| **One value per row** | `axis=1` **with `keepdims=True`** | `(rows, 1)` | Yes, only with `keepdims` |

- `axis=0` gives a **row-shaped** result, which stretches **down** over the rows.
- `axis=1` gives a plain `(rows,)` result. It must be kept as a **column** `(rows, 1)` so it stretches **across** the columns.
- **Ask first: "one answer per WHAT?"** Per **column** means `axis=0`. Per **row** means `axis=1`.

**Cheat table** (for `X` with shape `(rows, columns)`):

| Goal | Code |
|---|---|
| Subtract each **column's** mean | `X - X.mean(axis=0)` |
| Subtract each **row's** mean | `X - X.mean(axis=1, keepdims=True)` |
| Divide each **column** by its max | `X / X.max(axis=0)` |
| Make each **row** sum to 1 | `X / X.sum(axis=1, keepdims=True)` |
| Make each **column** sum to 1 | `X / X.sum(axis=0)` |

**Example:**

```python
X = np.array([[1, 2, 3],
              [4, 5, 6]])            # (2, 3)

print(X - X.mean(axis=1, keepdims=True))
# [[-1.  0.  1.]
#  [-1.  0.  1.]]                    -> each row now has mean 0

print(X / X.max(axis=0))
# [[0.25 0.4  0.5 ]
#  [1.   1.   1.  ]]                 -> each column divided by its own max

print(np.round(X / X.sum(axis=1, keepdims=True), 2))
# [[0.17 0.33 0.5 ]
#  [0.27 0.33 0.4 ]]                 -> each row sums to 1
```

### Common mistakes with the axis

**1. Wrong axis gives an error** (non-square array):

```python
Y = np.ones((4, 3))
# Y / Y.max(axis=1)     -> (4,3) / (4,)  -> 3 vs 4 -> ValueError
# The fix for "divide each column by its max" is axis=0:   Y / Y.max(axis=0)
```

**2. Wrong axis gives a wrong answer, with NO error:**

```python
print(np.round(X / X.sum(axis=0, keepdims=True), 2))
# [[0.2  0.29 0.33]
#  [0.8  0.71 0.67]]       -> this makes each COLUMN sum to 1, not each row
```

- Both calls are valid, so NumPy does not warn you. **You must choose the axis correctly.**

**3. Forgetting `keepdims` for rows:**

```python
# X - X.mean(axis=1)      -> (2,3) - (2,)  -> ValueError
print(X - X.mean(axis=1, keepdims=True))     # works
```

### The silent trap (square arrays)

- With a **square** array, forgetting `keepdims` gives **no error, but a wrong answer**:

```python
S = np.array([[1, 3],
              [2, 6]])                 # (2, 2)

print(S / S.sum(axis=1, keepdims=True))   # correct
# [[0.25 0.75]
#  [0.25 0.75]]

print(S / S.sum(axis=1))                  # WRONG, but no error
# [[0.25  0.375]
#  [0.5   0.75 ]]                          -> divided each COLUMN by [4, 8]
```

- Why no error? `S.sum(axis=1)` is `[4, 8]` with shape `(2,)`. NumPy pads it to `(1, 2)`, a **row**, and divides each column by 4 and 8.

> **Interview point:** "Why use `keepdims=True`?" So the reduced result keeps its dimension and broadcasts against the original array in the correct direction. This pattern is used in **softmax** and **normalization**.

**Standardize columns** (a very common ML step):

```python
X = np.array([[1, 2],
              [3, 4],
              [5, 6]])                # (3, 2)

mean = X.mean(axis=0)                 # [3. 4.]
std = X.std(axis=0)
Z = (X - mean) / std
print(np.round(Z, 2))
# [[-1.22 -1.22]
#  [ 0.    0.  ]
#  [ 1.22  1.22]]
```

---

## 7. Pairwise tables (a first look at distance tables)

```python
a = np.array([1, 5, 9])          # 3 numbers
b = np.array([2, 6])             # 2 numbers

dist = np.abs(a[:, np.newaxis] - b)     # (3,1) - (2,) -> (3,2)
print(dist)
# [[1 5]
#  [3 1]
#  [7 3]]

print(a[:, np.newaxis] * b)             # product of every pair
# [[ 2  6]
#  [10 30]
#  [18 54]]
```

- Row `i`, column `j` = the pair `a[i]` and `b[j]`. This is the idea behind **distance matrices** in File 07.

---

## 8. broadcast_to and memory

- Broadcasting **does not copy** the small array. It reads the same data again and again.

```python
r = np.array([1, 2, 3])
b = np.broadcast_to(r, (2, 3))
print(b)
# [[1 2 3]
#  [1 2 3]]                      -> a read-only VIEW, no copy
```

---

## 9. tile and repeat (when you really need copies)

| Function | Does | Syntax |
|---|---|---|
| `np.tile` | Repeats the **whole array** | `np.tile(arr, reps)` |
| `np.repeat` | Repeats **each item** | `np.repeat(arr, n, axis=None)` |

```python
a = np.array([1, 2])

print(np.tile(a, 3))               # [1 2 1 2 1 2]
print(np.repeat(a, 3))             # [1 1 1 2 2 2]

print(np.tile(a, (2, 2)))
# [[1 2 1 2]
#  [1 2 1 2]]

m = np.array([[1, 2], [3, 4]])
print(np.repeat(m, 2, axis=0))
# [[1 2]
#  [1 2]
#  [3 4]
#  [3 4]]

print(np.repeat(m, 2, axis=1))
# [[1 1 2 2]
#  [3 3 4 4]]
```

### Broadcasting vs tile: when to use which

- `tile` and `repeat` **make real copies** (more memory and time). Broadcasting does not.
- **Use broadcasting whenever you can.** Example: `X - mean` is better than `X - np.tile(mean, (3, 1))`, which builds a full copy first.
- Use `tile` or `repeat` only when you **really need an actual, bigger, writable array**: for example, you will change its values, or another function needs the full array (a broadcast view is **read-only**).

---

## Quick Revision

- **Broadcasting** stretches the smaller array virtually. **No copy is made.**
- **3 rules:** align shapes on the **right**, pad missing dims with **1** on the left, each pair must be **equal or one of them 1**. The result takes the bigger number.
- `(2,3)` with `(3,)` works. `(2,3)` with `(2,)` is an **error**.
- `arr[:, np.newaxis]` gives `(n, 1)`, a **column**. `arr[np.newaxis, :]` gives `(1, n)`, a **row**.
- **Column + row makes a table:** `(3,1)` with `(2,)` gives `(3,2)`.
- **Per column:** `axis=0` (broadcasts directly). **Per row:** `axis=1` **with `keepdims=True`**.
- **Ask: "one answer per WHAT?"** The wrong axis can give an error (non-square) or a silent wrong answer (square or valid shapes).
- **Without `keepdims`, a square array gives a silent wrong answer.** A non-square array gives an error.
- Standardize columns: `(X - X.mean(axis=0)) / X.std(axis=0)`.
- `np.broadcast_shapes(s1, s2)` checks shapes. `np.broadcast_to` gives a read-only view.
- `np.tile` repeats the whole array. `np.repeat` repeats each item. Both **copy**, so prefer broadcasting.

---

## Video resources (if you forget this file)

Why this file: broadcasting scored 63%, and per-row operations with keepdims were the weak point.

| Video | Language | What it contains |
|---|---|---|
| "Numpy Array Broadcasting In Python Explained" (channel: mCoding) | English | The broadcasting rules, with the shape-matching idea shown step by step. |
| "NumPy operations on two or more array (Hindi)" in "Data Analysis and Visualization in Hindi" | Hindi | Operations between arrays of different shapes, explained in Hindi. |
| Official page: numpy.org/doc/stable/user/basics.broadcasting.html | English | The exact rules with diagrams; the best page to re-read before an exam or interview. |

Note: search the exact title plus the channel name on YouTube; I could not open these links directly.