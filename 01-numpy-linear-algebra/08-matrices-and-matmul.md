# 08 - Matrices and Matrix Multiplication (Final Notes)

Phase 1 : NumPy + Linear Algebra

```python
import numpy as np
```

> **The big idea:** a matrix is a table of numbers. In ML, a whole **batch of vectors** is a matrix, and one neural network layer is one matrix multiply. This is the **JEE matrices chapter**, written in NumPy.

---

# Part A: Matrix basics

## 1. What is a matrix?

- A matrix with **m rows and n columns** has **order m × n**.
- The entry in row `i`, column `j` is written **aᵢⱼ**.
- In NumPy, a matrix is a **2D array** with shape `(rows, cols)`.

```python
A = np.array([[1, 2],
              [3, 4]])

print(A.shape)     # (2, 2)
print(A[0, 1])     # 2        -> a12 (maths counts from 1, NumPy from 0)
print(A[1, 0])     # 3        -> a21
print(A[1])        # [3 4]    -> row 2
print(A[:, 1])     # [2 4]    -> column 2
```

**Special matrices (JEE):**

| Name | Meaning | NumPy |
|---|---|---|
| Identity I | 1s on the diagonal, 0 everywhere else | `np.eye(3)` |
| Diagonal | only the diagonal has values | `np.diag([5, 6, 7])` |
| Zero matrix | all entries 0 | `np.zeros((2, 3))` |

```python
print(np.eye(3))
# [[1. 0. 0.]
#  [0. 1. 0.]
#  [0. 0. 1.]]

print(np.diag([5, 6, 7]))
# [[5 0 0]
#  [0 6 0]
#  [0 0 7]]
```

- `np.diag` with a **1D list** builds a diagonal matrix. With a **2D matrix** it pulls the diagonal out.
- `np.eye` gives **floats** (`1.` and `0.`). So `A @ np.eye(2)` gives floats too.

---

## 2. Transpose, add, scale, symmetric

- **Transpose `Aᵀ`** swaps rows and columns. A matrix of order m × n becomes n × m.
- **Syntax:** `A.T`

```python
A = np.array([[1, 2],
              [3, 4]])
B = np.array([[5, 6],
              [7, 8]])

print(A.T)       # [[1 3] [2 4]]
print(A + B)     # [[ 6  8] [10 12]]   -> add entry by entry (same shape needed)
print(2 * A)     # [[2 4] [6 8]]       -> a number multiplies every entry

M = np.ones((4, 7))
print(M.T.shape)     # (7, 4)
```

**Symmetric matrix:** `A = Aᵀ`. The matrix is the same as its transpose.

```python
print(np.array_equal(A, A.T))      # False   -> [[1,2],[3,4]] is NOT symmetric

S = A + A.T                        # A + A.T is always symmetric
print(S)                           # [[2 5] [5 8]]
print(np.array_equal(S, S.T))      # True
```

- **A check that works for any matrix:** `np.array_equal(M, M.T)`.
- **Why `array_equal` and not `==`?** For a non-square `M`, the shapes of `M` and `M.T` differ. `array_equal` just returns `False`, while `M == M.T` raises an error.

---

# Part B: Matrix multiplication

## 3. The matmul rule (`@` is NOT `*`)

**Maths (JEE):** `(AB)ᵢⱼ` = **row i of A · column j of B**. Each entry is a dot product (File 07).

```
A = | 1  2 |    B = | 5  6 |
    | 3  4 |        | 7  8 |

AB(1,1) = 1·5 + 2·7 = 19      AB(1,2) = 1·6 + 2·8 = 22
AB(2,1) = 3·5 + 4·7 = 43      AB(2,2) = 3·6 + 4·8 = 50
```

**The shape rule (the most important rule in this file):**

> **(m, n) @ (n, p) → (m, p)**. The **inner numbers must match**, and they disappear. The outer numbers stay.

```python
print(A @ B)             # [[19 22] [43 50]]   -> matrix multiply
print(A * B)             # [[ 5 12] [21 32]]   -> entry by entry, NOT matmul
print(np.matmul(A, B))   # same as A @ B
print(np.dot(A, B))      # same for 2D
```

| Code | What it does |
|---|---|
| `A @ B` | **matrix multiplication** (use this) |
| `A * B` | multiplies **matching entries**, and the shape stays the same |

**Shape examples:**

```python
print((np.ones((2, 3)) @ np.ones((3, 4))).shape)    # (2, 4)    -> inner 3 and 3 match
print((np.ones((5, 3)) @ np.ones((3, 2))).shape)    # (5, 2)

# np.ones((5, 3)) @ np.ones((5, 3))
# ValueError: matmul: Input operand 1 has a mismatch in its core dimension 0 ...
```

- `(5, 3) @ (5, 3)` is **not allowed**. The inner numbers are 3 and 5, and they don't match.
- **Hand check:** `[[1, 0], [2, 1]] @ [[3, 4], [5, 6]]` gives `[[3, 4], [11, 14]]`.

### One operator for every case

`@` is **not** "dot product for 1D, matmul for 2D". Every entry of `A @ B` **is** a dot product, of one row with one column. A 1D vector is just the smallest case.

| Shapes | Result | What it is |
|---|---|---|
| `(n,) @ (n,)` | a single number | dot product (File 07) |
| `(m,n) @ (n,)` | shape `(m,)` | matrix times vector: one dot product per row |
| `(m,n) @ (n,p)` | shape `(m,p)` | matrix times matrix: one dot product per (row, column) pair |

```python
a = np.array([1, 2, 3])
b = np.array([4, 5, 6])
print(a @ b)                                # 32
print(a.reshape(1, 3) @ b.reshape(3, 1))    # [[32]]  -> same dot product, kept as a (1,1) matrix
print(np.sum(a * b))                        # 32      -> `*` then a sum is also the dot product
```

---

## 4. Rules of matmul (JEE)

```python
print(A @ B)    # [[19 22] [43 50]]
print(B @ A)    # [[23 34] [31 46]]    -> different, so AB ≠ BA
```

| Rule | Meaning | In code |
|---|---|---|
| **Not commutative** | `AB ≠ BA` in general | `A @ B` differs from `B @ A` |
| **Identity** | `AI = IA = A` | `A @ np.eye(2)` gives `A` |
| **Transpose of a product reverses the order** | `(AB)ᵀ = BᵀAᵀ` | `(A @ B).T` equals `B.T @ A.T` |
| **Associative** | `(AB)C = A(BC)` | |

```python
print((A @ B).T)     # [[19 43] [22 50]]
print(B.T @ A.T)     # [[19 43] [22 50]]   -> same
print(np.array_equal((A @ B).T, B.T @ A.T))    # True
```

- **Order matters for shapes too.** `A (2,3) @ B (3,4)` is allowed and gives `(2,4)`. But `B @ A` is `(3,4) @ (2,3)`, with inner numbers 4 and 2, so it is **not allowed**.
- **Shape of a transposed product:** for `A (4,3)` and `B (3,6)`, `(A @ B)` is `(4,6)`, so `(A @ B).T` is **(6, 4)**, and it equals `B.T @ A.T`, which is `(6,3) @ (3,4)`.
- **Always give the shape when the question asks for it**, not only the formula.

---

## 5. Matrix times vector

**Maths:** `A x` takes the dot product of each **row** of `A` with `x`. The result is a vector.

```python
A = np.array([[1, 2],
              [3, 4]])
x = np.array([1, 1])
print(A @ x)       # [3 7]   -> row 1: 1+2, row 2: 3+4
```

### Shape rule for a vector (common mistake)

> `(m, n) @ (n,) → (m,)`

- `x` must have length **n**, the number of **columns** of `A`.
- The result has length **m**, the number of **rows** of `A`.
- **Do not treat `x` as `(1, n)`.** A 1D array `(3,)` is its own thing. `A (4,3) @ x (3,)` gives **`(4,)`**, not `(4,3)`.

```python
M = np.ones((2, 3))
x = np.ones(3)
print(M @ x)             # [3. 3.]
print((M @ x).shape)     # (2,)

print((np.ones((4, 3)) @ np.ones(3)).shape)    # (4,)
```

**A matrix transforms a vector** (JEE):

```python
R = np.array([[0, -1],
              [1,  0]])              # rotate 90° anticlockwise
print(R @ np.array([1, 0]))          # [0 1]    -> i becomes j
print(R @ np.array([0, 1]))          # [-1 0]   -> j becomes -i
print(R @ np.array([2, 0]))          # [0 2]    -> 2i becomes 2j

S = np.diag([2, 3])                  # stretch x by 2 and y by 3
print(S @ np.array([1, 1]))          # [2 3]
print(np.diag([2, 5]) @ np.array([3, 4]))    # [ 6 20]
```

- This leads to File 09: **which vectors only get stretched by a matrix, and not turned?**

---

# Part C: Determinant, inverse and solving equations

## 6. Determinant

**Maths (JEE):** for `[[a, b], [c, d]]`, **det = ad − bc**.

- `[[1, 2], [3, 4]]` gives 1·4 − 2·3 = **−2**
- `[[3, 1], [2, 4]]` gives 3·4 − 1·2 = **10**
- **det = 0 means singular:** one row is a multiple of another, and there is **no inverse**.

```python
print(np.linalg.det(A))              # -2.0000000000000004   -> about -2

M = np.array([[1, 2],
              [2, 4]])               # row 2 = 2 × row 1
print(np.linalg.det(M))              # 0.0
print(np.linalg.matrix_rank(M))      # 1    -> only 1 independent row
print(np.linalg.matrix_rank(A))      # 2    -> full rank
print(np.trace(A))                   # 5    -> sum of the diagonal (1 + 4)
```

- **Why `-2.0000000000000004`?** Computers store decimals with a tiny **floating-point error**. Treat it as −2.
- **Rank** = the number of independent rows. A square matrix of size n is invertible when its rank is n.
- **Trace** = sum of the diagonal.
- **det(AB) = det(A) · det(B).** In code, compare floats with `np.isclose`:

```python
print(np.isclose(np.linalg.det(A @ B), np.linalg.det(A) * np.linalg.det(B)))    # True
```

### Rank by hand (row reduction)

**Rank = the number of non-zero rows left after row operations** (the echelon form). Allowed operations: swap rows, multiply a row by a number, and add or subtract a multiple of one row from another.

**Example:** `A = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]`

```
R2 → R2 − 4·R1   :  [4−4, 5−8, 6−12]  = [0, −3, −6]
R3 → R3 − 7·R1   :  [7−7, 8−14, 9−21] = [0, −6, −12]
R3 → R3 − 2·R2   :  [0, −6−(−6), −12−(−12)] = [0, 0, 0]
```

```
| 1   2   3 |
| 0  −3  −6 |      two non-zero rows, so rank = 2
| 0   0   0 |
```

```python
A = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
print(np.linalg.matrix_rank(A))      # 2
```

**Shortcuts:**

| Case | Rank |
|---|---|
| Square `n × n` with det ≠ 0 | **n** (full rank) |
| `2×2` with det = 0, not all zeros | **1** |
| Zero matrix | **0** |
| Any matrix `m × n` | at most `min(m, n)` |

**Minor method (the JEE definition):** rank = the size of the largest square submatrix whose determinant is not 0. For the matrix above, the full det is 0, so rank < 3. The submatrix `[[1, 2], [4, 5]]` has det = 5 − 8 = −3 ≠ 0, so **rank = 2**.

### Common mistake: det needs a SQUARE matrix

```python
# np.linalg.det(np.ones((2, 3)))
# LinAlgError: Last 2 dimensions of the array must be square
```

- The `ad − bc` idea has no version for a `(2, 3)` matrix.
- **The same is true for `np.linalg.inv` and `np.linalg.solve`.** All three need a square matrix.

---

## 7. Inverse

**Maths:** the inverse `A⁻¹` satisfies **A A⁻¹ = A⁻¹ A = I**. It exists only when **det ≠ 0**.

**2×2 formula (JEE):**

```
A = | a  b |      A⁻¹ = (1 / det) · |  d  -b |
    | c  d |                        | -c   a |
```

Example: `[[2, 1], [1, 1]]` has det = 2 − 1 = 1, so `A⁻¹ = [[1, -1], [-1, 2]]`.

Example: `C = [[4, 2], [3, 1]]` has det = 4 − 6 = −2, so `C⁻¹ = (1/−2)[[1, −2], [−3, 4]] = [[−0.5, 1], [1.5, −2]]`.

```python
C = np.array([[4, 2],
              [3, 1]])
Cinv = np.linalg.inv(C)
print(Cinv)
# [[-0.5  1. ]
#  [ 1.5 -2. ]]

print(C @ Cinv)       # almost the identity (tiny float errors are possible)
```

### How to check an inverse

Compare `C @ Cinv` with the identity, and **give `allclose` both arguments**:

```python
print(np.allclose(C @ Cinv, np.eye(2)))     # True
```

- **Never test floats with `==`.** `np.allclose(x, y)` allows the tiny error.
- Naming the function is not enough. The check needs `C @ Cinv` and `np.eye(2)` as its two arguments.

**Singular matrix:**

```python
# np.linalg.inv(np.array([[1, 2], [2, 4]]))
# LinAlgError: Singular matrix
```

- The reason: **det = 0** (rank 1, not 2), so there is no inverse.

---

## 8. Solving Ax = b

**Maths (JEE simultaneous equations):**

```
2x +  y = 7          | 2   1 | |x|   | 7 |
 x -  y = 2    ->    | 1  -1 | |y| = | 2 |        i.e.  A x = b
```

- det = −2 − 1 = −3, so there is exactly one solution: **x = 3, y = 1**.
- Check: 2(3) + 1 = 7 ✓ and 3 − 1 = 2 ✓.

```python
a = np.array([[2,  1],
              [1, -1]])
b = np.array([7, 2])

x = np.linalg.solve(a, b)
print(x)                          # [3. 1.]    -> x = 3, y = 1
```

### How to verify a solution

Put the answer **back into the equations**. `a @ x` must give `b`:

```python
print(a @ x)                      # [7. 2.]   -> equals b
print(np.allclose(a @ x, b))      # True
```

- **`np.linalg.inv(a) @ b` is not a check.** It is a second way to solve the same problem, and it gives the same answer.
- **Always state the answer in words** (x = 3, y = 1), not only print it.

**Use `np.linalg.solve(A, b)`, not `inv(A) @ b`.**
- It is **faster**.
- It is **more accurate**: it does not build the inverse, so there is less rounding error.

**Singular system:** `solve` also fails with `LinAlgError: Singular matrix`. A singular system has either no solution or infinitely many, but never exactly one. Example: `x + 2y = 3` and `2x + 4y = 6` are the same line twice.

**Linear regression** (Phase 2) solves exactly this kind of system.

---

# Part D: Matrices in ML

## 9. A batch through a layer: `X @ W + b`

- `X` has **n rows (samples)** and **d columns (features)**.
- `W` has **d rows** and **k columns** (k new features). Its row count must equal the feature count of `X`.
- `b` has **k numbers**, one per output.

```python
X = np.array([[1, 2, 3],
              [4, 5, 6]])         # 2 samples, 3 features    -> (2, 3)
W = np.array([[1, 0],
              [0, 1],
              [1, 1]])            # 3 features -> 2 outputs  -> (3, 2)

print(X @ W)
# [[ 4  5]
#  [10 11]]
print((X @ W).shape)              # (2, 2)    -> (2,3) @ (3,2)
```

**Shape example:**

| Item | Shape |
|---|---|
| `X`: 100 samples, 8 features | `(100, 8)` |
| `W`: 8 features to 5 outputs | `(8, 5)` |
| `b`: one per output | `(5,)` |
| `X @ W` | `(100, 5)` |
| `X @ W + b` | `(100, 5)` |

- `b` has shape `(5,)`. It is **broadcast** down all 100 rows (File 06).
- **The layer output needs `+ b`:**

```python
out = X @ W + b                   # NOT just X @ W
print(out.shape)                  # give the shape too, e.g. (50, 4)
```

- **`X.T @ X`** is `(d, n) @ (n, d) = (d, d)`. The `n` is the inner number, so it cancels, for **any number of samples**.

### The cosine-similarity table (File 07 meets File 08)

Cosine similarity needs the **norm** of each row (`np.linalg.norm`), not the determinant. A determinant is defined only for square matrices, and a row is not one.

```python
Xn = X / np.linalg.norm(X, axis=1, keepdims=True)    # one length per ROW (axis=1, keepdims)
S = Xn @ Xn.T                                        # (n, d) @ (d, n) -> (n, n)
```

- For 50 samples and 10 features, `S` is **(50, 50)**.
- `S[i, j]` is the cosine similarity of sample `i` and sample `j`, and the diagonal is all `1`.

---

# Mistakes to remember

| What happened | The fix |
|---|---|
| `A (4,3) @ x (3,)` was written as `(4,3)` | The result is **`(4,)`**. `x` is a 1D array, not a `(1, 3)` row |
| `np.allclose(a, b)` written with no matrices | Give both arguments: `np.allclose(C @ Cinv, np.eye(2))` |
| Checked a solution with `inv(a) @ b` | Check with **`a @ x`**, and it must equal `b` |
| Cosine similarity written with `np.linalg.det` | Use **`np.linalg.norm`** per row, then `Xn @ Xn.T` |
| Said `det` works on "any matrix" (twice) | `det`, `inv` and `solve` need a **square** matrix |
| Layer output written as `X @ W` | It is `X @ W + b`, with shape `(n, k)` |
| Gave the formula but not the shape | When asked for a shape, write it out: `(6, 4)` |

---

## Quick Revision

- **Matrix** = 2D array, shape `(rows, cols)`. `A.T` swaps rows and columns. Symmetric means `A == A.T`: `np.array_equal(A, A.T)`.
- **`*`** multiplies entry by entry. **`@`** is matrix multiplication: each entry is a row · column dot product.
- **Shape rule:** `(m,n) @ (n,p) → (m,p)`. The inner numbers must match and cancel. `(m,n) @ (n,) → (m,)`.
- **`AB ≠ BA`**. `(AB)ᵀ = BᵀAᵀ`. `A I = A`.
- **det (2×2) = ad − bc.** `det = 0` means singular, with no inverse and rank below full.
- **Inverse (2×2):** `(1/det) · [[d, -b], [-c, a]]`. Check with `np.allclose(A @ Ainv, np.eye(n))`.
- **`det`, `inv` and `solve` need a square matrix.**
- **Solve `Ax = b`:** `np.linalg.solve(A, b)`, which is better than `inv(A) @ b`. Verify with `A @ x`, which should equal `b`.
- **`np.trace(A)`** = sum of the diagonal. **`np.linalg.matrix_rank(A)`** = number of independent rows. **By hand:** row-reduce, then count the non-zero rows.
- **Layer:** `X @ W + b`. Shapes `(n,d) @ (d,k) + (k,) → (n,k)`.
- **`X.T @ X`** is `(d, d)` for any `n`.
- **Cosine table:** `Xn = X / norm(X, axis=1, keepdims=True)`, then `Xn @ Xn.T`, shape `(n, n)`.

---

## Videos to revisit (free, on YouTube)

Watch these when you want to recall an idea, after you have done the practice. All are from 3Blue1Brown's Essence of linear algebra series (the chapters are listed on [this page](https://3blue1brown.com/topics/linear-algebra)).

| Video | What it helps you recall |
|---|---|
| Linear transformations and matrices (chapter 3) | It shows a matrix as something that moves space, which is why `A @ x` turns or stretches a vector (section 5). |
| [Matrix multiplication as composition (chapter 4)](https://3blue1brown.com/lessons/matrix-multiplication) | It explains why `A @ B` is "row times column" and why the order matters, so `AB ≠ BA` (sections 3 and 4). |
| The determinant (chapter 6) | It shows the determinant as how much an area is scaled, so det = 0 means the space is squashed flat (section 6). |
| Inverse matrices, column space and null space (chapter 7) | It explains the inverse, rank, and why a singular matrix has no inverse (sections 6 to 8). |
| [Essence of linear algebra, full playlist](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) | It has all the chapters above in order. |

---

## Video resources (if you forget this file)

Why this file: matrices scored 62%, the lowest, and shapes, determinant, inverse and rank all need a clear picture.

| Video | Language | What it contains |
|---|---|---|
| 3Blue1Brown, "Essence of linear algebra", Chapter 3 (Linear transformations and matrices) and Chapter 4 (Matrix multiplication as composition) | English | Why `A @ B` works the way it does and why AB is not BA. Free at https://www.3blue1brown.com/topics/linear-algebra |
| 3Blue1Brown, Chapter 6 (The determinant) and Chapter 7 (Inverse matrices, column space and rank) | English | What the determinant, inverse and rank actually mean. |
| "Rank Of Matrix | How to find Rank of Matrix | MATRICES | Linear Algebra" (channel: Dr. Gajendra Purohit) | Hindi | Rank by hand using the minor method, row echelon form and normal form. https://www.youtube.com/watch?v=ccaHV-ukK2o |
| "Linear Algebra Full Course in Hindi - Machine Learning" (channel: Digital Daru) | Hindi | Matrix multiplication with the (m,n)@(n,p) shape rule. |
| "Linear Algebra for Machine Learning" playlist (channel: Jon Krohn) | English | Matrix multiplication, solving linear systems and why it matters for neural networks. |