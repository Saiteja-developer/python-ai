# 07 — Iterators and Generators

> Phase 0 · Python foundation. Big data does not fit in a list, and an LLM sends its answer **piece by piece** (streaming). Both use **iterators and generators**. This file also explains what a `for` loop really does (it helps with files, Pandas and FastAPI later).
> Running example: **small numbers, fruits and short messages**. Each section: Definition → Important points → Syntax → Examples (output in comments). `itertools.batched` needs Python 3.12+.
> `🎯 Interview:` = remember for interviews. `⚠️ Common confusion:` = where people get stuck. The assignment with answers is at the end.

**Java word map:** `Iterable<T>` with `iterator()` is `__iter__`. `Iterator<T>` with `hasNext()` / `next()` is `__next__`, which raises `StopIteration` instead of returning `false`. `for (x : list)` is `for x in list`. A generator is like a lazy `Stream<T>` written as an ordinary function.

---

## 1. Iterable and iterator

### 1.1 Definition and syntax
| Term | Meaning |
|---|---|
| **Iterable** | Anything you can loop over with `for`. It has `__iter__`. Examples: list, tuple, str, dict, set, file, `range`. |
| **Iterator** | An object that hands out items one at a time, remembers its position, and can be used only once. It has `__next__` (and `__iter__` returning itself). |
```
it = iter(iterable)          # get an iterator
next(it)                     # next item (raises StopIteration when finished)
next(it, default)            # next item, or `default` instead of the error
```
```python
nums = [10, 20, 30]
it = iter(nums)
type(it)          # <class 'list_iterator'>
next(it)          # 10      then 20, then 30
next(it)          # 20
next(it)          # 30
next(it)          # StopIteration        nothing left
next(iter([]), "empty")     # 'empty'    the default avoids the error
```

---

## 2. What a `for` loop really does
`for x in items:` means: get `iter(items)`, call `next` again and again until `StopIteration`, and stop quietly.
```python
items = ["a", "b", "c"]
for x in items:                  # the normal way
    print(x, end=" ")            # a b c

it = iter(items)                 # the same thing written out
while True:
    try:
        x = next(it)
    except StopIteration:        # this is how the loop knows it is finished
        break
    print(x, end=" ")            # a b c
```
**Important points**
- **Every `for`, comprehension, `list(...)`, `sum(...)`, `max(...)`, `in` and unpacking uses this protocol.**
- **`StopIteration` is not an error in a `for` loop.** It is the **signal** that the loop is finished. (Java: `while (it.hasNext())`; Python signals the end with an exception.)

🎯 **Interview:** explain how a `for` loop works internally (`iter()`, `next()`, `StopIteration`).

---

## 3. The one-use rule: iterable vs iterator
A list is an **iterable**: every `iter(lst)` makes a **fresh** iterator, so you can loop again. An **iterator** has **one position that only moves forward**, so after one pass it is used up.
```python
lst = [1, 2, 3]
list(lst), list(lst)             # ([1, 2, 3], [1, 2, 3])    loop many times
it = iter([1, 2, 3])
list(it), list(it)               # ([1, 2, 3], [])           second time: nothing left
```
⚠️ **Common confusion: "why is my data gone?"** The first `list(it)` read every item; the position is at the end. Nobody deleted anything. To reuse the data, keep the **list**, or create a new iterator.

**How to tell them apart**
```python
from collections.abc import Iterable, Iterator
isinstance([1], Iterable)         # True     a list is iterable
isinstance([1], Iterator)         # False    but not an iterator
isinstance(iter([1]), Iterator)   # True
hasattr([1], "__next__")          # False    only iterators have __next__
iter(it) is it                    # True     iter() on an iterator returns itself
```
⚠️ **`range` is iterable but NOT an iterator.**
```python
r = range(3)
next(r)               # TypeError: 'range' object is not an iterator
next(iter(r))         # 0
list(r), list(r)      # ([0, 1, 2], [0, 1, 2])    a range can be looped many times
```

---

## 4. Built-in things that are lazy
`map`, `filter`, `zip`, `enumerate`, `reversed` and open files give items **on demand** (they are iterators), so you can read them **once**. That is why `list(map(...))` is needed (Topic 03).
```python
type(map(str, [1])).__name__         # 'map'
type(zip([1], [2])).__name__         # 'zip'
type(reversed([1])).__name__         # 'list_reverseiterator'
d = {"a": 1, "b": 2}
next(iter(d))              # 'a'        a dict gives its KEYS
s = iter("hi")
next(s), next(s)           # ('h', 'i') a string gives characters
```

---

## 5. What consumes an iterator
Anything that reads items **moves the position forward**.
```python
it = iter([1, 2, 3])
sum(it), sum(it)             # (6, 0)       the second sum has nothing left

it = iter([1, 2, 3, 4])
next(it)                     # 1
list(it)                     # [2, 3, 4]    continues from where it stopped

it = iter([1, 2, 3])
2 in it                      # True         `in` reads until it finds 2
list(it)                     # [3]          2 and everything before it are gone

a, b = iter([1, 2])          # unpacking also consumes the iterator

d = {"a": 1}
for k in d:
    d["b"] = 2               # RuntimeError: dictionary changed size during iteration
```
Rule: **never change the size of a collection while looping over it.** Loop over a copy (`list(d)`).

---

## 6. Your own iterator and iterable classes (uses Topic 06)
```
class Name:
    def __iter__(self):
        return self                    # an iterator returns itself
    def __next__(self):
        if no more items:
            raise StopIteration
        ...return the next item...
```
```python
class Countdown:                        # an ITERATOR class (one use)
    def __init__(self, start):
        self.current = start
    def __iter__(self):
        return self
    def __next__(self):
        if self.current <= 0:
            raise StopIteration         # tells the for loop: "no more"
        value = self.current
        self.current -= 1
        return value

for n in Countdown(3):
    print(n, end=" ")                   # 3 2 1
c = Countdown(3)
list(c), list(c)                        # ([3, 2, 1], [])    iterator: one use

class Basket:                           # an ITERABLE class (reusable)
    def __init__(self, items):
        self.items = items
    def __iter__(self):
        return iter(self.items)         # a NEW iterator every time (Java: Iterable.iterator())

b = Basket(["apple", "mango"])
list(b), list(b)                        # (['apple', 'mango'], ['apple', 'mango'])
```
**Rule:** an **iterator class** has `__iter__` (returns `self`) and `__next__` (one use). An **iterable class** has only `__iter__`, returning a new iterator (reusable). Writing these by hand is rare: generators (section 8) do it in a few lines.

---

## 7. Lazy vs eager, and memory
- **Eager:** make everything now and keep it in memory (a list). **Lazy:** make each item only when asked (iterator or generator), so memory stays small.
```python
import sys
sys.getsizeof(range(10**9))             # 48      a range of a billion numbers is tiny
sys.getsizeof(list(range(1000)))        # 8056    a list of only 1,000 numbers is already 8 KB
```
(Exact bytes depend on your Python and computer; the idea matters.) **In AI work:** `[convert(x) for x in huge_data]` builds everything in memory; a lazy loop converts and saves a few at a time.

🎯 **Interview:** lazy vs eager evaluation, and why generators save memory.

---

## 8. Generator functions: `yield`

### 8.1 Definition and syntax
A **generator function** uses `yield` instead of `return`. Calling it does **not** run the body: it gives a **generator object** (an iterator). Each `next()` runs the body to the next `yield`, hands out that value, and **pauses**, remembering its local variables.
```
def name(parameters):
    ...
    yield value          # hand out a value and pause here
    ...
gen = name(args)         # nothing runs yet
next(gen)                # runs until the first yield
for x in gen: ...        # runs it step by step
```
```python
def count_up(limit):
    n = 1
    while n <= limit:
        yield n              # give n out, then pause here
        n += 1               # resumes here on the next call

g = count_up(3)
type(g)                      # <class 'generator'>
next(g), next(g), next(g)    # (1, 2, 3)
next(g)                      # StopIteration       the function body finished
list(count_up(3))            # [1, 2, 3]
```
Compare with section 6: that job took a whole class; here it is a function with `yield`. Python writes `__iter__`, `__next__` and `StopIteration` for you.

### 8.2 See the pause: a trace
```python
def demo():
    print("start")
    yield 1
    print("middle")
    yield 2
    print("end")

g = demo()          # prints nothing: the body has NOT started
print("created")    # created
next(g)             # prints: start        and returns 1
next(g)             # prints: middle       and returns 2
next(g)             # prints: end          then raises StopIteration
```
⚠️ **Common confusion:** calling `demo()` does not print "start". Nothing runs until the first `next()` (or loop step).

### 8.3 A real generator: clean lines lazily
```python
def clean_lines(lines):
    for line in lines:
        text = " ".join(line.lower().split())
        if text:
            yield text               # only non-empty lines come out

list(clean_lines(["  Hello   World ", "", "   ", "BYE"]))     # ['hello world', 'bye']
```

### 8.4 `return` vs `yield`
| Function with `return` | Generator function with `yield` |
|---|---|
| It runs completely, builds the whole result, and gives it back in one go. | It gives back one item at a time, pausing after each, so the whole result never has to exist at once. |
| The result (e.g. a list) takes memory for all items, and you can loop over it many times. | Only one item (plus local variables) is in memory, and the generator is used up after one pass. |
```python
def squares_gen(n):
    for i in range(n):
        yield i * i

list(squares_gen(4))                      # [0, 1, 4, 9]
sys.getsizeof([i * i for i in range(100000)])    # 800984   bytes (about 0.8 MB)
sys.getsizeof(squares_gen(100000))               # 200      bytes, however large n is
```

### 8.5 Used once, `return` and errors inside a generator
```python
g = count_up(3)
list(g), list(g)             # ([1, 2, 3], [])        the second list is empty

def early(n):
    for i in range(n):
        if i == 2:
            return               # ends the generator (no value is handed out)
        yield i
list(early(10))                  # [0, 1]

def boom():
    yield 1
    raise ValueError("bad row")  # an error inside a generator travels to the code that reads it
    yield 2

try:
    for x in boom():
        print(x)                 # 1
except ValueError as e:
    print("ValueError", e)       # ValueError bad row
```
⚠️ **Common confusion:** like any iterator, a generator is used up after one pass. To loop again, **call the function again** to get a fresh generator.

🎯 **Interview:** what does `yield` do? `return` vs `yield`? Why is a generator used once? What does a generator function return when you call it?

---

## 9. Generator expressions

### 9.1 Definition and syntax
A generator expression is a list comprehension with **round brackets**: a lazy generator instead of a list.
```
[expression for item in iterable]       # list: built now, in memory
(expression for item in iterable)       # generator: made item by item, on demand
sum(expression for item in iterable)    # inside a call, the extra brackets can be left out
```
```python
g = (x * x for x in range(5))
list(g)                                 # [0, 1, 4, 9, 16]
sum(x * x for x in range(5))            # 30
any(x > 3 for x in range(5))            # True     stops as soon as it finds one
max(len(w) for w in ["a", "bbb", "cc"]) # 3
sys.getsizeof([x for x in range(10**6)])      # 8448728   a list: about 8 MB
sys.getsizeof((x for x in range(10**6)))      # 192       a generator: tiny

data = [1, 2, 3]
g = (x * 2 for x in data)
data.append(4)                          # changed AFTER the generator was made
list(g)                                 # [2, 4, 6, 8]   the generator read the list only when used
```

### 9.2 Important points
| List comprehension `[...]` | Generator expression `(...)` |
|---|---|
| It builds the whole list immediately, so you can index it, use `len`, and loop it many times. | It produces items one at a time, so it uses almost no memory, but it can be read only once and has no `len`. |

Use `[...]` when you need the list again. Use `(...)` when you only pass the items on once (`sum`, `max`, `any`, `all`, `join`, or a loop).

---

## 10. `yield from`
`yield from other` hands out every item from another iterable. It is shorter than a `for` loop with `yield`.
```
yield from iterable
```
```python
def chain_two(a, b):
    yield from a
    yield from b
list(chain_two([1, 2], "ab"))           # [1, 2, 'a', 'b']

def flatten(nested):                    # a recursive generator (Topic 03)
    for item in nested:
        if isinstance(item, list):
            yield from flatten(item)    # hand out everything the inner call gives
        else:
            yield item
list(flatten([1, [2, [3, 4]], 5]))      # [1, 2, 3, 4, 5]
```

---

## 11. `send()` and `close()` (know they exist)
A generator can also **receive** values. Rare in everyday AI code (it matters for `async` later).
```python
def running_total():
    total = 0
    while True:
        x = yield total          # hand out total, then wait for a value from outside
        total += x

g = running_total()
next(g)                          # 0     "prime" the generator: run to the first yield
g.send(5)                        # 5     x = 5, total = 5
g.send(10)                       # 15
g.close()                        # stop the generator for good (then g.send(1) raises StopIteration)
```

---

## 12. Infinite generators and `islice`
A generator can run forever, because it never builds the whole result. Take only what you need with `itertools.islice`.
```python
from itertools import islice

def ids(start=1):
    n = start
    while True:               # never ends: fine, it is lazy
        yield n
        n += 1

list(islice(ids(), 3))        # [1, 2, 3]
list(islice(ids(100), 2))     # [100, 101]
```
⚠️ Never call `list(ids())`: it collects infinite items and freezes your computer. Limit with `islice`, `break` or a condition.

---

## 13. Generator pipelines (chain lazy steps)
Connect generators like pipes: each step takes the previous one as input. Items flow through **one at a time**, so the whole data never sits in memory.
```python
def src():
    for i in range(3):
        print("make", i)
        yield i

def double(it):
    for x in it:
        print("double", x)
        yield x * 2

for v in double(src()):
    print("got", v)
# make 0 / double 0 / got 0 / make 1 / double 1 / got 2 / make 2 / double 2 / got 4
```
Each item travels through **every** step before the next item starts. A list pipeline would make all items, then double all, then print all.

**Pattern:** `raw lines → clean_lines → classify_lines → batches → use`. Each arrow is a generator (full version: assignment Task 5).

---

## 14. `itertools`: ready-made lazy tools
A standard-library module of fast, lazy building blocks. All return iterators, so wrap with `list(...)` to see them.
```
islice(it, stop) / islice(it, start, stop, step)      count(start, step)   cycle(it)   repeat(value, times)
chain(a, b, ...)   chain.from_iterable(list_of_iterables)   zip_longest(a, b, fillvalue=...)
accumulate(it, func)   product(a, b, repeat=n)   combinations(it, r)   permutations(it, r)
takewhile(pred, it)   dropwhile(pred, it)   compress(data, selectors)   starmap(func, it)   pairwise(it)
batched(it, n)   groupby(it, key=None)   tee(it)
```
```python
from itertools import *
from operator import mul
list(islice(range(10), 2, 5))         # [2, 3, 4]            list(islice(range(10), 0, 10, 4)) -> [0, 4, 8]
list(islice(count(0, 10), 3))         # [0, 10, 20]          endless counter, limited by islice
list(islice(cycle("ab"), 5))          # ['a', 'b', 'a', 'b', 'a']
list(repeat("x", 3))                  # ['x', 'x', 'x']
list(chain([1, 2], [3], "ab"))                  # [1, 2, 3, 'a', 'b']
list(chain.from_iterable([[1, 2], [3, 4]]))     # [1, 2, 3, 4]      flatten one level
list(zip_longest([1, 2, 3], ["a"], fillvalue="-"))   # [(1, 'a'), (2, '-'), (3, '-')]
list(accumulate([1, 2, 3, 4]))               # [1, 3, 6, 10]     running sum
list(accumulate([1, 2, 3, 4], mul))          # [1, 2, 6, 24]     running product
list(product([1, 2], "ab"))                  # [(1, 'a'), (1, 'b'), (2, 'a'), (2, 'b')]
list(product([0, 1], repeat=2))              # [(0, 0), (0, 1), (1, 0), (1, 1)]
list(combinations([1, 2, 3], 2))             # [(1, 2), (1, 3), (2, 3)]
list(permutations([1, 2, 3], 2))             # [(1, 2), (1, 3), (2, 1), (2, 3), (3, 1), (3, 2)]
list(takewhile(lambda x: x < 3, [1, 2, 3, 1]))   # [1, 2]      keep while true, stop at the first false
list(dropwhile(lambda x: x < 3, [1, 2, 3, 1]))   # [3, 1]      skip while true, then keep everything
list(compress("abcd", [1, 0, 1, 0]))             # ['a', 'c']  keep where the selector is true
list(starmap(pow, [(2, 3), (3, 2)]))             # [8, 9]
list(pairwise([1, 2, 3, 4]))                     # [(1, 2), (2, 3), (3, 4)]   neighbours
list(batched(range(7), 3))      # [(0, 1, 2), (3, 4, 5), (6,)]     Python 3.12+; the last batch can be smaller
a, b = tee([1, 2, 3])           # two independent iterators over the same data (an iterator is read once)
list(a), list(b)                # ([1, 2, 3], [1, 2, 3])
```
(`product` is handy for ML hyper-parameter grids: every combination of learning rate and batch size.)

**groupby**
```python
for k, grp in groupby(sorted(["apple", "mango", "apple", "grape", "mango"])):
    print(k, list(grp))                     # apple ['apple', 'apple'] / grape ['grape'] / mango ['mango', 'mango']

words = ["apple", "avocado", "banana", "blueberry", "cherry"]
for k, grp in groupby(words, key=lambda w: w[0]):       # group by first letter
    print(k, list(grp))                     # a ['apple', 'avocado'] / b [...] / c ['cherry']
[(k, len(list(g))) for k, g in groupby("aabbb")]        # [('a', 2), ('b', 3)]     counting runs
```
⚠️ **Common confusion: `groupby` groups only neighbours.** If equal items are not next to each other, you get several groups for one key. **Sort first** or use `defaultdict(list)` (Topic 02).

---

## 15. Streaming patterns for bigger projects

### 15.1 Reading a big file line by line
An open file is an iterator over its lines, so it never loads the whole file. (`with open(...)` closes it automatically; Topic 08.)
```python
def read_clean(path):
    with open(path, encoding="utf-8") as f:
        for line in f:                       # one line at a time
            text = " ".join(line.split())
            if text:
                yield text

# file content:  "line one\n\nline  two \nline three\n"
list(read_clean("log.txt"))                  # ['line one', 'line two', 'line three']
```
A 10 GB log file works the same way as a 10-line one.

### 15.2 Batching (sending items in groups)
APIs and models take a limited number of items per call. Send **batches**.
```python
from itertools import batched

def process_batch(batch):                    # stands in for a real API call
    return [len(t) for t in batch]

items = [f"item{i}" for i in range(7)]
total = 0
for n, batch in enumerate(batched(items, 3), start=1):
    results = process_batch(batch)
    total += len(results)
    print("batch", n, "size", len(batch), results[0])    # batch 1 size 3 5 / batch 2 size 3 5 / batch 3 size 1 5
print(total)                                              # 7

def batches(iterable, size):                 # your own version (any Python version)
    batch = []
    for item in iterable:
        batch.append(item)
        if len(batch) == size:
            yield batch
            batch = []                       # start a NEW list (Topic 01: do not reuse the old one)
    if batch:                                # the leftover items
        yield batch

list(batches(range(7), 3))                   # [[0, 1, 2], [3, 4, 5], [6]]
```

### 15.3 Streaming an LLM answer
LLM APIs return the answer in small pieces so the user sees text immediately. Your code receives a **generator** and loops over it.
```python
def fake_llm_stream(answer):                 # stands in for the real API
    for word in answer.split():
        yield word + " "

for token in fake_llm_stream("Hello how are you"):
    print(token, end="")                     # Hello how are you
"".join(fake_llm_stream("Hello how are you"))   # 'Hello how are you '
```
FastAPI streams the same way: a route returns `StreamingResponse(your_generator())` (FastAPI phase).

---

## 16. Pitfalls
```python
g = (x for x in range(3))
len(g)               # TypeError: object of type 'generator' has no len()
g[0]                 # TypeError: 'generator' object is not subscriptable
```
- A generator has **no length and no index**. `list(g)` only if the result is small; it **defeats laziness**.
- A generator is used **once**: keep the **function** and call it again for a fresh one.
- **Errors appear late**, when the item is produced (8.5). If the source list changes meanwhile, you see the changes (9.1).
- A generator holding an open file stays open until it finishes: use `with` inside it (15.1).

---

## 17. Patterns to remember
- **Lazy filter:** `for x in items: if ok(x): yield x`. **Lazy transform:** `for x in items: yield change(x)`.
- **Pipeline:** `use(step3(step2(step1(source))))`. **Take the first n:** `list(islice(gen, n))`.
- **Batcher:** collect into a list, `yield` when full, start a **new** list, then yield the leftover.
- **Generator expression into a function:** `sum(...)`, `"".join(...)`, `any(...)`: one pass, no list.
- **Stream:** `for piece in stream: handle(piece)`. **Reuse:** keep the function (or list), not a used-up generator.
```
def step(source):
    for item in source:          # read from the previous step
        ...decide / change...
        yield result             # hand out one at a time
```

---

## 18. Use this when building (project guide)
- **Text-cleaning job:** read lazily (15.1), clean and sort with generators, batch before sending on (15.2). **Memory stays small even for a huge file.**
- **Embeddings later:** `for batch in batched(items, 100): save(process(batch))`. Never all items in one call. **Chat UI:** stream the LLM answer as it arrives (15.3).
- **Pandas:** `pd.read_csv(path, chunksize=10_000)` returns an **iterator** of DataFrames. **PyTorch:** a `DataLoader` is an iterable of batches. **FastAPI:** streaming responses take a generator.
- **Debug:** if a loop or `list(...)` suddenly gives nothing, you are reading a **used-up iterator or generator**. Print `type(x)`.

**Checklist:** need all items at once (list) or one at a time (generator)? Reading a generator twice? `list()` on something huge or infinite? Changing a collection while looping? Is the batch list **new** after each `yield`?

---

## 🧠 Quick Revision
- **Iterable** = can be looped (`__iter__`). **Iterator** = one item at a time, remembers position, **one use** (`__next__`). `iter()`, `next()`, `StopIteration` = the end (a `for` loop catches it quietly). `next(it, default)` avoids the error.
- Lists, strings, dicts, files and `range` are iterables; `range` is not an iterator. `map`, `filter`, `zip`, `enumerate`, `reversed` and files are lazy iterators.
- `sum`, `list`, `in`, unpacking and `next` **consume** an iterator: **a second pass gives nothing.** Never change a collection's size while looping.
- Iterator class: `__iter__` returns `self` + `__next__`. Iterable class: `__iter__` returns a fresh iterator.
- A function with `yield` is a **generator function**: calling it runs nothing; each `next()` runs to the next `yield` and pauses. `return` ends it. **Used once.**
- `(x for x in items)` = generator expression (no `len`, no index, one use); `[x for x in items]` = list. `yield from` hands out all of another iterable. `send()` / `close()` are rare.
- Infinite generators are fine; limit with `islice` or `break`. Pipelines pass **one item at a time through every step**.
- `itertools`: `islice`, `count`, `cycle`, `repeat`, `chain`, `zip_longest`, `accumulate`, `product`, `combinations`, `permutations`, `takewhile`, `dropwhile`, `compress`, `starmap`, `pairwise`, `batched` (3.12+), `groupby` (sort first), `tee`.
- Real uses: big files line by line, batches, LLM streaming, Pandas `chunksize`, PyTorch `DataLoader`. **Pitfalls:** no `len`/index, used once, errors appear late, `list(gen)` defeats laziness.

---

## 19. Assignment (try it first, then check the answers)
Create `07-assignment.ipynb`.

**Task 1: iterator class.** Class `CountUp(limit)` giving `1, 2, ..., limit` (`__iter__` and `__next__`). Test with a `for` loop, `list(CountUp(3))`, `list(CountUp(0))`, and `list(...)` **twice** on the same object.

**Task 2: generator function.** `evens(limit)` gives even numbers from 0 up to and including `limit`. Test `list(evens(10))`, then take only the first 3 from `evens(10**12)`.

**Task 3: predict (no running first).**
```python
g = (n * n for n in range(4))
print(next(g))
print(sum(g))
print(list(g))
```
**Task 4: predict the output order** of the `src` / `double` pipeline from section 13.

**Task 5: message stream pipeline.** Use `clean_text` and `classify` from Topic 05 (the fruit/color version). Write three generators and connect them: `clean_lines(lines)` (skip empty), `classify_lines(lines)` (yield `(group, text)`), `batches(iterable, size)` (your own, not `itertools`). Run on the data below with batch size 3, print `f"batch {number}: {len(batch)} messages"`, then each message as `f"  {group:<6} | {text}"`, and count groups with a `Counter`.
```python
raw_lines = ["  I like APPLE pie!!  ", "", "The sky is BLUE   ", "   ",
             "Red and green apple???", "Mango juice is sweet", "blue bird", "Hello there"]
```
**Task 6: compare.** Check that `itertools.batched(range(7), 3)` gives the same groups as your `batches(range(7), 3)` (`batched` gives tuples).

---

## Answers

### Task 1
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

for n in CountUp(3):
    print(n, end=" ")                 # 1 2 3
list(CountUp(3)), list(CountUp(0))    # ([1, 2, 3], [])
c = CountUp(2)
list(c), list(c)                      # ([1, 2], [])      the object is an iterator: second time it is used up
```
`current` keeps the position; at the end `__next__` raises `StopIteration` from then on. The same object cannot restart.

### Task 2
```python
def evens(limit):
    for n in range(0, limit + 1, 2):    # limit + 1 so that limit itself can be included
        yield n

list(evens(10))                          # [0, 2, 4, 6, 8, 10]
from itertools import islice
list(islice(evens(10**12), 3))           # [0, 2, 4]     only 3 items are ever made
```
`range` and the generator are lazy and `islice` stops after 3, so almost nothing is computed.

### Task 3
Output: `0`, then `14`, then `[]`. `next(g)` takes `0`. `sum(g)` adds the **rest**: `1 + 4 + 9 = 14`. Then the generator is used up, so `list(g)` is `[]`. (Section 5.)

### Task 4
```
make 0 / double 0 / got 0 / make 1 / double 1 / got 2 / make 2 / double 2 / got 4
```
Items flow **one at a time** through the whole pipeline: the loop asks `double`, `double` asks `src`; only after "got 0" is the next item made. (Section 13.)

### Task 5
```python
from collections import Counter

def clean_text(raw):
    text = raw.strip().lower()
    text = text.replace("!", "").replace("?", "")
    return " ".join(text.split())

def classify(text):
    if "apple" in text or "mango" in text:
        return "fruit"
    elif "red" in text or "blue" in text:
        return "color"
    else:
        return "other"

def clean_lines(lines):
    for raw in lines:
        cleaned = clean_text(raw)
        if cleaned:                          # skip empty messages (empty text is falsy)
            yield cleaned

def classify_lines(lines):
    for text in lines:
        yield classify(text), text

def batches(iterable, size):
    batch = []
    for item in iterable:
        batch.append(item)
        if len(batch) == size:
            yield batch
            batch = []                       # a NEW list for the next batch
    if batch:                                # the leftover
        yield batch

raw_lines = ["  I like APPLE pie!!  ", "", "The sky is BLUE   ", "   ",
             "Red and green apple???", "Mango juice is sweet", "blue bird", "Hello there"]

pipeline = classify_lines(clean_lines(raw_lines))      # nothing runs yet: all lazy
counts = Counter()
for number, batch in enumerate(batches(pipeline, 3), start=1):
    print(f"batch {number}: {len(batch)} messages")
    for group, text in batch:
        counts[group] += 1
        print(f"  {group:<6} | {text}")
print(dict(counts))
```
**Output:**
```
batch 1: 3 messages
  fruit  | i like apple pie
  color  | the sky is blue
  fruit  | red and green apple
batch 2: 3 messages
  fruit  | mango juice is sweet
  color  | blue bird
  other  | hello there
{'fruit': 3, 'color': 2, 'other': 1}
```
- **Three chained generators: no step builds a full list.** The same code works for millions of lines (replace `raw_lines` with `read_clean(path)`).
- The 8 raw lines give 6 messages, split 3 + 3. With 7 messages the last batch would hold 1 (the `if batch:` leftover check).
- **Mistake to avoid:** reusing the **same list** for every batch (`batch.clear()` instead of `batch = []`): collected batches would all be the same emptied list (Topic 01).

### Task 6
```python
from itertools import batched
[list(b) for b in batched(range(7), 3)] == list(batches(range(7), 3))     # True
```
`batched` gives **tuples**, so convert with `list(b)`. In real projects use `batched`; your version shows what it does inside.