# 02 — Collections: List, Tuple, Dict, Set

> **Phase 0 · Step 2 of 7.** Order: **list → tuple → dict → set → looping helpers → comprehensions → `collections` module.**
> Each concept: **What it is → Syntax → Example → Remember.** Output is in `# comments`.

---

## 0. Which one do I use?

| Type | Brackets | Ordered? | Can change? | Duplicates? | Use it when |
|---|---|---|---|---|---|
| `list` | `[ ]` | yes | yes | yes | you need an ordered group you will add to or remove from. |
| `tuple` | `( )` | yes | **no** | yes | you need a fixed group, like a coordinate `(x, y)`. |
| `dict` | `{k: v}` | yes (insertion order) | yes | keys are unique | you look things up by a name (key). |
| `set` | `{ }` | no | yes | **no** | you need unique items or fast "is it present?" checks. |

---

## 1. List

### What it is
- An **ordered**, **changeable** group of items.
- Items can be of any type, and a list can hold different types together.
- Java closest: `ArrayList`.

### Syntax
```
nums = [1, 2, 3]
nums[0]                  # read by index (starts at 0)
nums[-1]                 # last item
nums[a:b]                # slice (b not included)
nums.append(x)           # add at end
nums.insert(i, x)        # add at position i
nums.extend([x, y])      # add many
nums.remove(x)           # remove first x
nums.pop()               # remove and return last   (pop(i) = at position i)
nums.sort()              # sort in place
sorted(nums)             # new sorted list
len(nums)   x in nums
```

### 1.1 Example
```python
fruits = ["apple", "banana"]
fruits.append("mango")
print(fruits)                 # ['apple', 'banana', 'mango']
fruits.insert(1, "kiwi")
print(fruits)                 # ['apple', 'kiwi', 'banana', 'mango']
fruits.remove("banana")
print(fruits)                 # ['apple', 'kiwi', 'mango']
last = fruits.pop()
print(last, fruits)           # mango ['apple', 'kiwi']
print(fruits[0], fruits[-1])  # apple kiwi
print(len(fruits))            # 2
print("kiwi" in fruits)       # True
```

### 1.2 Slicing and changing
```python
n = [10, 20, 30, 40, 50]
print(n[1:4])        # [20, 30, 40]
print(n[:2])         # [10, 20]
print(n[::-1])       # [50, 40, 30, 20, 10]
n[0] = 99            # lists can be changed
print(n)             # [99, 20, 30, 40, 50]
```

### 1.3 Sorting
```python
nums = [3, 1, 2]
nums.sort()                      # changes nums, returns None
print(nums)                      # [1, 2, 3]
print(sorted([3, 1, 2], reverse=True))    # [3, 2, 1]  (new list)
words = ["pear", "fig", "banana"]
print(sorted(words, key=len))    # ['fig', 'pear', 'banana']   (sort by length)
```
- ⚠️ `x = nums.sort()` gives `x = None`. `sort()` changes the list and returns nothing; `sorted()` returns a new list.
- `key=` takes a function that gives the value to sort by (more in Topic 04).

### 1.4 `append` vs `extend`
```python
a = [1, 2]
a.append([3, 4])
print(a)             # [1, 2, [3, 4]]    one item (a list) added
b = [1, 2]
b.extend([3, 4])
print(b)             # [1, 2, 3, 4]      items added one by one
```

### 1.5 More list tools
```python
a = [3, 1, 2, 1]
print(a.index(1))            # 1       position of the first 1 (ValueError if missing)
print(a.count(1))            # 2       how many 1s
a.reverse()
print(a)                     # [1, 2, 1, 3]
print([1, 2] + [3])          # [1, 2, 3]     join lists
print([0] * 3)               # [0, 0, 0]     repeat
del a[0]
print(a)                     # [2, 1, 3]     delete by position
a.clear()
print(a)                     # []
print(sum([1, 2, 3]), min([4, 2]), max([4, 2]))     # 6 2 4
```

### 1.6 List inside a list (2D / grid)
```python
grid = [[1, 2, 3],
        [4, 5, 6]]
print(grid[1][2])            # 6      row 1, column 2
for row in grid:
    for value in row:
        print(value, end=" ")   # 1 2 3 4 5 6
print()
print([row[0] for row in grid])   # [1, 4]   first column
```
- Build an empty grid with a comprehension (Topic 03, trap 1).

### Remember
- List methods that change the list (`append`, `sort`, `remove`) return `None`.
- `remove(x)` raises `ValueError` if `x` is missing; `pop()` on an empty list raises `IndexError`.
- Copy a list with `a.copy()` or `a[:]`. Plain `b = a` shares the same list (Topic 03).

---

## 2. Tuple

### What it is
- Like a list, but **cannot be changed** (immutable).
- Used for fixed groups: coordinates, RGB colours, function returning two values.

### Syntax
```
t = (1, 2, 3)
single = (5,)            # one item needs a trailing comma
t[0]    len(t)    t.count(x)    t.index(x)
a, b = t                 # unpacking
```

### 2.1 Example
```python
point = (3, 4)
print(point[0])          # 3
x, y = point             # unpacking
print(x, y)              # 3 4
# point[0] = 9           # TypeError: tuple does not support item assignment
print(type((5,)), type((5)))    # <class 'tuple'> <class 'int'>
```

### 2.2 Unpacking (works for lists too)
```python
a, b = 1, 2
a, b = b, a                    # swap
print(a, b)                    # 2 1

first, *rest = [10, 20, 30, 40]
print(first, rest)             # 10 [20, 30, 40]

first, *middle, last = [1, 2, 3, 4, 5]
print(middle)                  # [2, 3, 4]
```
- `*name` collects "the remaining items" into a list.

### 2.3 Tuple tools
```python
t = (1, 2, 2, 3)
print(t.count(2), t.index(3))      # 2 3
print(t + (4,))                    # (1, 2, 2, 3, 4)    makes a NEW tuple
print(t * 2)                       # (1, 2, 2, 3, 1, 2, 2, 3)
print(list(t), tuple([1, 2]))      # [1, 2, 2, 3] (1, 2)    convert both ways
print(min(t), max(t), sum(t), len(t))   # 1 3 8 4
```

### Remember
- A function that `return a, b` really returns a **tuple**.
- Tuples can be **dictionary keys** (lists cannot).

---

## 3. Dictionary

### What it is
- Stores **key → value** pairs. Look up a value by its key, very fast.
- Keys must be **unique** and **unchangeable** (str, int, tuple). Values can be anything.
- Keeps **insertion order**. Java closest: `HashMap`.

### Syntax
```
d = {"name": "Ann", "age": 20}
d["name"]                  # read (KeyError if missing)
d.get("city")              # read safely (None if missing)
d.get("city", "unknown")   # read with a default
d["city"] = "Pune"         # add or change
del d["age"]               # delete
d.pop("city")              # delete and return
"name" in d                # key check
d.keys()   d.values()   d.items()
d.update(other_dict)       # merge
```

### 3.1 Example
```python
student = {"name": "Ann", "age": 20}
student["city"] = "Pune"          # add
student["age"] = 21               # change
print(student)                    # {'name': 'Ann', 'age': 21, 'city': 'Pune'}
print(student["name"])            # Ann
print(student.get("phone"))       # None
print(student.get("phone", "NA")) # NA
print("city" in student)          # True
del student["city"]
print(len(student))               # 2
```

### 3.2 Looping over a dict
```python
marks = {"math": 90, "sci": 80}
for key in marks:
    print(key)                    # math  sci
for value in marks.values():
    print(value)                  # 90  80
for key, value in marks.items():
    print(key, value)             # math 90   sci 80
```
- `for x in d` gives **keys** only. Use `.items()` for key and value together.

### 3.3 Counting with a dict (the most useful pattern)
> **Story:** you read words one by one. For each word, if you have seen it, add 1 to its count; otherwise start at 1.
```python
words = ["a", "b", "a", "c", "a", "b"]
count = {}
for w in words:
    count[w] = count.get(w, 0) + 1
print(count)                      # {'a': 3, 'b': 2, 'c': 1}
```
**Flowchart (one word `w`)**
```text
read next word w
      |
      v
   is w in count?
   | yes                      | no
   v                          v
 old = count[w]          old = 0   (this is what get(w, 0) does)
      \                    /
       v                  v
       count[w] = old + 1
              |
              v
        next word ...
```
- `count.get(w, 0) + 1` does the whole flowchart in one line. A shorter way is `Counter` (section 8).

### 3.4 Merge and nested dicts
```python
a = {"x": 1}
b = {"y": 2}
print({**a, **b})                 # {'x': 1, 'y': 2}   (merge into a new dict)
print(a | b)                      # {'x': 1, 'y': 2}   (Python 3.9+)

person = {"name": "Ann", "address": {"city": "Pune"}}
print(person["address"]["city"])  # Pune
```

### 3.5 More dict tools
```python
d = {"a": 1, "b": 2}
print(d.setdefault("c", 3))        # 3     add "c" only if missing, then return its value
print(d.setdefault("a", 99))       # 1     already there, unchanged
print(d.pop("b"))                  # 2     remove and return
print(d.pop("zzz", "none"))        # none  default avoids KeyError
print(d.popitem())                 # ('c', 3)   removes the LAST added pair
print(dict.fromkeys(["x", "y"], 0))# {'x': 0, 'y': 0}   same value for many keys
print(dict([("k", 1), ("j", 2)]))  # {'k': 1, 'j': 2}   build from pairs
print(dict(name="Ann", age=20))    # {'name': 'Ann', 'age': 20}
d.clear()
print(d)                           # {}
```

### 3.6 Sort a dict
```python
marks = {"Ann": 90, "Bob": 75, "Cy": 85}
print(sorted(marks))                                   # ['Ann', 'Bob', 'Cy']      keys
print(sorted(marks.items(), key=lambda kv: kv[1]))     # [('Bob', 75), ('Cy', 85), ('Ann', 90)]
print(dict(sorted(marks.items(), key=lambda kv: kv[1], reverse=True)))
# {'Ann': 90, 'Cy': 85, 'Bob': 75}
print(max(marks, key=marks.get))                       # Ann    key with the biggest value
print(90 in marks.values())                            # True   value check (slow on big dicts)
```

### Remember
- `d[key]` on a missing key → **KeyError**. Use `.get()` when the key may be missing.
- Do not change a dict's size while looping over it. Loop over `list(d)` instead.
- 🎯 **Interview:** dict lookup is O(1) on average because of **hashing**; keys must be hashable.

---

## 4. Set

### What it is
- An **unordered** group of **unique** items.
- Great for **removing duplicates** and **fast membership checks**.
- Items must be hashable (like dict keys), so no lists inside a set.

### Syntax
```
s = {1, 2, 3}
empty = set()              # {} makes an empty DICT, not a set
s.add(x)    s.remove(x)    s.discard(x)
a | b      # union          a & b    # common
a - b      # only in a      a ^ b    # in one, not both
x in s
```

### 4.1 Example
```python
nums = [1, 2, 2, 3, 3, 3]
unique = set(nums)
print(unique)                     # {1, 2, 3}
unique.add(4)
unique.discard(10)                # no error even if missing
print(sorted(unique))             # [1, 2, 3, 4]
```

### 4.2 Set operations
```python
a = {1, 2, 3}
b = {3, 4}
print(a | b)       # {1, 2, 3, 4}   union
print(a & b)       # {3}            common
print(a - b)       # {1, 2}         only in a
print(a ^ b)       # {1, 2, 4}      in one but not both
print(3 in a)      # True
```

### 4.3 More set tools
```python
a = {1, 2, 3}
a.update([3, 4, 5])                 # add many
print(sorted(a))                    # [1, 2, 3, 4, 5]
print({1, 2} <= {1, 2, 3})          # True    subset  (also .issubset)
print({1, 2, 3} >= {1})             # True    superset
print({1, 2}.isdisjoint({3, 4}))    # True    nothing in common
print(a.pop() in a)                 # False   removes some item (no order)
f = frozenset([1, 2])               # an immutable set: can be a dict key or inside a set
print(f, len(f))                    # frozenset({1, 2}) 2
```

### Remember
- `{}` is an empty **dict**; use `set()` for an empty set.
- A set loses the order, so do not rely on it. `sorted(s)` gives an ordered list.
- `x in set` is much faster than `x in list` on big data.

---

## 5. Looping helpers

### 5.1 `enumerate`: index and item together
**Syntax:** `enumerate(items, start=0)`
```python
for i, fruit in enumerate(["apple", "kiwi"], start=1):
    print(i, fruit)                # 1 apple   2 kiwi
```

### 5.2 `zip`: two lists side by side
**Syntax:** `zip(a, b, ...)` — stops at the shorter one.
```python
names = ["Ann", "Bob"]
marks = [90, 80]
for n, m in zip(names, marks):
    print(n, m)                    # Ann 90   Bob 80
print(dict(zip(names, marks)))     # {'Ann': 90, 'Bob': 80}
```

**When the sizes are different** (3 important cases)
```python
from itertools import zip_longest

names = ["Ann", "Bob", "Cy"]       # 3 items
marks = [90, 80]                   # 2 items

# 1. default: stops at the SHORTER one, extra items are dropped silently
print(list(zip(names, marks)))                         # [('Ann', 90), ('Bob', 80)]

# 2. zip_longest: goes to the LONGER one, fills the gap with a value
print(list(zip_longest(names, marks)))                 # [('Ann', 90), ('Bob', 80), ('Cy', None)]
print(list(zip_longest(names, marks, fillvalue=0)))    # [('Ann', 90), ('Bob', 80), ('Cy', 0)]

# 3. strict=True (Python 3.10+): raises an error if sizes differ
try:
    list(zip(names, marks, strict=True))
except ValueError as e:
    print(e)                       # zip() argument 2 is shorter than argument 1
```
- ⚠️ Default `zip` **hides data loss**: `Cy` simply disappears with no error.
- Use `strict=True` when both lists **must** match (for example texts and their labels). Use `zip_longest` when missing values are allowed.
- `zip` works with 3 or more lists too: `zip(a, b, c)`.
- **Unzip** with `*`: `a, b = zip(*[(1, "x"), (2, "y")])` gives `(1, 2)` and `('x', 'y')`.

### 5.3 Other handy ones
```python
nums = [4, 9, 2]
print(sum(nums), min(nums), max(nums))    # 15 2 9
print(any(n > 8 for n in nums))           # True   (at least one)
print(all(n > 1 for n in nums))           # True   (every one)
print(list(reversed(nums)))               # [2, 9, 4]
```

---

## 6. Comprehensions (a short way to build a collection)

### What it is
- A one-line `for` loop that **builds** a list, set or dict.
- Use it for simple "transform" or "filter" work. If it needs more than one idea, write a normal loop.

### Syntax
```
[expression for item in items]                    # list
[expression for item in items if condition]       # list + filter
{key: value for item in items}                    # dict
{expression for item in items}                    # set
```

### 6.1 From loop to comprehension
```python
# normal loop
squares = []
for n in range(5):
    squares.append(n * n)
print(squares)                       # [0, 1, 4, 9, 16]

# same thing, one line
print([n * n for n in range(5)])    # [0, 1, 4, 9, 16]
```

### 6.2 With a filter
```python
nums = [1, 2, 3, 4, 5, 6]
print([n for n in nums if n % 2 == 0])             # [2, 4, 6]
print([n * 10 for n in nums if n > 4])             # [50, 60]
```
**Flowchart**
```text
for each n in nums
      |
      v
  n % 2 == 0 ?   -- no --> skip n
      | yes
      v
  put n into the new list
```

### 6.3 Dict and set comprehension
```python
words = ["hi", "hello", "hey"]
print({w: len(w) for w in words})       # {'hi': 2, 'hello': 5, 'hey': 3}
print({len(w) for w in words})          # {2, 3, 5}
```
- With if/else, the **condition goes first**: `["even" if n % 2 == 0 else "odd" for n in nums]`.
- Nested loops: `[(a, b) for a in [1, 2] for b in "xy"]` → `[(1,'x'), (1,'y'), (2,'x'), (2,'y')]`.

---

## 7. Sort by a rule (`key=`) and top-K

### Syntax
```
sorted(items, key=function, reverse=False)
max(items, key=function)
```
```python
students = [("Ann", 90), ("Bob", 75), ("Cy", 85)]
print(sorted(students, key=lambda s: s[1]))        # [('Bob', 75), ('Cy', 85), ('Ann', 90)]
print(sorted(students, key=lambda s: s[1], reverse=True)[:2])   # [('Ann', 90), ('Cy', 85)]
print(max(students, key=lambda s: s[1]))           # ('Ann', 90)
```
- `lambda s: s[1]` is a tiny function "give me the second item" (Topic 04).
- **Sort by two rules:** return a tuple. Highest marks first, then name A→Z:
```python
rows = [("Bob", 90), ("Ann", 90), ("Cy", 85)]
print(sorted(rows, key=lambda r: (-r[1], r[0])))    # [('Ann', 90), ('Bob', 90), ('Cy', 85)]
```
- Python's sort is **stable**: equal items keep their old order.
- Sorting text is case-sensitive (`"Z"` before `"a"`); use `key=str.lower` for normal order.
- Top-K with `heapq`: `heapq.nlargest(2, [5, 1, 9, 3])` → `[9, 5]`.

---

## 8. The `collections` module (ready-made helpers)

### 8.1 `Counter`: count anything
```python
from collections import Counter
c = Counter(["a", "b", "a", "c", "a", "b"])
print(c)                      # Counter({'a': 3, 'b': 2, 'c': 1})
print(c["a"])                 # 3
print(c.most_common(2))       # [('a', 3), ('b', 2)]    top 2
print(Counter("banana"))      # Counter({'a': 3, 'n': 2, 'b': 1})
```

### 8.2 `defaultdict`: no more "if key not in"
```python
from collections import defaultdict
groups = defaultdict(list)            # missing key starts as an empty list
for word in ["apple", "avocado", "banana"]:
    groups[word[0]].append(word)
print(dict(groups))                   # {'a': ['apple', 'avocado'], 'b': ['banana']}
```
- `defaultdict(int)` starts missing keys at `0` (for counting); `defaultdict(list)` at `[]` (for grouping).

### 8.3 `deque`: fast add/remove at both ends
```python
from collections import deque
q = deque([1, 2, 3])
q.append(4)            # add right
q.appendleft(0)        # add left
print(q)               # deque([0, 1, 2, 3, 4])
print(q.popleft())     # 0      remove from left (fast; list.pop(0) is slow)
```
- Use for **queues** and "last N items": `deque(maxlen=3)` keeps only the newest 3.
```python
last3 = deque(maxlen=3)
for n in range(5):
    last3.append(n)
print(last3)                 # deque([2, 3, 4], maxlen=3)   old items dropped
last3.rotate(1)
print(last3)                 # deque([4, 2, 3], maxlen=3)   rotate right by 1
```
- More `Counter` tools: `c.update(["a"])` adds counts, `c["zzz"]` gives `0` (no KeyError), `c1 + c2` adds counters, `sum(c.values())` is the total.

### 8.4 `namedtuple`: a tuple with names
```python
from collections import namedtuple
Point = namedtuple("Point", ["x", "y"])
p = Point(3, 4)
print(p.x, p.y)        # 3 4
print(p)               # Point(x=3, y=4)
```
- Later you will use `@dataclass` for this (Topic 09).

---

## 9. Patterns and "use this when building"
| Need | Use |
|---|---|
| remove duplicates | `set(items)` (use `sorted(set(...))` for order) |
| count things | `Counter(items)` / `.most_common(k)` |
| group items by a key | `defaultdict(list)` |
| look up by name | `dict` and `.get(key, default)` |
| keep first N / newest N | slicing `items[:N]` / `deque(maxlen=N)` |
| build a new list from another | list comprehension |
| two lists together | `zip`, or `dict(zip(keys, values))` |

---

## 🧠 Quick Revision
- **list** `[]` ordered + changeable; **tuple** `()` fixed; **dict** `{k: v}` lookup by key; **set** `{}` unique items.
- List: `append insert extend remove pop sort`; they return `None`. `sorted()` returns a new list.
- Slice `a[start:stop:step]`, stop not included. Unpack with `a, b = t` and `first, *rest = items`.
- Dict: `d[k]` (KeyError), `d.get(k, default)`, `.items()` to loop, `d | other` to merge.
- Set: `set()` for empty, `| & - ^` for union, common, difference, one-side-only.
- `enumerate` gives index + item; `zip` pairs lists; `any` / `all` test conditions.
- Comprehension: `[expr for x in items if cond]`; if/else goes **before** the `for`.
- `Counter`, `defaultdict(list)`, `deque`, `namedtuple` from `collections`.
- **Next:** 03 Objects, mutability and copying.