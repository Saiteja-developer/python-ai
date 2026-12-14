# 01 - ndarray Basics

Phase 1 : NumPy + Linear Algebra

---

## 1. What is NumPy?

- **NumPy** = a Python library for fast number work.
- It is the base of Pandas, scikit-learn, PyTorch and most AI libraries.
- Its main object is the **ndarray**.

```python
import numpy as np      # np is the standard short name
```

---

## 2. What is an ndarray?

- **ndarray** = n-dimensional array = a grid of numbers.
- **All items have the same type** (this is what makes it fast).
- The size is fixed when it is created.

**Syntax**

```python
np.array(list)
```

**Example**

```python
a = np.array([1, 2, 3])
print(a)          # [1 2 3]
print(type(a))    # <class 'numpy.ndarray'>
```

---

## 3. List vs ndarray

| Python list | NumPy ndarray |
|---|---|
| Can hold mixed types | **Holds one type only** |
| `* 2` **repeats** the list | `* 2` **multiplies every item** |
| Slow for big data | Fast for big data |

```python
lst = [1, 2, 3]
arr = np.array([1, 2, 3])

print(lst * 2)    # [1, 2, 3, 1, 2, 3]   -> repeats
print(arr * 2)    # [2 4 6]              -> multiplies each item
```

- Doing the same operation on every item at once is called **element-wise** work.

---

## 4. Four key properties

| Property | Meaning |
|---|---|
| `shape` | Items along each dimension (a tuple) |
| `ndim` | Number of dimensions |
| `size` | Total number of items |
| `dtype` | Type of the items |

```python
a = np.array([1, 2, 3])
print(a.shape)    # (3,)
print(a.ndim)     # 1
print(a.size)     # 3
print(a.dtype)    # int64
```

- `(3,)` is a tuple with one number. The comma is needed.

---

## 5. 1D, 2D and 3D arrays

- **1D** = a line of numbers (vector).
- **2D** = rows and columns (matrix).
- **3D** = a stack of matrices.

```python
b = np.array([[1, 2, 3],
              [4, 5, 6]])
print(b.shape)    # (2, 3)
print(b.ndim)     # 2
print(b.size)     # 6
```

### How to read shape (story)

Think of **notebooks**. A 3D shape `(2, 3, 4)` means:
**2 notebooks**, each page has **3 rows** and **4 columns**.

```python
c = np.zeros((2, 3, 4))
print(c.shape)    # (2, 3, 4)
print(c.ndim)     # 3
print(c.size)     # 24   -> 2 x 3 x 4
```

**Remember**

- 2D shape = `(rows, columns)`
- 3D shape = `(blocks, rows, columns)`
- **size = multiply all numbers in the shape**

---

## 6. dtype (data type)

- dtype = the type of every item in the array.
- **If one item is a float, the whole array becomes float.**

```python
x = np.array([1, 2, 3])
y = np.array([1, 2.5, 3])
print(x.dtype)    # int64
print(y)          # [1.  2.5 3. ]
print(y.dtype)    # float64
```

**Common dtypes:** `int32`, `int64`, `float32`, `float64`, `bool`

### Default float is float64 (common mistake)

- A Python decimal like `3.0` or `2.5` becomes **`float64`**.
- You get `float32` **only when you ask for it**.

```python
np.array([1, 2, 3.0]).dtype                       # float64  (default)
np.array([1, 2, 3], dtype=np.float32).dtype       # float32  (only when asked)
np.array([True, False, True]).dtype               # bool
```

### Set dtype yourself

**Syntax**

```python
np.array(list, dtype=type)
```

```python
z = np.array([1, 2, 3], dtype=np.float32)
print(z)          # [1. 2. 3.]
print(z.dtype)    # float32
```

### Change dtype later: astype

**Syntax**

```python
arr.astype(type)
```

```python
f = np.array([1.7, 2.9, 3.1])
print(f.astype(int))          # [1 2 3]
```

- **`astype(int)` cuts the decimal part. It does NOT round.**
- `2.9` becomes `2`, not `3`.
- To round, use `np.round`:

```python
print(np.round(f))            # [2. 3. 3.]
```

---

## 7. Memory of an array (itemsize, nbytes)

| Property | Meaning |
|---|---|
| `itemsize` | Bytes used by **one** item |
| `nbytes` | Bytes used by the **whole** array |

```python
a = np.array([1, 2, 3], dtype=np.float32)
print(a.itemsize)    # 4
print(a.nbytes)      # 12   -> 3 items x 4 bytes
```

**Formula:** `nbytes = size x itemsize`

```python
# 1000 items of float64:  1000 x 8 = 8000 bytes
# 1000 items of float32:  1000 x 4 = 4000 bytes
```

> **Interview point:** `float32` uses **half the memory** of `float64`. Deep learning mostly uses `float32` for this reason.

---

## 8. Creating arrays quickly

| Function | Makes | Syntax |
|---|---|---|
| `zeros` | All 0s | `np.zeros(shape)` |
| `ones` | All 1s | `np.ones(shape)` |
| `full` | All one value | `np.full(shape, value)` |
| `empty` | Unset (garbage) values | `np.empty(shape)` |
| `arange` | Range with a step | `np.arange(start, stop, step)` |
| `linspace` | N evenly spaced points | `np.linspace(start, stop, n)` |
| `eye` | Identity matrix | `np.eye(n)` |

```python
print(np.zeros((2, 3)))
# [[0. 0. 0.]
#  [0. 0. 0.]]

print(np.ones((2, 2)))
# [[1. 1.]
#  [1. 1.]]

print(np.full((3, 3), 0.5))
# [[0.5 0.5 0.5]
#  [0.5 0.5 0.5]
#  [0.5 0.5 0.5]]
```

- **Shape is passed as a tuple:** `np.zeros((2, 3))`, with double brackets.
- `np.empty` does not set values, so the output is random leftovers. Use it only when you will fill every item yourself.

### arange

```python
print(np.arange(5))            # [0 1 2 3 4]
print(np.arange(2, 11, 3))     # [2 5 8]
print(np.arange(5, 30, 5))     # [ 5 10 15 20 25]
```

- **The stop value is NOT included.** In `arange(2, 11, 3)`, 11 is not reached.

### linspace

```python
print(np.linspace(0, 1, 5))      # [0.   0.25 0.5  0.75 1.  ]
print(np.linspace(0, 10, 3))     # [ 0.  5. 10.]
```

- **The stop value IS included.**
- The third value is the **count of points**.
- If you skip the count, you get **50 points** (default).
- **Spelling:** `linspace` (lin + space), not `linespace`.

### arange vs linspace

| arange | linspace |
|---|---|
| You give the **step size** | You give the **number of points** |
| Stop is **excluded** | Stop is **included** |
| `np.arange(0, 1, 0.25)` | `np.linspace(0, 1, 5)` |

### eye (identity matrix)

**Syntax:** `np.eye(n)`, where **n is a single number**.

```python
print(np.eye(3))
# [[1. 0. 0.]
#  [0. 1. 0.]
#  [0. 0. 1.]]
```

- **Mistake to avoid:** `np.eye((5, 5))` is wrong. Write `np.eye(5)`.
- For a non-square version use `np.eye(rows, cols)`, for example `np.eye(2, 3)`.

---

## 9. Copy the shape of another array (_like functions)

- Use these when you want an array with the **same shape and dtype** as an existing one.

| Function | Makes |
|---|---|
| `np.zeros_like(a)` | Zeros, shape of `a` |
| `np.ones_like(a)` | Ones, shape of `a` |
| `np.full_like(a, value)` | One value, shape of `a` |

```python
b = np.array([[1, 2], [3, 4]])

print(np.zeros_like(b))
# [[0 0]
#  [0 0]]

print(np.full_like(b, 7))
# [[7 7]
#  [7 7]]
```

- **Name check (common mistake):** it is `zeros_like` (with an **s**), and the fill function is `np.full`, not `np.fill`.

---

## 10. Why NumPy is faster than lists

```python
import time

big_list = list(range(1_000_000))
big_arr = np.arange(1_000_000)

t = time.time()
r1 = [i * 2 for i in big_list]
print("list :", time.time() - t)

t = time.time()
r2 = big_arr * 2
print("numpy:", time.time() - t)
# NumPy is usually 10 to 50 times faster (exact time depends on your machine)
```

**Reasons**

- All items are the **same type**, so NumPy does not check the type of each item.
- Items sit **side by side in memory**.
- The loop runs in fast **C code**, not Python.

> **Interview point:** "Why is NumPy faster than a list?" Answer: same-type items stored contiguously in memory, plus loops running in compiled C code.

---

## Quick Revision

- **ndarray** = same-type grid of numbers. Create with `np.array(list)`.
- **Properties:** `shape`, `ndim`, `size`, `dtype`.
- **size** = multiply all numbers in the shape.
- **List `* 2`** repeats. **Array `* 2`** multiplies each item.
- **Default dtype:** whole numbers are `int64`, decimals are `float64`.
- `float32` only when asked with `dtype=np.float32`.
- `astype(int)` **cuts** decimals and does not round.
- **nbytes** = `size x itemsize`. `float32` is half of `float64`.
- **Creation:** `zeros`, `ones`, `full`, `empty`, `arange`, `linspace`, `eye`.
- `arange` **excludes** stop. `linspace` **includes** stop.
- **Shape is a tuple:** `np.zeros((2, 3))`. But `np.eye(5)` takes one number.
- **Like-functions:** `zeros_like`, `ones_like`, `full_like`.