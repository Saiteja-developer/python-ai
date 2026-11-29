# 02 — Collections and Pythonic Loops

> Phase 0 · Python foundation. Collections **hold many values together**. Choosing the right one decides **speed and clarity**.
> `🎯 Interview:` = remember for interviews. `⚠️ Common confusion:` = where beginners get stuck.

---

## 1. The four collections

### 1.1 Definition and syntax
A **collection** holds many objects in one place. Python has four: **list, tuple, dict, set**.
```
my_list  = [item1, item2]          # empty: []
my_tuple = (item1, item2)          # one item needs a comma: (item1,) ; empty: ()
my_dict  = {key1: value1}          # empty: {}
my_set   = {item1, item2}          # empty: set()   (NOT {})
```

### 1.2 Which one to use
| Type | What it is | Ordered | Changeable | Duplicates |
|---|---|---|---|---|
| `list` | A resizable array of items. | Yes | Yes | Allowed |
| `tuple` | A fixed record that cannot change. | Yes | No | Allowed |
| `dict` | A lookup table of `key → value`. | Yes (insertion order) | Yes | Keys are unique |
| `set` | A bag of unique items. | No | Yes | Not allowed |

**Important points**
- **list** = dynamic array. Index and `append` are O(1). **`in` is O(n) (slow).**
- **dict and set** are **hash tables**: lookup, insert and `in` are O(1) on average.
- **Dict keys and set items must be hashable.**

### 1.3 ⚠️ Common confusion: "hashable"
Python finds a dict key by computing its **hash** (a number from its content) and jumping to that slot. This only works if the hash **never changes**. A list can change, so it cannot be a key.
```python
d = {[1, 2]: "x"}          # TypeError: unhashable type: 'list'
d = {(1, 2): "x"}          # works: a tuple of numbers can't change
```
**Rule:** keys must be immutable (`str`, `int`, `tuple` of immutables).

### 1.4 ⚠️ Common confusion: why is `in` faster on a set?
Check 10,000 ids against 1 million ids. **list:** up to 1,000,000 checks per lookup (about 10 billion total). **set:** hash and jump (about 10,000 steps total).
```python
valid_ids = set(big_list)                       # build once
matches = [i for i in other_ids if i in valid_ids]
```
🎯 **Interview:** list vs set membership: O(n) vs O(1). `list.insert(0, x)` and `list.pop(0)` are O(n) (every item shifts). Use `deque` for queues.

---

## 2. List, dict, set: the methods you need

### 2.1 List
**Syntax:**
```
lst.append(item)      lst.extend(iterable)      lst.insert(index, item)
lst.remove(item)      lst.pop() / lst.pop(index)
lst.index(item)       lst.count(item)           item in lst
lst.sort(key=None, reverse=False)      sorted(iterable, key=None, reverse=False)
lst.reverse()         lst.copy()                lst.clear()
len(lst)              lst1 + lst2               lst * n
```
```python
l = [10, 20, 30]
l.append(40)           # [10, 20, 30, 40]       add one at the end
l.insert(1, 15)        # [10, 15, 20, 30, 40]   insert BEFORE index 1
l.remove(20)           # [10, 15, 30, 40]       first 20 removed (ValueError if missing)
l.pop()                # 40   (removes and returns the last)
l.pop(0)               # 10   (removes and returns index 0)   l = [15, 30]

x = [1, 2, 3]
x.extend([7, 8])       # [1, 2, 3, 7, 8]   adds EACH item (any iterable; "ab" gives letters)
x.append([7, 8])       # [1, 2, 3, 7, 8, [7, 8]]   nested, not merged

l = [3, 1, 2, 3]
l.index(3)             # 0    position of the first 3
l.count(3)             # 2
sorted(l)              # [1, 2, 3, 3]   NEW list, l unchanged
l.sort()               # in place, returns None   (bug: l = l.sort())
l.reverse()            # in place         l[::-1] and list(reversed(l)) give reversed copies
c = l.copy()           # shallow copy;  c.clear() empties c only
[1, 2] + [3]           # [1, 2, 3]       [0] * 3  ->  [0, 0, 0]
```
🎯 **Interview:** `append` adds one item (a list becomes nested). `extend` adds each item. `sort()` returns `None`, `sorted()` returns a new list. Both sorts are stable. Costs: `append`/`pop()` O(1); `insert`/`remove`/`pop(i)`/`index`/`count` O(n); sort O(n log n).

### 2.2 Dict
**Syntax:**
```
d[key]   d[key] = value   del d[key]        d.get(key, default)
d.setdefault(key, default)                  d.update(other) / d.update(key=value)
d.pop(key, default)   d.popitem()           d.keys()  d.values()  d.items()
key in d   len(d)     d1 | d2   {**d1, **d2}
dict(zip(keys, values))    dict.fromkeys(keys, value)
{key_expr: value_expr for item in iterable if condition}
```
```python
d = {"id": 101, "text": "Refund"}
d["x"]                     # KeyError: 'x'
d.get("x")                 # None
d.get("x", "normal")       # 'normal'  (never raises, never inserts)
d["priority"] = "high"     # add a new key;  d["id"] = 102 changes an existing key

d.setdefault("status", "open")   # 'open'  key missing, so it is inserted
d.setdefault("id", 0)            # 102     key exists, nothing changes
d.update({"id": 103, "agent": "Ann"})   # merge: 'id' overwritten, 'agent' added
d.pop("agent")                   # 'Ann' (removed and returned);  d.pop("nope", "none") -> 'none'
d.popitem()                      # removes and returns the LAST pair

d = {"id": 103, "text": "Refund"}
list(d.keys())     # ['id', 'text']      keys(), values(), items() are live VIEWS
list(d.items())    # [('id', 103), ('text', 'Refund')]
"id" in d          # True    `in` checks KEYS, not values
for key, value in d.items():
    print(key, value)
```
Merging and building:
```python
a = {"x": 1, "y": 2};  b = {"y": 9, "z": 3}
a | b                          # {'x': 1, 'y': 9, 'z': 3}  right side wins   ({**a, **b} is the same)
dict(zip(["a", "b"], [1, 2]))  # {'a': 1, 'b': 2}
{k: v * 2 for k, v in a.items()}          # {'x': 2, 'y': 4}   dict comprehension
dict.fromkeys(["a", "b"], 0)              # {'a': 0, 'b': 0}
sorted(a.items(), key=lambda kv: kv[1], reverse=True)   # [('y', 2), ('x', 1)]  sort by value
```
🎯 **Interview:** `d[key]` raises `KeyError` if missing. `d.get(key, default)` doesn't, and doesn't insert anything.

### 2.3 Set
**Syntax:**
```
s.add(item)    s.update(iterable)    s.remove(item)    s.discard(item)
a | b   a & b   a - b   a ^ b                   # union, intersection, difference, in-exactly-one
a <= b   a.issuperset(b)   a.isdisjoint(b)      item in s   len(s)   set(iterable)
```
```python
s = {1, 2, 2, 3}          # {1, 2, 3}  duplicates vanish;   set() is EMPTY ({} is a dict)
s.add(4)                  # add (no change if present)      s.update([7, 8])  add many
s.remove(99)              # KeyError if missing             s.discard(99)  no error

a = {1, 2, 3};  b = {3, 4}
a | b      # {1, 2, 3, 4}  in either          a & b    # {3}        in both
a - b      # {1, 2}        in a, not b        a ^ b    # {1, 2, 4}  in exactly one
{1, 2} <= a      # True  subset               a.isdisjoint({9})   # True  nothing in common

sorted(set([3, 1, 3, 2]))      # [1, 2, 3]   duplicates removed AND sorted
```
**Real use:** remove duplicates with `set(ids)`, or ask "**have I seen this before?**". `list(set(...))` does **not** keep order.

### 2.4 Tuple
**Syntax:**
```
t = (a, b, c)     t = (a,)     a, b = t     t[index]   t[start:stop]   t.count(item)   t.index(item)
```
Only two methods: `count` and `index`. Use a tuple for a **fixed record** (`(lat, lng)`). It is hashable if all its items are, so it can be a dict key.
```python
t = (1, 2, 2, 3)
t.count(2)        # 2          t.index(3)    # 3      t[1:3]  # (2, 2)  slicing gives a tuple
t[0] = 5          # TypeError: 'tuple' object does not support item assignment
type((1,))        # <class 'tuple'>   the comma makes the tuple
type((1))         # <class 'int'>     brackets alone do nothing
```

### 2.5 Built-in functions on collections
**Syntax:**
```
len(x)   sum(iterable, start=0)   min/max(iterable, key=None, default=...)
sorted(iterable, key=None, reverse=False)   reversed(seq)   any(iterable)   all(iterable)   range(start, stop, step)
```
```python
nums = [3, 9, 2]
len(nums), sum(nums), min(nums), max(nums)   # (3, 14, 2, 9)
max(["bb", "a"], key=len)    # 'bb'
max([], default=0)           # 0   (without default, an empty list raises ValueError)
any([0, 0, 5])               # True   at least one truthy?
all([1, 2, 0])               # False  ALL truthy?
any([]), all([])             # (False, True)   empty: any is False, all is True
list(range(1, 10, 3))        # [1, 4, 7]
```
`all(len(t) > 0 for t in texts)` = "is every text non-empty?"

---

## 3. Slicing and unpacking

### 3.1 Definition and syntax
- **Slicing** takes part of a sequence into a **new** list (stop is not included).
- **Unpacking** splits a collection into separate variables.
```
seq[start:stop:step]                 seq[:stop]   seq[start:]   seq[::step]   seq[::-1]   seq[:]
first, *middle, last = seq           a, b = b, a            func(*list_or_tuple)       [*list1, *list2]
```

### 3.2 Examples
```python
n = [10, 20, 30, 40, 50]
n[1:3]     # [20, 30]            n[:2]    # [10, 20]          n[3:]   # [40, 50]
n[-2:]     # [40, 50] last two   n[:-1]   # all but the last  n[::2]  # [10, 30, 50]
n[::-1]    # reversed            n[10:]   # []  out-of-range slice is safe;  n[10] is IndexError
"hello"[1:3]   # 'el'  strings slice the same way

f, *m, l = [10, 20, 30, 40, 50]    # f=10, m=[20, 30, 40], l=50
f, *rest = [10, 20, 30]            # rest=[20, 30]
a, _, c = (1, 2, 3)                # _ means "I don't need this one"
(a, b), c = (1, 2), 3              # nested unpacking
a, b = b, a                        # swap
first, *m, last = [1, 2]           # m=[]  the star can be empty
print(*[1, 2, 3])                  # 1 2 3   * spreads items into arguments
```
**Important point:** the starred variable (`*middle`) is **always a list**, even if empty.

---

## 4. Comprehensions

### 4.1 Definition and syntax
A **comprehension** builds a list, dict or set in one line.
```
[expression for item in iterable]                    # list
[expression for item in iterable if condition]       # with filter
[a if condition else b for item in iterable]         # choose a value
{key_expr: value_expr for item in iterable}          # dict
{expression for item in iterable}                    # set
(expression for item in iterable)                    # generator (lazy, one use)
[expression for outer in outers for inner in outer]  # nested: outer loop first
```

### 4.2 ⚠️ Common confusion: the filter is **not** the result
Task: squares of the odd numbers from 1 to 9.
```python
[x for x in range(1, 10) if x % 2 == 1]       # [1, 3, 5, 7, 9]   odd numbers (wrong task)
[x * x for x in range(1, 10) if x % 2 == 1]   # [1, 9, 25, 49, 81]   squares of odd numbers
```
The `if` decides **which items to keep**. The part **before** `for` decides **what to store**.

### 4.3 Examples
```python
texts = ["  Apple  ", "", "Mango"]
cleaned = [t.strip().lower() for t in texts if t.strip()]   # ['apple', 'mango']
{t: len(t) for t in cleaned}                                # {'apple': 5, 'mango': 5}
{t[0] for t in cleaned}                                     # {'a', 'm'}   set comprehension
["even" if x % 2 == 0 else "odd" for x in range(3)]         # ['even', 'odd', 'even']
[(i, j) for i in range(2) for j in range(2)]                # [(0, 0), (0, 1), (1, 0), (1, 1)]
[x for row in [[1, 2], [3, 4]] for x in row]                # [1, 2, 3, 4]   flatten

g = (x * x for x in range(3))
list(g)                  # [0, 1, 4]
list(g)                  # []   a generator is used ONCE
sum(x for x in range(5))        # 10   no list built in memory
any(x > 3 for x in range(5))    # True  stops as soon as it finds one
```
**Important points**
- ⚠️ Two different `if` positions: `... for x in items if cond` **filters** (drops items). `a if cond else b for x in items` **chooses** a value for every item.
- A **generator expression** (round brackets) saves memory.
- If a comprehension gets long or nested, **use a normal loop.**

---

## 5. enumerate and zip

### 5.1 Definition and syntax
- `enumerate(items, start=0)` gives `(index, item)` pairs. `zip(a, b)` walks sequences together.
```
for index, item in enumerate(iterable, start=0):
for a, b in zip(list1, list2):        zip(list1, list2, strict=True)
dict(zip(keys, values))               a_tuple, b_tuple = zip(*list_of_pairs)
from itertools import zip_longest;    zip_longest(list1, list2, fillvalue=0)
```

### 5.2 Examples
```python
ids = [101, 102, 103];  names = ["a", "b", "c"]
list(enumerate(ids, start=1))     # [(1, 101), (2, 102), (3, 103)]
list(zip(ids, names))             # [(101, 'a'), (102, 'b'), (103, 'c')]
dict(zip(ids, names))             # {101: 'a', 102: 'b', 103: 'c'}
list(zip([1, 2], [3, 4], [5, 6])) # [(1, 3, 5), (2, 4, 6)]   3 or more sequences work
nums, letters = zip(*[(1, "a"), (2, "b")])   # "unzip": nums=(1, 2), letters=('a', 'b')
```

### 5.3 ⚠️ Common confusion: `zip` silently drops items
```python
ids = [101, 102, 103];  scores = [0.91, 0.75]
list(zip(ids, scores))                     # [(101, 0.91), (102, 0.75)]   103 vanished, NO error
list(zip(ids, scores, strict=True))        # ValueError: lengths differ (Python 3.10+)

from itertools import zip_longest
list(zip_longest(ids, scores, fillvalue=0))   # [(101, 0.91), (102, 0.75), (103, 0)]
```
🎯 **Interview:** `zip` stops at the shortest input. Use `strict=True` to catch mismatches, or `zip_longest` to keep everything.

---

## 6. The `collections` module
Standard library. Special containers that save code.
```
from collections import defaultdict, Counter, deque, namedtuple
defaultdict(factory)            # factory = int, list, set (a function, no brackets)
Counter(iterable)               c.most_common(n)      c.update(iterable)
deque(iterable, maxlen=None)    q.append(x)  q.appendleft(x)  q.pop()  q.popleft()  q.rotate(n)
Name = namedtuple("Name", ["field1", "field2"])       t = Name(v1, v2)       t.field1
```

### 6.1 defaultdict: a dict that never raises `KeyError`
You give a **factory**. On a missing key it calls the factory, **stores** the result, and returns it.

| Factory | A missing key starts as | Use |
|---|---|---|
| `int` | `0` | counting, summing |
| `list` | `[]` | grouping items by key |
| `set` | `set()` | grouping unique items |
```python
from collections import defaultdict, Counter, deque, namedtuple

students = [(101, "A"), (102, "B"), (103, "A")]      # (id, class)
by_class = defaultdict(list)
for student_id, cls in students:
    by_class[cls].append(student_id)
dict(by_class)           # {'A': [101, 103], 'B': [102]}

counts = defaultdict(int)
for w in "a b a".split():
    counts[w] += 1
dict(counts)             # {'a': 2, 'b': 1}
```
**Important points**
- Write `defaultdict(list)`, **not** `defaultdict([])` (the argument is a function).
- **Just reading a missing key creates it.** Use `in` or `.get()` to avoid that.

### 6.2 Counter: count things
A dict built for counting.
```python
c = Counter(["apple", "mango", "apple", "grape", "mango", "apple"])
c                        # Counter({'apple': 3, 'mango': 2, 'grape': 1})
c.most_common(2)         # [('apple', 3), ('mango', 2)]
c["kiwi"]                # 0   missing key gives 0 and is NOT inserted
c.update(["kiwi"])       # ADDS counts (a normal dict's update overwrites)
Counter(a=3, b=1) + Counter(a=1)    # Counter({'a': 4, 'b': 1})
sum(Counter(a=3, b=1).values())     # 4   total count
```
🎯 **Interview:** `Counter` vs `defaultdict(int)`. Both count. `Counter` is built for counting (`most_common`, 0 for missing). `defaultdict(int)` is more general (e.g. summing amounts per key).

### 6.3 deque: fast at both ends
```python
recent = deque(maxlen=3)        # keeps only the last 3 items
for x in [1, 2, 3, 4, 5]:
    recent.append(x)
recent                          # deque([3, 4, 5], maxlen=3)
recent.popleft()                # 3   O(1)  (a list's pop(0) is O(n))

q = deque([1, 2, 3])
q.appendleft(0)                 # deque([0, 1, 2, 3])
q.pop()                         # 3   remove right
q.rotate(1)                     # move items one step right
```
**Use for:** queues and "last N items" windows. Indexing in the middle is O(n).

### 6.4 namedtuple: a tuple with names
```python
T = namedtuple("T", ["id", "name"])
t = T(101, "Asha")
t.name, t[0]               # ('Asha', 101)   by name or by position
t._asdict()                # {'id': 101, 'name': 'Asha'}
t._replace(name="Ravi")    # a NEW tuple (old one unchanged)
t.id = 5                   # AttributeError  (read-only)
```
For records with defaults, hints and validation, use a `dataclass` (Topic 09).

---

## 7. Top-K (sorting with `key=`)
```python
players = [{"name": "A", "score": 41}, {"name": "B", "score": 93}, {"name": "C", "score": 77}]
top2 = sorted(players, key=lambda p: p["score"], reverse=True)[:2]
[p["name"] for p in top2]      # ['B', 'C']
```
**`key` is a function called once per item** to get the value to sort by. This is how a search returns the best K results.

## 8. Gotchas
- **Don't modify a list or dict while looping over it.** Loop over a copy: `for x in list(items):`.
- `d[key]` on a missing key **raises `KeyError`**. Use `.get()` or `defaultdict`.
- A set has **no order**. **`nums = nums.sort()` sets `nums` to `None`.**

---

## 9. Patterns to remember
Sample data:
```python
students = [
    {"id": 1, "cls": "A", "name": "Asha",  "marks": 91},
    {"id": 2, "cls": "B", "name": "Ravi",  "marks": 75},
    {"id": 3, "cls": "A", "name": "Mina",  "marks": 88},
    {"id": 1, "cls": "A", "name": "Asha",  "marks": 91},   # a duplicate row
    {"id": 4, "cls": "C", "name": "Kiran", "marks": 40},
]
```
```python
Counter(s["cls"] for s in students)                 # COUNT   Counter({'A': 3, 'B': 1, 'C': 1})

by = defaultdict(list)                              # GROUP
for s in students:
    by[s["cls"]].append(s["id"])
dict(by)                                            # {'A': [1, 3, 1], 'B': [2], 'C': [4]}

list(dict.fromkeys(s["id"] for s in students))      # DEDUPE keep order   [1, 2, 3, 4]

idx = {s["id"]: s for s in students}                # LOOKUP by id
idx[3]["name"]                                      # 'Mina'

top3 = sorted(students, key=lambda s: s["marks"], reverse=True)[:3]    # TOP-K
[s["id"] for s in top3]                             # [1, 1, 3]

seen, dups = set(), []                              # FIND DUPLICATES
for s in students:
    if s["id"] in seen:
        dups.append(s["id"])
    seen.add(s["id"])
dups                                                # [1]

items = list(range(7))                              # BATCH
[items[i:i + 3] for i in range(0, len(items), 3)]   # [[0, 1, 2], [3, 4, 5], [6]]

w = deque(maxlen=3)                                 # SLIDING WINDOW
for x in [1, 2, 3, 4]:
    w.append(x)
list(w), sum(w) / len(w)                            # ([2, 3, 4], 3.0)
```
**`dict.fromkeys(items)` removes duplicates and keeps order** (dict keys are unique and ordered). `set(items)` **loses the order**.

**Choosing the container:** order + changes → **list**. Fixed record or dict key → **tuple**. Look up by key → **dict**. Unique or fast `in` → **set**. Counting → **Counter**. Grouping → **defaultdict(list)**. Queue or last-N → **deque**.

---

## 10. Use this when building (project guide)
- **Data is almost always a list of dicts.** The section 9 patterns cover most cleaning and counting jobs.
- **Top-K:** sort by score and slice `[:k]`. A `{id: record}` dict turns an id back into its record instantly.
- **Batches:** APIs accept limited input per call, so send 100 items at a time.
- **Remove duplicates before slow or costly work** (like embeddings later).
- **Pandas later:** `value_counts()` is `Counter`, `groupby` is `defaultdict(list)`.

**Checklist:** choose the container by the job. **Never modify a collection while looping over it.** Convert a list to a set before repeated `in` checks. Use `strict=True` in `zip` when lengths must match.

---

## 🧠 Quick Revision
- **list** = ordered, changeable. **tuple** = fixed. **dict** = key→value, O(1). **set** = unique, O(1).
- **Keys and set items must be hashable** (immutable). **`x in set` is O(1); `x in list` is O(n).**
- **`append` adds one, `extend` adds many.** `sort()` returns `None`, `sorted()` returns a new list.
- Comprehension: `[what_to_store for item in iterable if which_to_keep]`.
- **`zip` drops extras silently.** Use `strict=True` or `zip_longest`. **`*middle` is always a list.**
- `defaultdict(list)` group, `defaultdict(int)` sum, `Counter` count. `deque` for queues and last-N.
- `any` = one true, `all` = every one true. `a | b` or `{**a, **b}` merges dicts. **`set()` is the empty set.**
- `sorted(items, key=..., reverse=True)[:k]` gives top-K.