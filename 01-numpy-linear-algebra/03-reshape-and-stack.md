# 03 - Reshape and Stack (Final Notes)

Phase 1 : NumPy + Linear Algebra

```python
import numpy as np
```

---

## 1. reshape

**Story:** you have 6 bricks. You can arrange them as 2 rows x 3 columns, or 3 rows x 2 columns. **Same bricks, different arrangement.** `reshape` does exactly this.

- `reshape` changes the **shape** without changing the **data**.
- **Rule: the product of the new shape must equal `size`.** (2 x 3 = 6, so 6 items can become 2 x 3.)
- Items are filled **row by row**.

**Syntax**

```python
arr.reshape(rows, cols)
np.reshape(arr, (rows, cols))
```

**Example**

```python
a = np.arange(1, 7)          # [1 2 3 4 5 6]

print(a.reshape(2, 3))
# [[1 2 3]
#  [4 5 6]]

print(a.reshape(3, 2))
# [[1 2]
#  [3 4]
#  [5 6]]

# a.reshape(4, 2)  -> ValueError: cannot reshape array of size 6 into shape (4,2)
```

---

## 2. The -1 trick

- `-1` means "**work out this number for me**".
- **Only ONE `-1` is allowed.** With two, NumPy cannot decide, so it raises an error.

```python
a = np.arange(1, 7)

print(a.reshape(2, -1).shape)     # (2, 3)   -> NumPy found 3
print(a.reshape(-1, 2).shape)     # (3, 2)   -> NumPy found 3
print(a.reshape(-1).shape)        # (6,)     -> flatten to 1D

# a.reshape(-1, -1)  -> ValueError: can only specify one unknown dimension
```

- If the unknown number does not divide evenly, it is also an error:

```python
b = np.arange(12)
print(b.reshape(-1, 6).shape)     # (2, 6)
# b.reshape(5, -1)  -> error, because 12 / 5 is not a whole number
```

---

## 3. reshape gives a view (not a copy)

- `reshape` usually returns a **view**, so the original and the new array **share data**.

```python
a = np.arange(1, 7)
r = a.reshape(2, 3)
r[0, 0] = 99

print(a)    # [99  2  3  4  5  6]   -> original changed
```

- Use `.copy()` if you need independent data: `a.reshape(2, 3).copy()`

---

## 4. flatten and ravel (2D to 1D)

| Method | Returns |
|---|---|
| `arr.flatten()` | A **copy** (original is safe) |
| `arr.ravel()` | A **view** when possible (original can change) |

**Syntax:** `arr.flatten()`, `arr.ravel()`

```python
m = np.array([[1, 2, 3],
              [4, 5, 6]])

print(m.flatten())    # [1 2 3 4 5 6]
print(m.ravel())      # [1 2 3 4 5 6]

f = m.flatten()
f[0] = 100
print(m[0, 0])        # 1     -> flatten is a copy, m is safe

r = m.ravel()
r[0] = 100
print(m[0, 0])        # 100   -> ravel is a view, m changed
```

---

## 5. Transpose (swap rows and columns)

**Syntax:** `arr.T` or `np.transpose(arr)`

```python
m = np.array([[1, 2, 3],
              [4, 5, 6]])     # shape (2, 3)

print(m.T)
# [[1 4]
#  [2 5]
#  [3 6]]                      # shape (3, 2)
```

- Row 0 becomes column 0.
- `.T` is a **view**.
- On a **1D** array, `.T` does nothing.

### reshape vs transpose (common confusion)

Both can give the same **shape**, but the **contents are different**:

```python
t = np.array([[1, 2],
              [3, 4],
              [5, 6]])                 # shape (3, 2)

print(t.T)
# [[1 3 5]
#  [2 4 6]]          -> rows and columns SWAPPED

print(t.reshape(2, 3))
# [[1 2 3]
#  [4 5 6]]          -> same items, read ROW BY ROW
```

- **`reshape` keeps the order** and only re-cuts the rows.
- **`.T` swaps rows and columns.**

> **Interview point:** "Is `reshape(3, 2)` the same as `.T` on a (2, 3) array?" No. `reshape` keeps the row-by-row order. `.T` swaps the axes.

---

## 6. Adding and removing a dimension

**Syntax**

```python
arr[:, np.newaxis]               # add a column axis
arr[np.newaxis, :]               # add a row axis
np.expand_dims(arr, axis=n)
arr.reshape(-1, 1)               # another way to make a column
arr.squeeze()                    # remove size-1 axes
```

```python
v = np.array([1, 2, 3])                  # shape (3,)

print(v[:, np.newaxis].shape)            # (3, 1)   -> a column
print(v[np.newaxis, :].shape)            # (1, 3)   -> a row
print(np.expand_dims(v, axis=1).shape)   # (3, 1)
print(v.reshape(-1, 1).shape)            # (3, 1)

s = np.zeros((1, 3, 1))
print(s.squeeze().shape)                 # (3,)
```

- `(3,)`, `(1, 3)` and `(3, 1)` are **three different shapes**.
- To make a **column** from a 1D array, use `v[:, np.newaxis]` or `v.reshape(-1, 1)`.
- You will need this in **broadcasting** (File 06).

---

## 7. concatenate (join along an existing axis)

**Syntax**

```python
np.concatenate((arr1, arr2), axis=0)
```

```python
x = np.array([1, 2, 3])
y = np.array([4, 5, 6])
print(np.concatenate((x, y)))       # [1 2 3 4 5 6]

A = np.array([[1, 2], [3, 4]])
B = np.array([[5, 6], [7, 8]])

print(np.concatenate((A, B), axis=0))
# [[1 2]
#  [3 4]
#  [5 6]
#  [7 8]]                            # shape (4, 2)  -> joined downwards

print(np.concatenate((A, B), axis=1))
# [[1 2 5 6]
#  [3 4 7 8]]                        # shape (2, 4)  -> joined sideways
```

### Shape rule (easy to remember)

- **The joining axis ADDS up. All other axes stay the same.**
- `A` is `(2, 3)` and `B` is `(2, 3)`:

| Call | New shape | Why |
|---|---|---|
| `concatenate((A, B), axis=0)` | `(4, 3)` | rows add: 2 + 2 |
| `concatenate((A, B), axis=1)` | `(2, 6)` | columns add: 3 + 3 |

- **All the other axes must match exactly**, or you get an error:

```python
P = np.zeros((2, 3))
Q = np.zeros((3, 3))
# np.concatenate((P, Q), axis=1)
# ValueError: all the input array dimensions except for the concatenation
#             axis must match exactly       (rows 2 vs 3 do not match)

print(np.concatenate((P, Q), axis=0).shape)   # (5, 3)   -> works, columns match
```

---

## 8. stack, vstack, hstack, column_stack

| Function | Does |
|---|---|
| `np.vstack` | Join **vertically** (like `axis=0`) |
| `np.hstack` | Join **horizontally** (like `axis=1`) |
| `np.stack` | Join along a **new axis** |
| `np.column_stack` | Put 1D arrays side by side as **columns** |

**Syntax**

```python
np.vstack((a, b))
np.hstack((a, b))
np.stack((a, b), axis=0)
np.column_stack((a, b))
```

```python
x = np.array([1, 2, 3])
y = np.array([4, 5, 6])

print(np.vstack((x, y)))
# [[1 2 3]
#  [4 5 6]]

print(np.hstack((x, y)))             # [1 2 3 4 5 6]

print(np.stack((x, y)))
# [[1 2 3]
#  [4 5 6]]                          # shape (2, 3)

print(np.stack((x, y), axis=1))
# [[1 4]
#  [2 5]
#  [3 6]]                            # shape (3, 2)

print(np.column_stack((x, y)))       # same as stack(axis=1)
# [[1 4]
#  [2 5]
#  [3 6]]
```

**Three ways to make `[[1 4] [2 5] [3 6]]`:**

```python
np.stack((x, y), axis=1)
np.column_stack((x, y))
np.vstack((x, y)).T
```

- **Mistake to avoid:** the function is `np.stack`, not `np.shape`. `np.shape` only gives the shape of an array.

### concatenate vs stack

| concatenate | stack |
|---|---|
| Joins along an **existing** axis | Creates a **new** axis |
| Number of dimensions **stays the same** | Number of dimensions **goes up by one** |
| `(2,3)` + `(2,3)` gives `(4,3)` or `(2,6)` | `(2,3)` + `(2,3)` gives `(2,2,3)` |

```python
A = np.zeros((2, 3))
B = np.zeros((2, 3))
print(np.concatenate((A, B), axis=0).shape)   # (4, 3)
print(np.concatenate((A, B), axis=1).shape)   # (2, 6)
print(np.stack((A, B)).shape)                 # (2, 2, 3)
```

**Which one to use?**

```
Do you want a NEW axis (a new "layer")?
   |-- Yes --> np.stack
   |-- No  --> np.concatenate  (or vstack / hstack)
               |-- add rows    --> axis=0 / vstack
               |-- add columns --> axis=1 / hstack
```

---

## 9. split

**Syntax**

```python
np.split(arr, n)               # n equal parts
np.split(arr, [i, j])          # cut at positions i and j
np.split(arr, n, axis=1)       # split columns
```

```python
a = np.arange(6)                 # [0 1 2 3 4 5]

print(np.split(a, 3))
# [array([0, 1]), array([2, 3]), array([4, 5])]

print(np.split(a, [1, 4]))
# [array([0]), array([1, 2, 3]), array([4, 5])]

m = np.array([[1, 2, 3, 4],
              [5, 6, 7, 8]])
print(np.split(m, 2, axis=1))
# [array([[1, 2], [5, 6]]), array([[3, 4], [7, 8]])]
```

- The result is a **list of arrays**.
- `np.split(a, 4)` on 6 items is an **error**, because the parts must be equal. Use cut positions instead.
- Shortcuts: `np.hsplit(m, 2)` = split columns, `np.vsplit(m, 2)` = split rows.

---

## Quick Revision

- **reshape:** product of the new shape = `size`. Filled row by row.
- **Only one `-1`** is allowed. Two give an error.
- `reshape` and `.T` are **views**. `flatten` is a **copy**. `ravel` is a view.
- **`.T` swaps rows and columns. `reshape` keeps the row-by-row order.**
- Column from 1D: `v[:, np.newaxis]` or `v.reshape(-1, 1)`.
- **concatenate:** the joining axis adds up, the others must match. `(2,3)` + `(2,3)`: axis 0 gives `(4,3)`, axis 1 gives `(2,6)`.
- **stack** makes a **new axis**: `(2,3)` + `(2,3)` gives `(2,2,3)`.
- The function is `np.stack`, not `np.shape`.
- **split** returns a list. The parts must be equal, or give cut positions.