# 07 - Vectors, Dot Product and Distances (Final Notes)

Phase 1 : NumPy + Linear Algebra

```python
import numpy as np
```

> **The big idea:** an AI model turns a word, sentence or image into a **vector** (a list of numbers, often 384 to 1536 of them). Everything here is the **same maths as JEE 2D and 3D vectors**, just with more components.

---

# Part A: Vectors

## 1. What is a vector?

- A **scalar** has only a magnitude (5 kg, 20 °C).
- A **vector** has **magnitude and direction** (velocity 5 m/s towards east).
- JEE notation: **v = 3i + 4j**. The numbers `3` and `4` are the **components**.
- In NumPy, a vector is a 1D array of its components.

| Maths | NumPy |
|---|---|
| v = 3i + 4j | `np.array([3, 4])` |
| w = 2i + 3j + 6k | `np.array([2, 3, 6])` |
| 5i - 2j + 4k | `np.array([5, -2, 4])` |
| An n-dimensional vector | An array of shape `(n,)` |

```python
v = np.array([3, 4])         # 3i + 4j
w = np.array([2, 3, 6])      # 2i + 3j + 6k
print(v.shape, w.shape)      # (2,) (3,)
```

**The unit vectors along the axes:**

| Vector | NumPy | Not to confuse with |
|---|---|---|
| `i` | `[1, 0, 0]` | `[5, 0, 0]` is `5i` |
| `j` | `[0, 1, 0]` | |
| `k` | `[0, 0, 1]` | |

- **`i` has length 1.** A number in front of it (`5i`) makes the vector longer.
- **Position vector** of a point P(x, y) is the vector from the origin to P: `OP = x i + y j`.

---

## 2. Adding, subtracting and scaling vectors

**Maths:** add or subtract **component by component**. A number multiplies every component.

Let **a = 2i + 3j** and **b = i - j**:

- a + b = **3i + 2j**
- a - b = **i + 4j**
- 3a = **6i + 9j**
- -a = **-2i - 3j**

```python
a = np.array([2, 3])
b = np.array([1, -1])

print(a + b)     # [3 2]
print(a - b)     # [1 4]
print(3 * a)     # [6 9]
print(-a)        # [-2 -3]
```

- These are the **element-wise operations** from File 04. The **triangle and parallelogram laws** are the same thing drawn as a picture.

**Vector from A to B** (a JEE favourite) is **AB = B - A** (head minus tail):

```python
A = np.array([1, 2])
B = np.array([4, 6])
print(B - A)     # [3 4]   -> AB = 3i + 4j
```

```python
# a = 4i - j + 2k and b = i + 3j - k
a = np.array([4, -1, 2])
b = np.array([1, 3, -1])
print(a + b)          # [5 2 1]
print(2 * a - b)      # [ 7 -5  5]

P = np.array([1, 2, 3])
Q = np.array([4, 0, 5])
print(Q - P)          # [ 3 -2  2]   -> vector from P to Q
```

---

## 3. Magnitude (norm)

**Maths:** for v = x i + y j + z k,

**|v| = sqrt(x² + y² + z²)**

- v = 3i + 4j gives |v| = sqrt(9 + 16) = **5**
- w = 2i + 3j + 6k gives |w| = sqrt(4 + 9 + 36) = sqrt(49) = **7**

**NumPy:** `np.linalg.norm(v)`, or by hand with File 04 tools: `np.sqrt(np.sum(v ** 2))`.

```python
v = np.array([3, 4])
w = np.array([2, 3, 6])

print(np.linalg.norm(v))            # 5.0
print(np.linalg.norm(w))            # 7.0
print(np.sqrt(np.sum(v ** 2)))      # 5.0   -> same thing by hand
```

### Common mistake: sum of SQUARES, not sum of components

For `a = (2, 2, 1)`:

```python
a = np.array([2, 2, 1])
print(np.sum(a))                      # 5     -> WRONG, this is just 2 + 2 + 1
print(np.sqrt(np.sum(a ** 2)))        # 3.0   -> RIGHT: sqrt(4 + 4 + 1) = sqrt(9) = 3
```

- The norm is the length, so **square each component, add, then take the root**.
- A wrong norm also spoils the unit vector, because the unit vector divides by it.

**Other norms** (used in ML regularization):

| Name | Maths | NumPy | For v = (3, 4) |
|---|---|---|---|
| **L2** (default) | `sqrt(x² + y²)` | `np.linalg.norm(v)` | `5.0` |
| **L1** | `\|x\| + \|y\|` | `np.linalg.norm(v, 1)` | `7.0` |
| **L-infinity** | `max(\|x\|, \|y\|)` | `np.linalg.norm(v, np.inf)` | `4.0` |

```python
u = np.array([1, 2, 2])
print(np.linalg.norm(u))        # 3.0   -> L2: sqrt(1 + 4 + 4)
print(np.linalg.norm(u, 1))     # 5.0   -> L1: 1 + 2 + 2
```

- **Norm = length of the vector.** L2 is the "usual" length.

---

## 4. Unit vector

**Maths:** a **unit vector** has length 1 and points in the same direction.

**v-hat = v / |v|**

- v = 3i + 4j, |v| = 5, so **v-hat = (3/5)i + (4/5)j**
- Check: sqrt((3/5)² + (4/5)²) = sqrt(9/25 + 16/25) = **1** ✓

```python
v = np.array([3, 4])
u = v / np.linalg.norm(v)

print(u)                        # [0.6 0.8]
print(np.linalg.norm(u))        # 1.0      -> always check: a unit vector has norm 1
```

- For a = (2, 2, 1): |a| = 3, so the unit vector is `[2/3, 2/3, 1/3]` = `[0.6667 0.6667 0.3333]`.
- For w = (2, 3, 6): `[2/7, 3/7, 6/7]` = `[0.2857 0.4286 0.8571]`.
- **Direction of AB** (a unit vector along AB), with A = (1, 2) and B = (4, 6):

```python
AB = B - A                              # [3 4]
print(AB / np.linalg.norm(AB))          # [0.6 0.8]
```

- **Division by the norm is a broadcast** (File 06): `(n,) / scalar`.
- **Zero vector:** its norm is 0, so dividing gives `nan` (0/0). It has no direction.

---

# Part B: Dot product

## 5. Dot product (algebraic form)

**Maths:** for a = (a1, a2, a3) and b = (b1, b2, b3),

**a . b = a1 b1 + a2 b2 + a3 b3**

- The result is a **scalar** (a single number), not a vector.
- Basic facts: `i.i = j.j = k.k = 1` and `i.j = j.k = k.i = 0`.

**NumPy** has three ways to write it:

```python
a = np.array([1, 2, 3])
b = np.array([4, -5, 6])

print(np.dot(a, b))      # 12   -> 4 - 10 + 18
print(a @ b)             # 12   -> the @ operator
print(np.sum(a * b))     # 12   -> multiply item by item, then add
```

- **Mistake to avoid:** `a * b` is item-by-item, which gives `[4 -10 18]`, not a single number. The dot product is that **followed by a sum**.

**Properties:** `a.b = b.a`, and `a.a = |a|²`.

```python
a = np.array([2, -1, 3])
b = np.array([1, 4, 2])
print(a @ b)                       # 4    -> 2 - 4 + 6
print(a @ a)                       # 14
print(np.linalg.norm(a) ** 2)      # 14.000000000000002   -> about 14 (tiny float error)
```

---

## 6. Dot product (geometric form), angle and perpendicular

**Maths:**

**a . b = |a| |b| cos(theta)**, so **cos(theta) = (a . b) / (|a| |b|)**

| Dot product | Angle theta | Meaning |
|---|---|---|
| `a.b > 0` | acute (below 90°) | vectors point roughly the same way |
| `a.b = 0` | **exactly 90°** | **perpendicular** (orthogonal) |
| `a.b < 0` | obtuse (above 90°) | vectors point roughly opposite ways |

**Angle example:** a = (1, 0) and b = (1, 1): a.b = 1, |a| = 1, |b| = sqrt(2), so cos(theta) = 1/sqrt(2), so **theta = 45°**.

### A safe angle function

```python
def angle_deg(a, b):
    cos_t = (a @ b) / (np.linalg.norm(a) * np.linalg.norm(b))
    return np.degrees(np.arccos(np.clip(cos_t, -1, 1)))     # clip keeps cos_t inside [-1, 1]

print(angle_deg(np.array([1, 0]), np.array([1, 1])))             # 45.0 (approx.)
print(angle_deg(np.array([1, 1, 0]), np.array([0, 1, 1])))       # 60.0 (approx.)
print(angle_deg(np.array([2, 2, 1]), np.array([1, -2, 2])))      # 90.0   -> perpendicular
```

- `np.arccos` gives **radians**. `np.degrees` converts them.
- **Why `np.clip`?** Tiny rounding errors can make `cos_t` come out as `1.0000000000000002`, and `arccos` then gives `nan`. `np.clip(cos_t, -1, 1)` fixes that.
- **Check your variable names.** Writing `cost_t` instead of `cos_t` gives a `NameError`.

### Perpendicular check

(2, 3) . (3, -2) = 6 - 6 = **0**, so they are perpendicular.

```python
print(np.array([2, 3]) @ np.array([3, -2]))     # 0
```

### Find an unknown so that two vectors are perpendicular

**Steps:** write the dot product, set it to 0, solve for `x`.

`(3, x) . (4, 6) = 0`, so `12 + 6x = 0`, so `x = -12/6 = -2`.

```python
x = -(3 * 4) / 6                                  # -2.0
print(np.array([3, x]) @ np.array([4, 6]))        # 0.0   -> check
```

- For `(2, 3) . (x, 4) = 0`: `2x + 12 = 0`, so `x = -(3 * 4) / 2 = -6.0`.
- **Shortcut in 2D:** the vector perpendicular to `(p, q)` is `(-q, p)`.

---

## 7. Where the dot product shows up

**A weighted sum** (a bill):

```python
price = np.array([5, 8, 2])
qty = np.array([4, 0, 10])
print(price @ qty)       # 40    -> 5*4 + 8*0 + 2*10
```

**A neuron** in a neural network computes `w . x + b`, a dot product plus a constant.

**Outer product** (a table of every pair, same as File 06):

```python
a = np.array([1, 2])
b = np.array([3, 4, 5])

print(np.outer(a, b))
# [[ 3  4  5]
#  [ 6  8 10]]                 -> shape (2, 3)

print(a[:, np.newaxis] * b)    # same result with broadcasting
```

---

# Part C: Distances and similarity

## 8. Euclidean and Manhattan distance

**Maths:** the distance between points A and B is the length of the vector AB:

**d(A, B) = |A - B| = sqrt((x1-x2)² + (y1-y2)² + ...)**

- A = (1, 2), B = (4, 6): AB = (3, 4), so d = sqrt(9 + 16) = **5**
- **Manhattan distance** adds the absolute differences (walking along a grid): 3 + 4 = **7**

```python
A = np.array([1, 2])
B = np.array([4, 6])

print(np.linalg.norm(A - B))       # 5.0   -> Euclidean
print(np.abs(A - B).sum())         # 7     -> Manhattan
print(np.linalg.norm(A - B, 1))    # 7.0   -> same thing
```

```python
P = np.array([2, 3, 6])
Q = np.array([4, 0, 0])
print(np.linalg.norm(P - Q))       # 7.0    -> P - Q = (-2, 3, 6), sqrt(4 + 9 + 36)
print(np.linalg.norm(P - Q, 1))    # 11.0   -> 2 + 3 + 6
```

- **Euclidean distance is the L2 norm of the difference.** Manhattan is the L1 norm of the difference.

---

## 9. Cosine similarity

**Maths:** it is the **cos(theta)** from section 6.

**cos_sim(a, b) = (a . b) / (|a| |b|)**

| Value | Meaning |
|---|---|
| `1` | same direction |
| `0` | perpendicular (unrelated) |
| `-1` | opposite directions |

- It looks at **direction only** and ignores the length.
- **Cosine distance** = `1 - cos_sim`.

```python
def cosine_sim(a, b):
    return (a @ b) / (np.linalg.norm(a) * np.linalg.norm(b))

print(cosine_sim(np.array([1, 0]), np.array([0, 1])))     # 0.0
print(cosine_sim(np.array([1, 0]), np.array([-1, 0])))    # -1.0
print(cosine_sim(np.array([1, 2]), np.array([2, 4])))     # about 1.0 (0.9999999999999998, tiny float error)

A = np.array([1, 1])
B = np.array([4, 5])
print(cosine_sim(A, B))     # 0.9938837346736188   -> close to 1: almost the same direction
```

### Cosine vs Euclidean (key interview question)

`a = (3, 4)`, `c = (6, 8)`: `c` points the **same way** as `a` but is twice as long.

| Measure | Value | Says |
|---|---|---|
| Cosine similarity | `1.0` | identical direction |
| Euclidean distance | `5.0` | not the same point |

- `cosine_sim((3,4), (4,3))` = 24/25 = **0.96**. They point almost, but not exactly, the same way.
- **Use cosine** when only the **direction (meaning)** matters. Example: two documents about the same topic, one short and one long. The longer one has a longer vector, but the same direction.
- **Use Euclidean** when the **actual position or size** matters.

### Why unit vectors give the same ranking (derive it)

This uses the JEE identity `|a - b|² = |a|² + |b|² - 2 a.b` (the cosine rule).

For **unit vectors** (|a| = |b| = 1):

```
|a - b|²  =  |a|² + |b|² - 2 a.b
          =  1 + 1 - 2 cos(theta)
          =  2 - 2 cos(theta)
```

- If the cosine similarity goes **up**, the squared distance goes **down**. So **higher cosine similarity means smaller Euclidean distance**, and both rank neighbours in the **same order**.
- Check: a = (1, 0), b = (0.6, 0.8): a.b = 0.6, and |a - b|² = 0.4² + 0.8² = 0.8 = 2 - 1.2 ✓

---

## 10. All pairs at once (distance and similarity tables)

You learned the shapes in File 06. Now use them.

**Euclidean distance table** for 3 points:

```python
P = np.array([[0, 0],
              [3, 4],
              [6, 8]])                     # (3, 2): 3 points, 2 coordinates

diff = P[:, np.newaxis, :] - P[np.newaxis, :, :]   # (3,1,2) - (1,3,2) -> (3,3,2)
D = np.sqrt((diff ** 2).sum(axis=2))               # sum over the coordinates -> (3,3)
print(D)
# [[ 0.  5. 10.]
#  [ 5.  0.  5.]
#  [10.  5.  0.]]
```

```
 P[:, None, :]  (3,1,2)    P[None, :, :]  (1,3,2)
        \                     /
         v   broadcast       v
        diff  (3,3,2)   cell [i, j] = P[i] - P[j]  (a 2-number vector)
                |
                v   square, then sum over axis=2 (the coordinates), then sqrt
        D  (3,3)        cell [i, j] = distance between point i and point j
```

- `D[0, 2]` = distance between point 0 and point 2 = **10.0**.
- `D[i, j] = D[j, i]` and the diagonal is `0`.

### Which axis? (Common mistake)

> **`axis=k` is the k-th number in the shape. Summing over it removes that number.**

For `diff` with shape `(3, 3, 2)`:

| axis | What it is |
|---|---|
| `axis=0` | point `i` |
| `axis=1` | point `j` (the other point) |
| `axis=2` | the **coordinates** (x, y) |

- `(diff ** 2).sum(axis=2)` gives `(3, 3)`: one distance per pair. ✓
- `(diff ** 2).sum(axis=1)` gives `(3, 2)`: it **adds over the other points `j`**, mixing them into one meaningless number. ✗
- "Row" and "column" only make sense in 2D. In 3D, **count the position in the shape**.

**Cosine similarity table:** normalize each **row** to length 1, then multiply `Zn @ Zn.T`.

```python
Z = np.array([[1, 0],
              [0, 2],
              [3, 4]])

Zn = Z / np.linalg.norm(Z, axis=1, keepdims=True)    # one norm PER ROW -> axis=1 + keepdims
print(Zn)
# [[1.  0. ]
#  [0.  1. ]
#  [0.6 0.8]]

S = Zn @ Zn.T                 # (3,2) @ (2,3) -> (3,3)
print(S)
# [[1.  0.  0.6]
#  [0.  1.  0.8]
#  [0.6 0.8 1. ]]
```

- **Three steps:** (1) normalize the rows, (2) transpose, (3) multiply with `@`. Each cell `S[i, j]` is the cosine similarity of row `i` and row `j`.
- **Per row** needs `axis=1` with `keepdims=True` (the File 06 rule).
- **Without `keepdims`**, `Z / np.linalg.norm(Z, axis=1)` has shapes `(3, 2) / (3,)`, which gives:

```python
# ValueError: operands could not be broadcast together with shapes (3,2) (3,)
```

  The norms have shape `(3,)`, and NumPy compares `(3,)` with the last axis `2`. 3 vs 2 does not match.
- `Zn @ Zn.T` is **matrix multiplication** (File 08 covers it fully).
- A row of all zeros has norm 0, so the division gives `nan`.

**Shape check:**

```python
print(np.ones((4, 3, 2)).sum(axis=1).shape)    # (4, 2)   -> the 3 disappears
```

---

# Part D: Projection

## 11. Projection of one vector on another

**Maths:** the **component of a along b** (JEE).

- **Scalar projection** = `(a . b) / |b|` (a signed length)
- **Vector projection** = `((a . b) / (b . b)) b` (a vector along b)
- **Perpendicular part** = `a - projection`, and it satisfies `(a - projection) . b = 0`.

**Example 1:** a = (3, 4), b = (0, 2):
a.b = 8 and b.b = 4, so the projection = 2 (0, 2) = **(0, 4)**.
Perpendicular part = (3, 4) - (0, 4) = **(3, 0)**.
Scalar projection = 8/2 = **4**.

**Example 2:** a = (2, 3), b = (1, 1):
a.b = 5 and b.b = 2, so the projection = 2.5 (1, 1) = **(2.5, 2.5)**.
Perpendicular part = **(-0.5, 0.5)**. Scalar projection = 5/sqrt(2) = **3.5355**.

```python
def project(a, b):
    return (a @ b) / (b @ b) * b

a = np.array([3, 4])
b = np.array([0, 2])

p = project(a, b)
print(p)                                 # [0. 4.]     -> vector projection
print(a - p)                             # [3. 0.]     -> perpendicular part
print((a @ b) / np.linalg.norm(b))       # 4.0         -> scalar projection
print((a - p) @ b)                       # 0.0         -> check: perpendicular part . b = 0
```

- **The three things to give:** vector projection, perpendicular part, and scalar projection. The scalar projection is easy to forget.
- **Do the check with `b`:** `(a - p) @ b = 0`. (`(a - p) @ p` also gives 0, because `p` lies along `b`.)

> **Why this matters:** projection is the core of **PCA** (File 10): projecting data onto the best direction. It also explains how a dot product measures "how much of `a` lies along `b`".

---

## Quick Revision

- **Vector** = components in `i, j, k` = a 1D array. `i = [1, 0, 0]`, and `5i = [5, 0, 0]`.
- **AB = B - A** (head minus tail). Add and scale vectors component by component.
- **Norm** = `sqrt(sum of SQUARES)`, not the sum of components. `np.linalg.norm(v)`. L1: `np.linalg.norm(v, 1)`.
- **Unit vector** = `v / |v|`, and its norm is 1. The zero vector gives `nan`.
- **Dot product** = `a @ b` = sum of products = a scalar. `a * b` is not a dot product.
- **cos(theta) = a.b / (|a||b|)**. `a.b = 0` means perpendicular. Use `np.clip` before `arccos`.
- **Unknown for perpendicular:** write `a.b = 0` and solve.
- **Euclidean** = `np.linalg.norm(A - B)`. **Manhattan** = `np.linalg.norm(A - B, 1)`.
- **Cosine similarity** looks at direction only. Use it for text and embeddings.
- **For unit vectors:** `|a - b|² = 2 - 2 cos(theta)`, so higher cosine means smaller distance (same ranking).
- **`axis=k` is the k-th number in the shape.** Distance table: sum over `axis=2`. Per-row norm: `axis=1, keepdims=True`.
- **Cosine table:** normalize rows, then `Zn @ Zn.T`.
- **Projection:** `(a @ b) / (b @ b) * b`. Give the vector, the perpendicular part, and the scalar projection `(a @ b) / |b|`. Check `(a - p) @ b = 0`.

---

## Videos to revisit (free, on YouTube)

Watch these when you want to recall an idea, after you have done the practice.

| Video | What it helps you recall |
|---|---|
| [Vectors, what even are they? (3Blue1Brown, Essence of linear algebra, chapter 1)](https://3blue1brown.com/topics/linear-algebra) | It builds the picture of a vector as an arrow with i and j components, which matches sections 1 to 4 (add, scale, norm, unit vector). |
| [Dot products and duality (3Blue1Brown, chapter 9, about 14 minutes)](https://3blue1brown.com/lessons/dot-products) | It shows the dot product as a projection, which explains a·b = (length of a) × (length of b) × cos θ and the projection formula in sections 6 and 11. |
| "Cosine Similarity, Clearly Explained!!!" (search this exact title on YouTube; I could not confirm a direct link) | It explains cosine similarity in plain steps, which matches section 9. |
| [Essence of linear algebra, full playlist (3Blue1Brown)](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) | It is the full free series that Files 07, 08 and 09 follow. |

---

## Video resources (if you forget this file)

Why this file: dot product, norm and cosine are the base of embeddings and RAG, and you scored 71%.

| Video | Language | What it contains |
|---|---|---|
| 3Blue1Brown, "Essence of linear algebra", Chapter 1 (Vectors) and Chapter 9 (Dot products and duality) | English | Pictures of what a vector and a dot product mean; the best intuition video for this topic. Lessons are also free at https://www.3blue1brown.com/topics/linear-algebra |
| "Linear Algebra Full Course in Hindi - Machine Learning" (channel: Digital Daru) | Hindi | Vectors, dot product and matrix basics for machine learning, in Hindi. |
| "Complete Linear algebra for Machine Learning in Hindi" (channel: Data Dissection) | Hindi | Dot product as projection onto another vector, in Hindi. |
| "Chai aur Numpy" (channel: Chai aur Code) | Hindi | Later part covers dot product and cosine similarity as used in vector databases. |

Note: search the exact title plus the channel name; I could not open the YouTube links directly.