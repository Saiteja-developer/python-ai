# 09 - Eigenvalues, Eigenvectors and SVD (Final Notes)

Phase 1 : NumPy + Linear Algebra

```python
import numpy as np
```

> **The big idea:** a matrix turns most vectors in a new direction. A few special vectors only get **stretched**. Those are **eigenvectors**, and the stretch factors are **eigenvalues**. **SVD** goes further and splits *any* matrix into simple pieces, which is the engine behind **PCA** (File 10). The first part is the **JEE eigenvalue chapter**, written in NumPy.

---

# Part A: Eigenvalues and eigenvectors

## 1. The idea: `A v = λ v`

A non-zero vector `v` is an **eigenvector** of `A` if

**A v = λ v**

where `λ` (lambda) is a number, the **eigenvalue**. The matrix only **stretches** `v` by `λ`. It does not turn it.

```python
D = np.array([[2, 0],
              [0, 3]])

print(D @ np.array([1, 0]))     # [2 0]   -> 2 × [1, 0]   -> eigenvector, eigenvalue 2
print(D @ np.array([0, 1]))     # [0 3]   -> 3 × [0, 1]   -> eigenvector, eigenvalue 3
print(D @ np.array([1, 1]))     # [2 3]   -> NOT a multiple of [1, 1]: the direction changed
```

- For a **diagonal matrix**, the eigenvalues are the diagonal entries (`2` and `3`), and the eigenvectors are `i` and `j`.
- **`[1, 1]` is not an eigenvector of `D`**, because `[2, 3]` is not a multiple of `[1, 1]` (the two entries would need the same factor).
- Any **multiple** of an eigenvector is also an eigenvector. `[2, 0]` works just as well as `[1, 0]`.

---

## 2. Finding them by hand (JEE style)

**Steps:**

1. Write `det(A − λI) = 0`. This is the **characteristic equation**.
2. Solve it for `λ`. These are the **eigenvalues**.
3. For **each** `λ`, solve `(A − λI) v = 0`. The solution is the **eigenvector**.

> **Typing tip:** your keyboard has no `λ`. Write the equation with `x` or `L` instead of `λ`, for example `L² − 7L + 6 = 0`.

**2×2 shortcut:** `λ² − (trace) λ + (det) = 0`.

### Example 1: `A = [[2, 1], [1, 2]]`

```
trace = 4, det = 3       ->     λ² − 4λ + 3 = 0     ->     (λ − 3)(λ − 1) = 0     ->     λ = 3 and λ = 1
```

- **λ = 3:** `A − 3I = [[-1, 1], [1, -1]]`, so `−x + y = 0`, so `y = x`, so **v = [1, 1]**.
- **λ = 1:** `A − I = [[1, 1], [1, 1]]`, so `x + y = 0`, so **v = [1, −1]**.

### Example 2: `B = [[4, 1], [2, 3]]`

```
trace = 7, det = 10      ->     λ² − 7λ + 10 = 0     ->     λ = 5 and λ = 2
```

- **λ = 5:** `B − 5I = [[-1, 1], [2, -2]]`, so `−x + y = 0`, so **v = [1, 1]**.
- **λ = 2:** `B − 2I = [[2, 1], [2, 1]]`, so `2x + y = 0`, so `y = −2x`, so **v = [1, −2]**.
- Check: `B @ [1,1] = [5,5]` is 5 × `[1,1]` ✓, and `B @ [1,-2] = [2,-4]` is 2 × `[1,-2]` ✓.

### Example 3: `A = [[5, 2], [2, 2]]`

```
trace = 7, det = 6       ->     λ² − 7λ + 6 = 0     ->     (λ − 6)(λ − 1) = 0     ->     λ = 6 and λ = 1
```

- **λ = 6:** `A − 6I = [[-1, 2], [2, -4]]`, so `−x + 2y = 0`, so `x = 2y`, so **v = [2, 1]**.
- **λ = 1:** `A − I = [[4, 2], [2, 1]]`, so `2x + y = 0`, so **v = [1, −2]**.
- Check: `A @ [2,1] = [12, 6]` is 6 × `[2,1]` ✓, and `A @ [1,-2] = [1, -2]` is 1 × `[1,-2]` ✓.

### Common mistake: stopping one step early

Writing down `A − λI` (like `[[-1, 2], [2, -4]]`) is **step 2 of the method, not the answer**. The eigenvector comes from **solving** `(A − λI) v = 0`. This is the same step in every example above, so go to the last line each time.

**Two facts to check your work:**

| Fact | Example 3 |
|---|---|
| **Sum of eigenvalues = trace** | 6 + 1 = 7 ✓ |
| **Product of eigenvalues = det** | 6 × 1 = 6 ✓ |

---

## 3. NumPy: `np.linalg.eig`

**Syntax:** `values, vectors = np.linalg.eig(A)`

```python
A = np.array([[2, 1],
              [1, 2]])
values, vectors = np.linalg.eig(A)

print(values)      # [3. 1.]   -> the eigenvalues
print(vectors)
# [[ 0.7071 -0.7071]
#  [ 0.7071  0.7071]]
```

| Point | Meaning |
|---|---|
| **Eigenvectors are the COLUMNS** | `vectors[:, i]` goes with `values[i]`, not the rows |
| **Unit length** | each column has length 1, so `[1, 1]` shows up as `[0.7071, 0.7071]` |
| **Sign and order can differ** | `[-0.7071, 0.7071]` is the same eigenvector as `[1, -1]`. The order of eigenvalues is **not guaranteed**: `D` above gives `[2, 3]`, while `A` gives `[3, 1]` |
| **Complex numbers** | on some NumPy versions the values print like `3.+0.j`. That means plain `3`. The `+0.j` is a zero imaginary part |

**Always check one pair.** Use the **matrix name from your own code**, and match the index of the vector and the value:

```python
v = vectors[:, 1]                                 # the SECOND eigenvector (a column)
print(np.allclose(A @ v, values[1] * v))          # True   -> A v = λ v, with the matching values[1]
```

- **Use the same variable names as your own code.** `B @ v` in an `A` problem checks the wrong matrix (or gives a `NameError`).

**Rotation has no real eigenvector:** the 90° rotation matrix turns **every** vector, so nothing only gets stretched. The eigenvalues are imaginary.

```python
R = np.array([[0, -1],
              [1,  0]])
print(np.linalg.eig(R)[0])      # [0.+1.j 0.-1.j]   -> imaginary: no real eigenvalue
```

---

## 4. Symmetric matrices and `np.linalg.eigh`

A **symmetric** matrix (`A = Aᵀ`, File 08) is special:
- Its eigenvalues are **always real**.
- Its eigenvectors are **perpendicular** (dot product 0, File 07).

**Syntax:** `values, vectors = np.linalg.eigh(A)`

```python
A = np.array([[2, 1],
              [1, 2]])
values, vectors = np.linalg.eigh(A)

print(values)      # [1. 3.]   -> eigh gives eigenvalues in INCREASING order
print(vectors)
# [[-0.7071  0.7071]
#  [ 0.7071  0.7071]]
```

- **`eigh` is for symmetric matrices only.** It is faster and more reliable than `eig`.
- **Covariance matrices are symmetric**, so PCA (File 10) uses `eigh`.

### Check that the eigenvector columns are perpendicular with length 1

```python
print(np.allclose(vectors.T @ vectors, np.eye(2)))    # True
```

- If the columns are perpendicular with length 1, then **`Vᵀ V = I`**: the off-diagonal entries are dot products of 0, and the diagonal entries are lengths squared, which equal 1.
- When asked for **which function**, name it: **`eigh`** for a symmetric matrix.

### Do not mix up two checks

| Check | Code | It tests |
|---|---|---|
| Is `A` symmetric? | `np.array_equal(A, A.T)` | symmetry |
| Do the eigenvectors rebuild `A`? | `np.allclose(V @ np.diag(values) @ V.T, A)` | the decomposition |
| Are the eigenvector columns perpendicular and of length 1? | `np.allclose(vectors.T @ vectors, np.eye(2))` | `Vᵀ V = I` |

---

## 5. Diagonalization and powers

**Maths:** `A = V Λ V⁻¹`, where `V` has the eigenvectors as its columns and `Λ` is the diagonal matrix of eigenvalues.

```python
A = np.array([[2, 1],
              [1, 2]])
values, vectors = np.linalg.eig(A)

print(np.allclose(vectors @ np.diag(values) @ np.linalg.inv(vectors), A))    # True   -> rebuilds A
```

- The **last factor is the inverse** of `V`: `V Λ V⁻¹`, not `V Λ V`.
- For a **symmetric** matrix with `eigh`, `V⁻¹ = Vᵀ`, so you can write `V @ np.diag(values) @ V.T`.

**Powers are easy**, because only the eigenvalues get the power. `A³ = V Λ³ V⁻¹`, so the eigenvalues of `A³` are `3³ = 27` and `1³ = 1`.

```python
print(np.linalg.matrix_power(A, 3))
# [[14 13]
#  [13 14]]
```

- **Rule:** if `A` has eigenvalue `λ`, then `Aᵏ` has eigenvalue `λᵏ` and the **same eigenvectors**. Eigenvalues 2 and 3 give `A²`: 4 and 9, and `A³`: 8 and 27.

### `matrix_power` vs `**` (same idea as `@` vs `*`)

```python
A = np.array([[2, 1],
              [1, 2]])
print(np.linalg.matrix_power(A, 2))     # [[5 4] [4 5]]   -> A @ A, matrix multiplication
print(A ** 2)                           # [[4 1] [1 4]]   -> squares EACH ENTRY
```

- **Only `matrix_power` follows the eigenvalue rule:** `[[5, 4], [4, 5]]` has eigenvalues 9 and 1.
- `A ** 2` (entry by entry) has eigenvalues 5 and 3, so the rule does **not** apply.

---

# Part B: SVD (Singular Value Decomposition)

## 6. What SVD is, and its shapes

Eigenvalues work only for **square** matrices. **SVD works for any matrix**, even `(6, 4)`.

**Maths:** `A = U Σ Vᵀ`

- **U**: perpendicular columns (left directions)
- **Σ**: diagonal matrix of **singular values** `s₁ ≥ s₂ ≥ ... ≥ 0`. They are always non-negative and sorted largest first.
- **Vᵀ**: perpendicular rows (right directions)

**Syntax:** `U, s, Vt = np.linalg.svd(A, full_matrices=False)`

```python
K = np.ones((6, 4))

U, s, Vt = np.linalg.svd(K, full_matrices=False)    # compact version (use this)
print(U.shape, s.shape, Vt.shape)                   # (6, 4) (4,) (4, 4)

U, s, Vt = np.linalg.svd(K)                         # full version
print(U.shape)                                      # (6, 6)
```

### Work out `k` first (common mistake)

For `A` of shape `(m, n)`, take **`k = min(m, n)`** and put the **number** into the shapes:

| For `A` of shape `(m, n)` | `full_matrices=False` | default (full) |
|---|---|---|
| `U` | `(m, k)` | `(m, m)` |
| `s` | `(k,)` | `(k,)` |
| `Vt` | `(k, n)` | `(n, n)` |

- **`A (5, 3)`:** `k = min(5, 3) = 3`, so `U (5,3)`, `s (3,)`, `Vt (3,3)`. In the full version, `U` is `(5, 5)` and `s` is still `(3,)`.
- **`A (6, 4)`:** `k = 4`, so `U (6,4)`, `s (4,)`, `Vt (4,4)`.
- Write **numbers**, not the letter `k`.
- **`s` is a 1D array**, not a diagonal matrix. Use `np.diag(s)` to build the matrix.
- **`np.linalg.svd` returns `Vt` (already transposed).** Don't transpose it again.

---

## 7. Rebuild, and rank from SVD

**Rebuild with `U @ np.diag(s) @ Vt`** (writing the `svd` call alone is not a rebuild):

```python
M = np.array([[1, 1],
              [1, 1],
              [0, 0]])                  # rank 1: both columns are the same
U, s, Vt = np.linalg.svd(M, full_matrices=False)

print(s)                                           # [2. 0.]
print(np.allclose(U @ np.diag(s) @ Vt, M))         # True   -> U Σ Vᵀ gives M back
```

**Rank = the number of non-zero singular values.**

```python
print(np.linalg.matrix_rank(M))         # 1
print(np.sum(s > 1e-10))                # 1   -> count the singular values above a tiny cutoff
```

- Use a small cutoff like `1e-10`, not `> 0`, because float errors can leave a value like `1e-17`.
- **Count carefully.** `s = [5, 2, 0]` has two non-zero values, so the **rank is 2**. `s = [7, 3, 0, 0]` also has two, so the **rank is 2** (not 3, and not 4).

---

## 8. SVD and eigenvalues

**Link:** the singular values of `A` are the **square roots of the eigenvalues of `AᵀA`**.

```python
Q = np.array([[1, 2],
              [3, 4],
              [5, 6]])                   # (3, 2)
U, s, Vt = np.linalg.svd(Q, full_matrices=False)
print(s)                                 # [9.5255 0.5143]

ev = np.linalg.eigvalsh(Q.T @ Q)         # eigenvalues of QᵀQ, increasing order
print(np.sqrt(ev[::-1]))                 # [9.5255 0.5143]   -> same as s
```

- **Three parts, all needed:** (1) `eigvalsh(A.T @ A)`, (2) `np.sqrt(...)` (the square root), (3) `[::-1]` (reverse, because `eigvalsh` gives increasing order and `s` is decreasing).
- Use **the matrix name from the question** (`A`, not `Q`, if the question says `A`).

### Shape of `AᵀA` (common mistake, twice)

> **`A` is `(m, n)`. Then `Aᵀ A` is `(n, n)`, and `A Aᵀ` is `(m, m)`.**

- For `A (200, 8)`: `A.T @ A` is `(8, 8)`, from `(8, 200) @ (200, 8)`.
- The inner number `200` cancels. The outer numbers stay.

### Why `eigvalsh` works here

**`AᵀA` is always symmetric** (`(AᵀA)ᵀ = AᵀA`). That is the reason you can use the symmetric version, which is faster and gives real values. "It is fast" is a bonus, not the reason.

```python
X = np.random.default_rng(0).normal(size=(200, 8))
print((X.T @ X).shape)                   # (8, 8)
print(np.allclose(np.sqrt(np.linalg.eigvalsh(X.T @ X)[::-1]),
                  np.linalg.svd(X, compute_uv=False)))    # True
```

**Special case:** if `A` is **symmetric with positive eigenvalues**, the singular values **equal** the eigenvalues. For `[[3, 1], [1, 3]]` the eigenvalues are 4 and 2 (trace 6, det 8), and so are the singular values. For a general matrix, use the square-root rule above.

---

## 9. Low-rank approximation (the idea behind PCA)

> **SVD splits a matrix into simple pieces, ordered from most important to least important. Keep the big pieces and drop the small ones, and you get a good, smaller copy.**

**A "piece"** is a scaled outer product (File 07): `A = s₁ (u₁ v₁ᵀ) + s₂ (u₂ v₂ᵀ) + ...`. The singular value `s` says how big the piece is.

### Example: `P = [[3, 1], [1, 3]]`, singular values 4 and 2

```
piece 1 = 4 × [[0.5,  0.5],     = [[2,  2],
               [0.5,  0.5]]        [2,  2]]

piece 2 = 2 × [[ 0.5, -0.5],    = [[ 1, -1],
               [-0.5,  0.5]]       [-1,  1]]

piece 1 + piece 2 = [[3, 1],
                     [1, 3]]   = P   ✓
```

- **Keep only piece 1** (`k = 1`): the approximation is `[[2, 2], [2, 2]]`.
- **What you lose is piece 2**, whose size is `sqrt(1 + 1 + 1 + 1) = 2`, equal to `s₂`.

### The code (spell `full_matrices` carefully)

```python
def approx(A, k):
    U, s, Vt = np.linalg.svd(A, full_matrices=False)    # full_matrices, not full_matrces
    return U[:, :k] @ np.diag(s[:k]) @ Vt[:k]           # keep the first k pieces
```

- **Shapes:** `U[:, :k]` is `(m, k)`, `np.diag(s[:k])` is `(k, k)`, `Vt[:k]` is `(k, n)`. So `(m,k) @ (k,k) @ (k,n) = (m, n)`, the same shape as `A`.
- **A typo in a keyword** gives `TypeError: svd() got an unexpected keyword argument 'full_matrces'`. Python even suggests the right spelling.

```python
P = np.array([[3, 1], [1, 3]])
print(approx(P, 1))     # [[2. 2.] [2. 2.]]
print(approx(P, 2))     # [[3. 1.] [1. 3.]]    -> k = full rank gives P back EXACTLY
```

### Error rule (sum of SQUARES, then square root)

> **error = square root of (the sum of the squares of the DROPPED singular values)**

- Singular values `[10, 1, 0.1]`, keep `k = 2`: dropped `0.1`, so the error is `sqrt(0.1²) = 0.1`.
- Singular values `[8, 4, 3, 1]`, keep `k = 2`: dropped `3` and `1`, so the error is `sqrt(3² + 1²) = sqrt(10) ≈ 3.16`. **Not** `3 + 1 = 4`.
- This is the same slip as the norm in File 07: **square first, add, then take the root**, never just add.

### Why we care

- At **full rank** you get `A` back **exactly**. At smaller `k` you get a smaller, simpler copy with **little error**.
- A `1000 × 1000` image has 1,000,000 numbers. Keeping `k = 50` pieces needs only `50 × (1000 + 1000 + 1) = 100,050` numbers, and the picture still looks almost the same, because the dropped `s` values are small.
- **PCA (File 10) is this same idea:** keep the directions with the largest values, so you get maximum information with less computation and minimal error.

---

## 10. Which function to use?

| Matrix | Function | Gives |
|---|---|---|
| Any **square** matrix | `np.linalg.eig(A)` | eigenvalues and eigenvectors (can be complex) |
| **Symmetric** matrix (covariance) | `np.linalg.eigh(A)` | real eigenvalues, increasing, perpendicular eigenvectors |
| **Any** matrix (even non-square) | `np.linalg.svd(A, full_matrices=False)` | `U`, `s` (large to small), `Vt` |

- A `(100, 5)` data matrix is not square, so use **`svd`**. `eig` needs a square matrix.
- A 90° rotation has imaginary eigenvalues, so `eig` does **not** give real ones.

---

# Mistakes to remember

| What happened | The fix |
|---|---|
| Wrote `A − λI` and stopped (twice) | That is a step. **Solve `(A − λI) v = 0`** to get the eigenvector |
| Could not type `λ` | Use `x` or `L`, for example `L² − 7L + 6 = 0` |
| `A (5, 3)` shapes written with the wrong `k` | `k = min(m, n)`, and write numbers, not the letter `k` |
| Wrote the `svd` call when asked to rebuild | `U @ np.diag(s) @ Vt` |
| Rank of `[7, 3, 0, 0]` written as 3 | Count the non-zero values: **2** |
| `A.T @ A` for `(200, 8)` written as `(200, 200)` (twice) | It is **`(8, 8)`**: `(n, n)` |
| Singular values from `eigvalsh(A.T @ A)` without the root | `np.sqrt(ev[::-1])`: square root, and reverse the order |
| Said `eigvalsh` works "because it is fast" | It works because **`AᵀA` is symmetric** |
| Error with `[8, 4, 3, 1]`, `k = 2` written as `4` | `sqrt(3² + 1²) = sqrt(10) ≈ 3.16` |
| Said `A ** 2` and `matrix_power(A, 2)` are the same | `matrix_power` is `A @ A`. `A ** 2` squares each entry |
| Said "k = full rank gives the top k values" | You get **`A` back exactly**, with the same shape |

---

## Quick Revision

- **Eigenvector:** `A v = λ v`. It only gets stretched by `λ`. Any multiple of it works too.
- **By hand:** solve `det(A − λI) = 0` (2×2: `λ² − trace·λ + det = 0`). Then solve `(A − λI) v = 0` for **each** λ. Do not stop at `A − λI`.
- **Checks:** sum of eigenvalues = trace, product = det.
- **`np.linalg.eig(A)`** gives `values, vectors`. Eigenvectors are the **columns**: `vectors[:, i]` goes with `values[i]`. Order is not guaranteed. Check with `np.allclose(A @ v, values[i] * v)`.
- **`np.linalg.eigh(A)`** is for symmetric matrices (covariance). The eigenvalues are real and **increasing**, and the eigenvectors are perpendicular: `np.allclose(vectors.T @ vectors, np.eye(n))`.
- **Diagonalization:** `A = V diag(λ) V⁻¹`, with the inverse as the last factor. `Aᵏ` has eigenvalues `λᵏ`.
- **`np.linalg.matrix_power(A, k)`** is `A @ A @ ...`. **`A ** k`** works on each entry.
- **A 90° rotation** has imaginary eigenvalues, so no real eigenvector.
- **SVD:** `U, s, Vt = np.linalg.svd(A, full_matrices=False)`. `k = min(m, n)`. Shapes: `U (m,k)`, `s (k,)`, `Vt (k,n)`. `s` is sorted, large to small, and never negative.
- **Rebuild:** `U @ np.diag(s) @ Vt`. **Rank:** `np.sum(s > 1e-10)`, the number of non-zero singular values.
- **Singular values from eigenvalues:** `np.sqrt(np.linalg.eigvalsh(A.T @ A)[::-1])`. `AᵀA` is `(n, n)` and always symmetric.
- **Low-rank approximation:** `U[:, :k] @ np.diag(s[:k]) @ Vt[:k]`. At full rank it gives `A` back. The error is `sqrt(sum of the squares of the dropped s)`.
- **Which function:** `eig` for a square matrix, `eigh` for a symmetric one (covariance), `svd` for any matrix.

---

## Videos to revisit (free, on YouTube)

Watch these when you want to recall an idea, after you have done the practice.

| Video | What it helps you recall |
|---|---|
| [Eigenvectors and eigenvalues (3Blue1Brown, chapter 14, about 17 minutes)](https://www.youtube.com/watch?v=PFDu9oVAE-g) (also on the [lesson page](https://3blue1brown.com/lessons/eigenvalues)) | It shows eigenvectors as the vectors that are only stretched, never turned, and how `det(A − λI) = 0` finds the eigenvalues (sections 1 to 5). It works best if the determinant video (chapter 6) is fresh. |
| Steve Brunton, "Singular Value Decomposition (SVD): Overview" and "Mathematical Overview" (the [full list of his SVD videos is here](https://classcentral.com/classroom/youtube-singular-value-decomposition-80323), with the YouTube links) | They explain `U`, `s` and `Vt`, rank, and what each piece of the SVD means (sections 6 to 8). |
| Steve Brunton, "Singular Value Decomposition (SVD): Matrix Approximation" and "SVD: Image Compression [Python]" (same list) | They show the low-rank approximation of section 9 in code, and why keeping only the top pieces still looks almost the same. |
| [Essence of linear algebra, full playlist (3Blue1Brown)](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) | It has the transformation, determinant and inverse chapters that eigenvalues build on. |

---

## Video resources (if you forget this file)

Why this file: eigenvalues and SVD scored 69%, and you stopped one step early (before the eigenvector) twice.

| Video | Language | What it contains |
|---|---|---|
| "Eigenvalues and Eigenvectors | Eigen Values Examples | Eigen Vectors Examples" (channel: Dr. Gajendra Purohit) | Hindi | The full by-hand method: det(A - lambda I) = 0, then the eigenvector. https://www.youtube.com/watch?v=GICp5jmoIg0 |
| 3Blue1Brown, "Essence of linear algebra", Chapter 14 (Eigenvectors and eigenvalues) and Chapter 15 (A quick trick for computing eigenvalues) | English | The picture of what an eigenvector is, plus the 2x2 shortcut you use. Free at https://www.3blue1brown.com/topics/linear-algebra |
| "Singular Value Decomposition" playlist (channel: Steve Brunton), start with "SVD: Overview", then "Matrix Approximation" | English | What U, S and Vt are, and low-rank approximation (your k-term formula). |
| "Principal Component Analysis (PCA), Step-by-Step" (channel: StatQuest with Josh Starmer) | English | PCA through SVD, so it also prepares you for File 10. https://www.youtube.com/watch?v=FgakZw6K1QQ |

Note: where no link is shown, search the exact title plus the channel name.