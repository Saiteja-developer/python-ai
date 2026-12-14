# 02 - Indexing and Slicing (Final Notes)

Phase 1 : NumPy + Linear Algebra

```python
import numpy as np
```

---

## 1. Indexing (1D)

- Index starts at **0**. `-1` is the last item.

```python
a = np.array([10, 20, 30, 40, 50, 60])
print(a[0])     # 10
print(a[-1])    # 60
print(a[-2])    # 50
```

---

## 2. Slicing (1D)

**Syntax:** `arr[start:stop:step]` (**stop is excluded**)

```python
print(a[1:4])     # [20 30 40]
print(a[:3])      # [10 20 30]
print(a[-3:])     # [40 50 60]
print(a[::2])     # [10 30 50]
```

**Negative step** walks **backwards**, starting from the **last** item:

```python
print(a[::-1])    # [60 50 40 30 20 10]
print(a[::-2])    # [60 40 20]   -> not [50 30 10]
```

---

## 3. Indexing and slicing (2D)

**Syntax:** `arr[row, column]` and `arr[row_slice, column_slice]`. `:` means all.

```python
m = np.array([[1, 2, 3, 4],
              [5, 6, 7, 8],
              [9, 10, 11, 12]])

print(m[1, 2])        # 7
print(m[:, 3])        # [ 4  8 12]          -> last column
print(m[0:2, 1:3])    # [[2 3] [6 7]]
print(m[::2, ::2])    # [[ 1  3] [ 9 11]]   -> every 2nd row and column
print(m[1, 2:4])      # [7 8]
```

- **Row first, column second.**
- **Mistake to avoid:** `m[1][2:4, 0]`. After `m[1]` you have a 1D row, which cannot take two indexes. Write `m[1, 2:4]`.
- Prefer `m[r, c]` over `m[r][c]`.

---

## 4. Views vs copies (most important)

- **Slice = view.** It shares memory with the original.
- **Changing the slice changes the original.**

```python
a = np.array([10, 20, 30, 40, 50, 60])
b = a[1:4]
b[0] = 0
print(a)    # [10  0 30 40 50 60]   -> only ONE item changed (b[0] is a[1])
```

**Safe copy:**

```python
b = a[1:4].copy()
```

| Method | Returns |
|---|---|
| Slice `a[1:4]` | **View** (shares data) |
| Fancy index `a[[1, 2]]` | **Copy** |
| Boolean mask `a[a > 20]` | **Copy** |
| `.copy()` | **Copy** |

> **Interview point:** "Does a NumPy slice copy data?" No, it is a view. A Python list slice is a copy.

---

## 5. Assigning values

- A single value goes into **every** position of the slice.

```python
a = np.array([10, 20, 30, 40, 50])
a[1:3] = 0
print(a)    # [10  0  0 40 50]

m = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
m[1] = -1
print(m)    # [[ 1  2  3] [-1 -1 -1] [ 7  8  9]]
```

---

## 6. Boolean masking

**Syntax:** `arr[condition]`

```python
n = np.array([5, 12, 8, 20, 3])
print(n[n > 6])                 # [12  8 20]
print(n[n % 2 == 1])            # [5 3]
print(n[(n > 4) & (n < 13)])    # [ 5 12  8]
```

| Word | Symbol |
|---|---|
| and | `&` |
| or | `\|` |
| not | `~` |

- **Put every condition in brackets.** `&` is evaluated before `>` and `<`.
- `and` / `or` do not work on arrays.
- A mask on a **2D** array returns a **1D** array in row order:

```python
m = np.array([[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12]])
print(m[m > 6])    # [ 7  8  9 10 11 12]
```

**Replace values:**

```python
n2 = n.copy()
n2[n2 > 10] = 10
print(n2)    # [ 5 10  8 10  3]
```

---

## 7. np.where

**Syntax**

```python
np.where(condition)                      # positions
np.where(condition, if_true, if_false)   # needs all 3 arguments
```

```python
print(np.where(n > 6))               # (array([1, 2, 3]),)
print(np.where(n % 2 == 0, n, -1))   # [-1 12  8 20 -1]
```

- **Mistake to avoid:** `np.where(cond, x)` with 2 arguments is an error. Give 1 argument or 3.
- `np.where` **builds a new array**, so the original is untouched.

---

## 8. Fancy indexing

- Pass a **list of indexes** to pick exactly those items, in that order.

```python
a = np.array([10, 20, 30, 40, 50])
print(a[[0, 2, 4]])    # [10 30 50]
print(a[[4, 0]])       # [50 10]

m = np.array([[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12]])
print(m[[0, 2]])                  # [[ 1  2  3  4] [ 9 10 11 12]]   -> rows 0 and 2
print(m[[0, 2], [1, 3]])          # [ 2 12]   -> items (0,1) and (2,3)
print(m[[0, 1, 2], [0, 1, 2]])    # [ 1  6 11]   -> the diagonal
```

- Two lists pair up: `(r1, c1)`, `(r2, c2)`.
- **Fancy indexing returns a copy.**

---

## Quick Revision

- Slice = `arr[start:stop:step]`, stop excluded. **`[::-2]` starts from the last item.**
- 2D = `arr[row, column]`. Don't chain `m[1][...]` with 2 indexes.
- **Slice = view** (shares data). **Fancy index and mask = copy.**
- Mask: `arr[(cond1) & (cond2)]`, brackets always.
- `np.where(cond)` = positions. `np.where(cond, a, b)` = 3 arguments.
- `m[m > 6]` on 2D gives a 1D array.