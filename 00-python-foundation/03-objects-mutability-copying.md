# 03 — Objects, Mutability and Copying

> **Phase 0 · Step 3 of 7.** This is the topic behind most "weird Python bugs". Read the **story** first; the rest is easy after that.
> Order: **names and objects → `is` vs `==` → mutable vs immutable → copying → 3 classic traps.**

---

## 1. Names and objects (the story)

> **Story.** Think of a **sticky note** and a **box**.
> - The **box** is the object (the real value, like `[1, 2, 3]`).
> - The **sticky note** is the variable name.
> - `a = [1, 2, 3]` puts a note called `a` on a new box.
> - `b = a` does **not** make a new box. It sticks a **second note** `b` on the **same box**.
> - If you change what is inside the box using note `a`, note `b` sees the change, because it is the same box.

```text
a = [1, 2, 3]            b = a

  a ---+                   a ---+
       v                        v
    [1, 2, 3]                [1, 2, 3]  <--- same box
                                ^
                           b ---+
```
```python
a = [1, 2, 3]
b = a                  # second name, same list
b.append(4)
print(a)               # [1, 2, 3, 4]    a changed too!
print(a is b)          # True            same box
```

### Remember
- **Assignment never copies.** `b = a` only adds another name.
- A variable stores a **reference** (address) to the object, not the object itself. (Java: object variables work the same way.)

---

## 2. `is` vs `==`

### What it is
- `==` asks: **do they have the same value?**
- `is` asks: **are they the very same object?** (same box)
- `id(x)` shows the object's identity number.

### Syntax
```
a == b        # same value?
a is b        # same object?
id(a)         # identity number
```

### Example
```python
a = [1, 2]
b = [1, 2]
c = a
print(a == b)        # True    same value
print(a is b)        # False   two different boxes
print(a is c)        # True    one box, two names
```

### Remember
- Use `==` to compare values. Use `is` **only** for `None` (`x is None`).
- ⚠️ Small ints and some strings may look "the same object" because Python reuses them, so never use `is` to compare numbers or text.
- 🎯 **Interview:** `is` compares identity, `==` compares value (Java: `==` vs `.equals()`).

---

## 3. Mutable vs immutable

### What it is
- **Mutable** = the object can be **changed in place** (same box, new contents).
- **Immutable** = the object **cannot be changed**; "changing" makes a **new** box.

| Mutable (can change) | Immutable (cannot change) |
|---|---|
| `list`, `dict`, `set`, your own class objects | `int`, `float`, `str`, `bool`, `tuple`, `None` |

### 3.1 Immutable: a new box every time
```python
x = 10
print(id(x))          # some number, e.g. 140...
x = x + 1             # makes a NEW int object, x now points to it
print(x)              # 11

s = "hi"
t = s
s = s + "!"           # new string; t still points to the old one
print(s, t)           # hi! hi
```
- Because `int` and `str` cannot change, `b = a` is **safe** for them.

### 3.2 Mutable: same box, new contents
```python
a = [1, 2]
b = a
a.append(3)
print(b)              # [1, 2, 3]     both see it
```

### 3.3 Function arguments (pass by object reference)
> **Story.** When you call a function, you hand it the **sticky note**, not a copy of the box. A mutable box can be changed inside the function; an immutable one cannot.
```python
def add_item(items):
    items.append("new")      # changes the caller's list

def add_one(n):
    n = n + 1                # only changes the local name

data = []
add_item(data)
print(data)                  # ['new']

num = 5
add_one(num)
print(num)                   # 5   (unchanged)
```
- ⚠️ A function that changes its argument is a **side effect**. Prefer returning a new value.

### 3.4 Immutable tuple holding a mutable list
```python
t = (1, [2, 3])
t[1].append(4)               # the list inside CAN change
print(t)                     # (1, [2, 3, 4])
# t[0] = 9                   # TypeError (tuple itself is fixed)
```
- The tuple fixes **which objects** it holds, not what is inside them.

### 3.5 `+=` vs `= +` on lists (same look, different result)
```python
a = [1, 2]
b = a
a += [3]               # changes the SAME list in place
print(b)               # [1, 2, 3]    b sees it

a = [1, 2]
b = a
a = a + [3]            # builds a NEW list, a now points to it
print(b)               # [1, 2]       b is untouched
```
- For lists, `+=` means "extend in place". For ints and strings `+=` always makes a new object.

### 3.6 `del` and when objects disappear
```python
a = [1, 2, 3]
b = a
del a                  # removes the NAME a only, not the list
print(b)               # [1, 2, 3]    list still alive because b points to it
```
- Python **counts** how many names point to an object. When the count reaches **0**, the object is removed from memory automatically (garbage collection). You never free memory yourself (Java is the same).

---

## 4. Copying

### What it is
- To get a **new box** you must copy on purpose.
- **Shallow copy:** new outer box, but the inner boxes are still shared.
- **Deep copy:** new outer box **and** new inner boxes (fully separate).

### Syntax
```
b = a.copy()              # shallow  (list, dict, set)
b = a[:]                  # shallow  (list)
b = list(a)               # shallow
import copy
b = copy.copy(a)          # shallow
b = copy.deepcopy(a)      # deep
```

### 4.1 Shallow copy works for flat lists
```python
a = [1, 2, 3]
b = a.copy()
b.append(4)
print(a, b)               # [1, 2, 3] [1, 2, 3, 4]    separate
```

### 4.2 Shallow copy fails for nested lists
```text
a = [[1, 2], [3, 4]]       b = a.copy()

 a --> [ . , . ]            b --> [ . , . ]     <- 2 different outer boxes
          |   |                      |   |
          v   v                      v   v
        [1,2] [3,4]  <---------- same inner boxes (shared!)
```
```python
a = [[1, 2], [3, 4]]
b = a.copy()                 # shallow
b[0].append(99)
print(a)                     # [[1, 2, 99], [3, 4]]    a changed!
```

### 4.3 Deep copy
```python
import copy
a = [[1, 2], [3, 4]]
c = copy.deepcopy(a)
c[0].append(99)
print(a)                     # [[1, 2], [3, 4]]        safe
print(c)                     # [[1, 2, 99], [3, 4]]
```

### 4.4 Copying a dict, and your own objects
```python
import copy
cfg = {"name": "a", "tags": ["x"]}
shallow = cfg.copy()               # or dict(cfg), or {**cfg}
deep = copy.deepcopy(cfg)
cfg["tags"].append("y")
print(shallow["tags"])             # ['x', 'y']   shared inner list
print(deep["tags"])                # ['x']        independent
```
- `copy.copy(obj)` and `copy.deepcopy(obj)` also work on **your own class objects** (Topic 06).
- Slices copy too: `a[:]` is a shallow copy, `a[1:3]` is a new list.

### Which copy?
| Situation | Use |
|---|---|
| flat list / dict (numbers, strings) | `.copy()` |
| nested (list of lists, dict of lists) | `copy.deepcopy(...)` |
| you never change it | no copy needed |

---

## 5. Three classic traps

### Trap 1: the grid `[[0] * 3] * 3`
> `*` repeats the **same inner box** three times, so all rows are one list.
```python
bad = [[0] * 3] * 3
bad[0][0] = 1
print(bad)                   # [[1, 0, 0], [1, 0, 0], [1, 0, 0]]   all rows changed

good = [[0] * 3 for _ in range(3)]    # a NEW row each time
good[0][0] = 1
print(good)                  # [[1, 0, 0], [0, 0, 0], [0, 0, 0]]
```

### Trap 2: mutable default argument
> The default value is created **once**, when the function is defined, and then shared by every call.
```python
def add(x, bucket=[]):          # BAD
    bucket.append(x)
    return bucket

print(add(1))                   # [1]
print(add(2))                   # [1, 2]      surprise: same list again

def add_safe(x, bucket=None):   # GOOD
    if bucket is None:
        bucket = []
    bucket.append(x)
    return bucket

print(add_safe(1))              # [1]
print(add_safe(2))              # [2]
```
- **Rule:** never use `[]`, `{}` or `set()` as a default. Use `None` and create it inside.

### Trap 3: `+=` on a list inside a tuple
```python
t = (1, [2, 3])
try:
    t[1] += [4]                 # the list changes, then the tuple refuses
except TypeError as e:
    print("error:", e)          # error: 'tuple' object does not support item assignment
print(t)                        # (1, [2, 3, 4])   the list DID change
```
- Know this one for interviews; avoid the pattern in real code.

### Also remember: list in a class body is shared
- A list written in a class body is shared by all objects (Topic 06). Create it in `__init__`.

---

## 6. Use this when building
- **Passing data into a function:** if you must change it, work on a copy: `items = list(items)`.
- **Defaults:** `def f(x, tags=None)`, then `tags = tags or []`.
- **Config dicts:** use `copy.deepcopy(base_config)` before changing per run.
- **Grids / tables:** build with a comprehension, never `[[0] * n] * m`.
- **Dict keys and set items:** must be immutable (hashable), so use `str`, `int` or `tuple`.

---

## 🧠 Quick Revision
- A variable is a **name** stuck on an **object**; `b = a` adds a second name, not a copy.
- `==` compares **values**, `is` compares **identity**; use `is` only with `None`.
- **Mutable:** list, dict, set, objects. **Immutable:** int, float, str, bool, tuple, None.
- Immutable "changes" make a new object; mutable changes happen in place and all names see them.
- Functions get the **reference**: a mutable argument can be changed by the function.
- `.copy()` = shallow (inner objects shared); `copy.deepcopy()` = full separate copy.
- Traps: `[[0]*3]*3`, default `[]`, `t[1] += [x]` on a tuple.
- **Next:** 04 Functions, scope, closures and decorators.