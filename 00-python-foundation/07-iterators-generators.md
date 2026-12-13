# 07 — Iterators and Generators

> **Phase 0 · Step 7 of 7.** Order (easy → hard): **iterable → `for` loop inside → iterator → lazy → generator function (`yield`) → generator expression → pipelines → `itertools` → streaming.**
> Why it matters: reading **big files**, **batches** of data and **streaming LLM answers** all use generators.

---

## 1. Iterable and iterator

### What it is
- **Iterable** = anything you can loop over: list, str, tuple, dict, set, file, `range`.
- **Iterator** = an object that gives the **next item each time you ask**, then runs out.
- `iter(iterable)` makes an iterator. `next(iterator)` gets the next item.

### Syntax
```
it = iter(iterable)      # make the iterator
next(it)                 # next item   (StopIteration when finished)
next(it, default)        # next item, or default when finished
```

### Example
```python
nums = [10, 20, 30]
it = iter(nums)
print(next(it))        # 10
print(next(it))        # 20
print(next(it))        # 30
print(next(it, "end")) # end     (no more items; without default: StopIteration)
```

### Remember
- Every **iterator** is an iterable, but a **list is an iterable, not an iterator**.
- `next(nums)` on a plain list raises `TypeError`; you must call `iter(nums)` first.

---

## 2. What a `for` loop really does (story)

> **Story.** A `for` loop is a **polite person asking "next please?"** again and again, until the line says "no more" (`StopIteration`).

```text
for x in items:  body        becomes:
-----------------------------------------------
it = iter(items)
loop:
   try  x = next(it)
   except StopIteration  -> stop loop
   run body with x
```
**Flowchart**
```text
   it = iter(items)
          |
          v
   +--> next(it) ---- StopIteration ----> loop ends
   |      | gives x
   |      v
   |   run loop body
   +------+
```
```python
it = iter([1, 2])
while True:
    try:
        x = next(it)
    except StopIteration:
        break
    print(x)             # 1  2
```

---

## 3. One-use rule

- A **list** can be looped many times (each loop makes a fresh iterator).
- An **iterator** can be used **once**. After that it is empty.

```python
nums = [1, 2, 3]
print(list(nums), list(nums))      # [1, 2, 3] [1, 2, 3]

it = iter(nums)
print(list(it))                    # [1, 2, 3]
print(list(it))                    # []        already used up
```
- ⚠️ `map`, `filter`, `zip`, `enumerate`, `reversed`, `range` iterators (and files, generators) are **lazy** and many are one-use.
- Things that **consume** an iterator: `list()`, `sum()`, `for`, `next()`, `max()`, `sorted()`. Using any of them uses up the items.

---

## 4. Your own iterator class (uses Topic 06)

### Syntax
```
class MyIter:
    def __iter__(self):        # return the iterator (often self)
        return self
    def __next__(self):        # give next item or raise StopIteration
        ...
```

### Example: count up
```python
class CountUp:
    def __init__(self, limit):
        self.limit = limit
        self.current = 0

    def __iter__(self):
        return self

    def __next__(self):
        if self.current >= self.limit:
            raise StopIteration
        self.current += 1
        return self.current

print(list(CountUp(3)))            # [1, 2, 3]
c = CountUp(2)
print(list(c), list(c))            # [1, 2] []     second time it is used up
```
- This is a lot of code for a simple idea. **Generators (next sections) do the same in 3 lines.**

---

## 5. Lazy vs eager

- **Eager** = compute everything now and store it (a list).
- **Lazy** = compute **one item only when asked** (an iterator / generator).
- Lazy saves memory and lets you work with **infinite** or **huge** data.

```python
import sys
big_list = [n for n in range(1_000_000)]
lazy = (n for n in range(1_000_000))
print(sys.getsizeof(big_list) > 1_000_000)   # True    (millions of bytes)
print(sys.getsizeof(lazy) < 500)             # True    (a few hundred bytes)
```

---

## 6. Generator function with `yield` (story)

### What it is
> **Story.** A normal function is a **vending machine**: you press a button, it gives one thing and is finished. A generator is a **conveyor belt**: it gives one item, **pauses right there**, and continues from the same place when you ask for the next.

- A function with `yield` is a **generator function**. Calling it runs **nothing yet**; it returns a generator (an iterator).
- `yield value` = give a value and **pause**. The next `next()` resumes right after it.
- Python remembers all local variables while paused.

### Syntax
```
def name(args):
    ...
    yield value          # one or many times
```

### 6.1 Example: see the pause
```python
def count_to(n):
    print("start")
    for i in range(1, n + 1):
        print("about to give", i)
        yield i
    print("end")

g = count_to(2)          # nothing printed yet!
print(next(g))
# start
# about to give 1
# 1
print(next(g))
# about to give 2
# 2
print(next(g, "done"))
# end
# done
```
**Flowchart**
```text
call count_to(2) -> generator object (code has NOT started)
next(g) #1: run until the first yield -> "start", gives 1, PAUSE
next(g) #2: continue after yield, loop again -> gives 2, PAUSE
next(g) #3: continue, loop finishes, "end", function ends -> StopIteration
```

### 6.2 `return` vs `yield`
| | `return` | `yield` |
|---|---|---|
| Gives | one value, then the function is **finished** | one value, then **pauses** |
| Result | the value | a generator |
| Memory | whole result at once | one item at a time |

### 6.3 Same job, two ways
```python
def evens_list(limit):          # builds a full list in memory
    out = []
    for n in range(0, limit + 1, 2):
        out.append(n)
    return out

def evens(limit):               # gives one at a time
    for n in range(0, limit + 1, 2):
        yield n

print(evens_list(10))           # [0, 2, 4, 6, 8, 10]
print(list(evens(10)))          # [0, 2, 4, 6, 8, 10]
```

### Remember
- A generator is **used once**. To loop again, call the function again.
- `list(gen)` pulls out everything; only do that when the data is small.

---

## 7. Generator expression

### Syntax
```
(expression for item in items if condition)      # round brackets
```
```python
squares = (n * n for n in range(5))
print(next(squares))               # 0
print(sum(squares))                # 30      (1+4+9+16: the rest)
print(sum(n * n for n in range(5)))# 30      (brackets can be dropped inside a call)
```
- `[...]` builds a **list now**; `(...)` makes a **lazy generator**.
- Use it when the result is **used once** (`sum`, `max`, `any`, `all`, `join`, a `for`).

---

## 8. Chaining generators: pipelines

> **Story.** Items travel through **stations on a conveyor belt**, one at a time. No station stores the whole line.

### Syntax
```
step3(step2(step1(source)))        # each step is a generator
```

### Example
```python
def src():
    for i in range(3):
        print("make", i)
        yield i

def double(items):
    for x in items:
        print("double", x)
        yield x * 2

for v in double(src()):
    print("got", v)
# make 0 / double 0 / got 0 / make 1 / double 1 / got 2 / make 2 / double 2 / got 4
```
```text
loop asks double -> double asks src -> src makes 0 -> double doubles -> loop gets 0
loop asks again  -> ... one item at a time through all stations
```

---

## 9. More generator tools

### 9.1 `yield from` (give everything from another iterable)
```python
def both(a, b):
    yield from a
    yield from b

print(list(both([1, 2], "xy")))    # [1, 2, 'x', 'y']
```

### 9.1b Make your own class iterable with `yield` (shortcut for section 4)
```python
class Playlist:
    def __init__(self, songs):
        self.songs = songs
    def __iter__(self):              # a generator method: no __next__ needed
        for s in self.songs:
            yield s

p = Playlist(["a", "b"])
print(list(p), list(p))              # ['a', 'b'] ['a', 'b']   can be looped again and again
```
- Each loop calls `__iter__` and gets a **fresh generator**, so this class is a reusable **iterable** (unlike `CountUp`).

### 9.1c `send()` and `close()` (know they exist)
```python
def accumulator():
    total = 0
    while True:
        x = yield total              # yield gives total, and receives the sent value
        total += x

acc = accumulator()
next(acc)                            # start it (runs to the first yield)
print(acc.send(5))                   # 5
print(acc.send(3))                   # 8
acc.close()                          # stop it
```
- `send(v)` pushes a value **into** the generator. Rare; used in advanced async code.

### 9.1d `return` inside a generator and `iter(func, stop)`
```python
def gen():
    yield 1
    return "finished"                # ends the generator; value is hidden inside StopIteration

print(list(gen()))                   # [1]

import random
random.seed(1)
rolls = iter(lambda: random.randint(1, 6), 6)    # call the function until it returns 6
print(len(list(rolls)) >= 0)         # True      (stops by itself at the first 6)
```

### 9.2 Infinite generator + `islice`
```python
from itertools import islice

def naturals():
    n = 1
    while True:                    # never ends, but lazy so it is fine
        yield n
        n += 1

print(list(islice(naturals(), 5))) # [1, 2, 3, 4, 5]
```
- ⚠️ `list(naturals())` never ends. Always limit with `islice` or `break`.

### 9.3 `itertools` (ready-made lazy tools)
```python
from itertools import islice, chain, count, cycle, groupby, batched

print(list(islice(range(100), 3)))             # [0, 1, 2]       first N
print(list(chain([1, 2], [3])))                # [1, 2, 3]       join iterables
print(list(islice(count(10), 3)))              # [10, 11, 12]    endless counter
print(list(islice(cycle("ab"), 5)))            # ['a', 'b', 'a', 'b', 'a']
print([list(b) for b in batched(range(7), 3)]) # [[0, 1, 2], [3, 4, 5], [6]]
print([(k, len(list(g))) for k, g in groupby("aabbbc")])  # [('a', 2), ('b', 3), ('c', 1)]
```
- `groupby` groups **neighbours** only, so sort first.

More `itertools` (common in interviews and data work):
```python
from itertools import product, permutations, combinations, accumulate, takewhile

print(list(combinations("abc", 2)))          # [('a','b'), ('a','c'), ('b','c')]   order does not matter
print(list(permutations("abc", 2))[:3])      # [('a','b'), ('a','c'), ('b','a')]   order matters
print(list(product([1, 2], "xy")))           # [(1,'x'), (1,'y'), (2,'x'), (2,'y')]  every pair
print(list(accumulate([1, 2, 3, 4])))        # [1, 3, 6, 10]   running total
print(list(takewhile(lambda n: n < 3, [1, 2, 5, 1])))   # [1, 2]   stop at first fail
```

---

## 10. Streaming patterns for real projects

### 10.1 Read a big file line by line (never loads it all)
```python
def read_clean(path):
    with open(path, encoding="utf-8") as f:     # a file is already lazy
        for line in f:
            line = line.strip()
            if line:
                yield line
```

### 10.2 Batching (send items in groups)
```python
def batches(iterable, size):
    batch = []
    for item in iterable:
        batch.append(item)
        if len(batch) == size:
            yield batch
            batch = []                 # a NEW list for the next batch
    if batch:                          # leftover
        yield batch

print(list(batches(range(7), 3)))      # [[0, 1, 2], [3, 4, 5], [6]]
```
- Used for sending text to an **embedding API** or inserting rows into a **vector DB** in groups.

### 10.3 Streaming an LLM answer (idea)
```python
def stream_answer(words):
    for w in words:
        yield w + " "                  # real LLM APIs give tokens like this

for piece in stream_answer(["Hello", "from", "AI"]):
    print(piece, end="")               # Hello from AI
print()
```

### 10.4 Pitfalls
- Using a generator twice → second use is empty.
- `list(gen)` on huge data → memory problem.
- A forever generator without `islice` / `break` → program hangs.
- ⚠️ Errors inside a generator appear only when you **ask for the item**, not when you create it.

---

## 11. Practice with answers

**Task 1.** Make `evens(limit)` a generator and take only 3 values from `evens(10**12)`.
```python
from itertools import islice

def evens(limit):
    for n in range(0, limit + 1, 2):
        yield n

print(list(islice(evens(10**12), 3)))      # [0, 2, 4]
```

**Task 2 (predict first).**
```python
g = (n * n for n in range(4))
print(next(g))      # 0
print(sum(g))       # 14      the REST: 1 + 4 + 9
print(list(g))      # []      already used up
```

**Task 3. Message pipeline:** clean lines (skip empty) → classify → batches of 3.
```python
from collections import Counter

def clean_text(raw):
    text = raw.strip().lower().replace("!", "").replace("?", "")
    return " ".join(text.split())

def classify(text):
    if "apple" in text or "mango" in text:
        return "fruit"
    elif "red" in text or "blue" in text:
        return "color"
    return "other"

def clean_lines(lines):
    for raw in lines:
        cleaned = clean_text(raw)
        if cleaned:                    # skip empty messages
            yield cleaned

def classify_lines(lines):
    for text in lines:
        yield classify(text), text

raw_lines = ["  I like APPLE pie!!  ", "", "The sky is BLUE   ", "   ",
             "Red and green apple???", "Mango juice is sweet", "blue bird", "Hello there"]

counts = Counter()
pipeline = classify_lines(clean_lines(raw_lines))      # nothing runs yet
for number, batch in enumerate(batches(pipeline, 3), start=1):
    print(f"batch {number}: {len(batch)} messages")
    for group, text in batch:
        counts[group] += 1
        print(f"  {group:<6} | {text}")
print(dict(counts))
# batch 1: 3 messages
#   fruit  | i like apple pie
#   color  | the sky is blue
#   fruit  | red and green apple
# batch 2: 3 messages
#   fruit  | mango juice is sweet
#   color  | blue bird
#   other  | hello there
# {'fruit': 3, 'color': 2, 'other': 1}
```
- Three chained generators: no step builds a full list, so it works for millions of lines.

---

## 🧠 Quick Revision
- **Iterable** = can be looped; **iterator** = gives next item (`iter()`, `next()`), one use only.
- `for` = repeat `next()` until `StopIteration`.
- **Lazy** = compute when asked; saves memory; can be infinite (limit with `islice`).
- **Generator function** = `def` with `yield`; pauses and resumes; calling it runs nothing yet.
- **Generator expression** `(x for x in items)`; list is `[...]`.
- Pipelines chain generators; items move **one at a time**.
- `yield from`, `itertools` (`islice`, `chain`, `count`, `batched`, `groupby`).
- Real use: read big files, batch API calls, stream LLM output.
- **Phase 0 next:** 08 Errors and files (tutorial is ready), then 09 type hints / dataclasses / Pydantic.