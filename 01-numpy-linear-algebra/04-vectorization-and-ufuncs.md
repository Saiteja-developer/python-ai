# 04 - Vectorization and ufuncs (Final Notes)

Phase 1 : NumPy + Linear Algebra

```python
import numpy as np
```

---

## 1. What is vectorization?

**Story:** imagine 1000 parcels to stamp. A **loop** is one person stamping them one by one. **Vectorization** is a machine that stamps all of them in one go.

- **Vectorization** = doing an operation on the **whole array at once**, with no Python `for` loop.
- It is faster **and** shorter to write.

```python
a = np.array([1, 2, 3, 4])

# Loop way
out = []
for x in a:
    out.append(x * 2)
print(out)        # [2, 4, 6, 8]

# Vectorized way
print(a * 2)      # [2 4 6 8]
```

---

## 2. Arithmetic operators (element-wise)

- The operation runs **between items at the same position**.

| Operator | Meaning |
|---|---|
| `+` `-` `*` | Add, subtract, multiply |
| `/` | Divide (**always gives float**) |
| `//` | Floor divide (cuts the decimal) |
| `%` | Remainder (what is left after dividing) |
| `**` | Power |

```python
a = np.array([1, 2, 3, 4])
b = np.array([10, 20, 30, 40])

print(a + b)     # [11 22 33 44]
print(b - a)     # [ 9 18 27 36]
print(a * b)     # [ 10  40  90 160]
print(b / a)     # [10. 10. 10. 10.]
print(b // 3)    # [ 3  6 10 13]
print(b % 3)     # [1 2 0 1]
print(a ** 2)    # [ 1  4  9 16]
```

### Remainder (%) explained

- `7 % 3` = 7 divided by 3 is 2 (with 1 left over), so the remainder is **1**.
- If the number divides **exactly**, the remainder is **0**.

```python
print(np.array([7, 8, 9]) % 3)    # [1 2 0]

x = np.array([2, 4, 6, 8])
y = np.array([1, 2, 3, 4])
print(x % y)                      # [0 0 0 0]   -> every pair divides exactly
```

- **Mistake to avoid:** `a * b` is **not** matrix multiplication. It multiplies item by item. Matrix multiplication is `@` (File 09).

---

## 3. Operating with a single number (scalar)

- A single number is applied to **every item**.

```python
a = np.array([1, 2, 3, 4])

print(a + 100)    # [101 102 103 104]
print(a * 10)     # [10 20 30 40]
print(2 ** a)     # [ 2  4  8 16]
print(1 / a)      # [1.         0.5        0.33333333 0.25      ]

c = np.array([0, 20, 37, 100])
print(c * 9 / 5 + 32)    # [ 32.   68.   98.6 212. ]   -> Celsius to Fahrenheit
```

---

## 4. dtype after an operation (upcasting)

- Mixing types gives the **bigger** type: int with float gives **float**.
- `/` always gives float. `//` keeps int.

```python
i = np.array([1, 2, 3])        # int64

print((i * 2).dtype)           # int64
print((i / 2).dtype)           # float64
print((i // 2).dtype)          # int64
print((i + 0.5).dtype)         # float64
```

---

## 5. Comparison operators

- Comparing arrays gives a **Boolean array**. (You used this as a mask in File 02.)

```python
a = np.array([1, 2, 3, 4])
b = np.array([4, 2, 1, 4])

print(a > 2)      # [False False  True  True]
print(a == b)     # [False  True False  True]
print(a != b)     # [ True False  True False]
print(a >= b)     # [False  True  True  True]
```

- `a == b` gives an **array**, not one True/False.
- For **one answer** (are the whole arrays equal?) use `np.array_equal`:

```python
print(np.array_equal(a, b))                    # False
print(np.array_equal(a, np.array([1,2,3,4])))  # True
```

**For decimals, use `np.allclose`** (tiny rounding errors make `==` unreliable):

```python
print(0.1 + 0.2 == 0.3)                        # False
print(np.allclose(0.1 + 0.2, 0.3))             # True
```

**Pass / fail example:**

```python
s = np.array([55, 80, 42, 91, 60])
print(s >= 60)        # [False  True False  True  True]
print(s[s >= 60])     # [80 91 60]
```

---

## 6. ufuncs (universal functions)

- **ufunc** = a NumPy function that works **element-wise** on a whole array.
- The operators above are ufuncs in disguise: `a + b` is `np.add(a, b)`.

```python
print(np.add(a, b))         # [5 4 4 8]
print(np.multiply(a, b))    # [ 4  4  3 16]
```

**Common math ufuncs**

| Function | Does |
|---|---|
| `np.sqrt(x)` | Square root |
| `np.exp(x)` | e to the power x |
| `np.log(x)` | Natural log |
| `np.abs(x)` | Absolute value |
| `np.power(x, n)` | x to the power n |
| `np.sin(x)`, `np.cos(x)` | Trigonometry |

```python
print(np.sqrt(np.array([1, 4, 9, 16])))     # [1. 2. 3. 4.]
print(np.exp(np.array([0, 1])))             # [1.         2.71828183]
print(np.log(np.array([1, 10, 100])))       # [0.         2.30258509 4.60517019]
print(np.abs(np.array([-3, 2, -1])))        # [3 2 1]
print(np.power(np.array([1, 2, 3]), 3))     # [ 1  8 27]
```

- Use `np.sqrt`, not the `math` module, on arrays. `math.sqrt` works on one number only.

> **Why this matters:** `exp` and `log` are used everywhere in ML (softmax, cross-entropy, probabilities).

---

## 7. Rounding functions

**Syntax:** `np.round(arr, decimals)`

```python
x = np.array([1.456, 2.678, -1.2])

print(np.round(x, 1))         # [ 1.5  2.7 -1.2]
print(np.floor(x))            # [ 1.  2. -2.]   -> down
print(np.ceil(x))             # [ 2.  3. -1.]   -> up
print(np.trunc(x))            # [ 1.  2. -1.]   -> cut the decimal
```

- `floor` goes **down**, `ceil` goes **up**.
- For **negative** numbers, `floor(-1.2)` is `-2` (more negative), and `ceil(-1.2)` is `-1`.
- `trunc` just cuts the decimal part, so it moves towards **zero**.

| Value | floor | ceil | trunc |
|---|---|---|---|
| `2.5` | `2.` | `3.` | `2.` |
| `-2.5` | `-3.` | `-2.` | `-2.` |
| `3.7` | `3.` | `4.` | `3.` |

### Round half to even (common mistake)

- `np.round` rounds `.5` to the **nearest EVEN** number, not always up.

```python
print(np.round(np.array([0.5, 1.5, 2.5, 3.5])))    # [0. 2. 2. 4.]
```

- So `0.5` becomes `0`, `1.5` becomes `2`, `2.5` becomes `2`, `3.5` becomes `4`.

---

## 8. maximum, minimum and clip

| Function | Does |
|---|---|
| `np.maximum(a, b)` | Bigger of each **pair** |
| `np.minimum(a, b)` | Smaller of each **pair** |
| `np.clip(arr, lo, hi)` | Force values into the range `[lo, hi]` |

```python
a = np.array([1, 5, 3])
b = np.array([4, 2, 6])

print(np.maximum(a, b))     # [4 5 6]
print(np.minimum(a, b))     # [1 2 3]

r = np.array([-5, 3, 120, 50])
print(np.clip(r, 0, 100))   # [  0   3 100  50]   -> limits BOTH ends
print(np.maximum(r, 0))     # [  0   3 120  50]   -> limits only the LOWER end
```

- `np.maximum(a, b)` compares **two arrays item by item**. The overall biggest value of one array is `np.max` (File 05).
- `np.clip` limits both ends, for example pixel values to 0-255, or marks to 0-100.

```python
marks = np.array([45, 92, 98, 60])
print(np.clip(marks + 5, 0, 100))    # [ 50  97 100  65]   -> bonus, capped at 100
```

---

## 9. Same-shape rule, and division by zero

- Two arrays combine element-wise when their **shapes match**. A scalar works with any shape.

```python
np.array([1, 2, 3]) + np.array([10, 20, 30])    # [11 22 33]

# np.array([1, 2, 3, 4]) * np.array([10, 20])
# ValueError: operands could not be broadcast together with shapes (4,) (2,)
```

- Some different shapes **can** work together, like `(2, 3)` with `(3,)`. That is **broadcasting** (File 06).

**Division by zero does NOT crash on arrays** (this is a common mistake to assume it does):

```python
print(np.array([1.0, 2.0]) / np.array([0.0, 0.0]))    # [inf inf]   (with a warning)
print(np.array([0.0]) / np.array([0.0]))              # [nan]       (with a warning)
```

- `inf` = infinity, `nan` = "not a number".

---

## 10. In-place operators (`+=`, `*=`)

```python
a = np.array([1, 2, 3])
a += 10
print(a)         # [11 12 13]   -> changes the SAME array, no new array
a *= 2
print(a)         # [22 24 26]
```

- It changes the original array and saves memory.

**Error to know:** `+= 1.5` on an **int** array fails, because the float result can't be stored in an int array.

```python
x = np.array([1, 2, 3])
# x += 1.5
# UFuncTypeError: Cannot cast ufunc 'add' output from float64 to int64

x = x + 1.5                          # works   -> [2.5 3.5 4.5]   (makes a NEW float array)
```

- Without `+=`, a new array is created, so the dtype can change.

---

## 11. Loop vs vectorized (speed)

```python
import time

n = 1_000_000
arr = np.arange(n)

t = time.time()
r1 = [x ** 2 for x in range(n)]
print("loop :", time.time() - t)

t = time.time()
r2 = arr ** 2
print("numpy:", time.time() - t)
# NumPy is usually 20 to 100 times faster
```

**Why faster:** the loop runs in **compiled C code**, items sit together in memory, and Python's per-item overhead is avoided.

> **Interview point:** Is `np.vectorize` fast? **No.** It is only a shortcut that still runs a Python loop inside. True vectorization means using NumPy operators and ufuncs directly.

**Do work on selected items without a loop:**

```python
n = np.array([1, 2, 3, 4, 5, 6])
print(np.where(n % 2 == 0, n * 2, n))    # [ 1  4  3  8  5 12]   -> double only the evens
```

---

## 12. Quick preview: np.sum (full coverage in File 05)

- `np.sum` **adds all items** into one number.

**Syntax:** `np.sum(arr)` or `arr.sum()`

```python
v = np.array([6, 8])
print(np.sum(v))                      # 14
print(v.sum())                        # 14

# Length of a vector = sqrt(sum of squares)
print(np.sqrt(np.sum(v ** 2)))        # 10.0
```

- `sum`, `mean`, `max`, `min` and the `axis` option are taught fully in File 05.

---

## Quick Revision

- **Vectorization** = operate on the whole array at once, no loop.
- Operators work **item by item**: `+ - * / // % **`. `*` is not matrix multiplication.
- `/` gives float. `//` keeps int. `%` is the remainder (0 if it divides exactly).
- int with float gives **float**.
- `a == b` gives an array. Use `np.array_equal` for one answer, `np.allclose` for decimals.
- **ufuncs:** `sqrt`, `exp`, `log`, `abs`, `power`, `sin`, `cos` work element-wise.
- **`np.round` rounds half to even**: `[0.5, 1.5, 2.5, 3.5]` gives `[0, 2, 2, 4]`.
- `floor` goes down, `ceil` goes up, `trunc` goes towards zero.
- `np.clip` limits both ends. `np.maximum(r, 0)` limits only the lower end.
- Shapes must match (or be broadcastable). A scalar works with any shape.
- **Division by zero on arrays gives `inf` / `nan`**, not an error.
- `int_array += 1.5` is an **error**. `x = x + 1.5` works.
- `np.vectorize` is **not** real vectorization.
- **Vector length:** `np.sqrt(np.sum(v ** 2))`.