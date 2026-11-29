# 03 — Functions and Scope

> Phase 0 · Python foundation. FastAPI routes, pytest fixtures and Pandas `.apply()` are built on these ideas (**closures and decorators** especially).
> `🎯 Interview:` = remember for interviews. `⚠️ Common confusion:` = where beginners get stuck.

---

## 1. Function basics

### 1.1 Definition and syntax
A **function** is a reusable block of code: it takes inputs (**parameters**), does work, and gives back a **return value**. In Python a function is also an **object**: store it in a variable, pass it, return it.
```
def function_name(parameter1, parameter2):
    """Optional docstring."""
    ...body...
    return value              # optional; without it the function returns None

function_name(argument1, argument2)      # call it
other_name = function_name               # no brackets: a second name for the same function
```
**Important points**
- **`def` only creates the function.** The body runs when you **call** it.
- **`f` is the function itself. `f()` calls it.**
- **No `return` (or a bare `return`) gives back `None`.** **`return a, b` returns one tuple.**
- A **parameter** is the name in `def f(x)`. An **argument** is the value in `f(5)`.
```python
def clean(text):
    return text.strip().lower()

fix = clean                      # second label on the same function
print(fix("  Apple PIE "))       # apple pie
```

### 1.2 ⚠️ Common confusion: `print` vs `return`
```python
def clean(text):
    print(text.strip().lower())          # shows text, returns None

result = clean("  Hello ")               # prints: hello
print(result)                            # None
```
`print` only **shows**. **`return` hands a value back** so the caller can store or reuse it. **A function that only prints returns `None`.**

---

## 2. Parameters: the five kinds

| Kind | Written as | Meaning |
|---|---|---|
| Positional | `def f(a, b)` | Matched by order: `f(1, 2)`. |
| Default | `def f(a, b=10)` | `b` is optional. |
| `*args` | `def f(*args)` | Collects extra **positional** arguments into a **tuple**. |
| Keyword-only | `def f(*args, key)` | After `*args` (or `*`), so it must be passed by name. |
| `**kwargs` | `def f(**kwargs)` | Collects extra **keyword** arguments into a **dict**. |

Order in `def`: positional → defaults → `*args` → keyword-only → `**kwargs`.

### 2.1 Syntax and examples
```
def f(a, b=10)                    # default (defaults go after non-defaults)
def f(*args)                      # extra positional -> tuple
def f(a, *, key)                  # bare * : everything after it is keyword-only
def f(a, b, /, c)                 # / : everything before it is positional-only
def f(**kwargs)                   # extra keyword -> dict
def f(a, b=1, *args, key, **kwargs)     # full order
f(*my_list, **my_dict)            # unpack when calling
```
```python
def greet(name, greeting="Hello"):
    return f"{greeting}, {name}"

greet("Ann")                      # 'Hello, Ann'     default used
greet(greeting="Yo", name="Bo")   # 'Yo, Bo'         by name: order no longer matters

def show(*args): return args
show(1, 2, 3)                     # (1, 2, 3)        show() gives ()

def info(**kw): return kw
info(a=1, b=2)                    # {'a': 1, 'b': 2}

def f(a, *, key): return a, key
f(1, key=2)                       # (1, 2)
f(1, 2)                           # TypeError: takes 1 positional argument but 2 were given

def g(a, b, /, c): return a, b, c
g(1, 2, c=3)                      # (1, 2, 3)
g(a=1, b=2, c=3)                  # TypeError: positional-only arguments passed as keyword

def mm(a, b): return a + b, a * b     # one tuple
s, p = mm(2, 3)                       # s = 5, p = 6
```
```python
def total(*nums, **opts):
    round_to = opts.get("round_to")        # None if not given
    if round_to is not None:
        return round(sum(nums), round_to)
    return sum(nums)

total(1.234, 2.345, round_to=2)     # 3.58     nums=(1.234, 2.345), opts={"round_to": 2}
total()                             # 0
```

### 2.2 Stars in a **call** do the reverse (unpack)
```python
nums = [1, 2];  opts = {"round_to": 1}
total(*nums, **opts)             # same as total(1, 2, round_to=1)
```
`*` spreads a list/tuple into arguments. `**` spreads a dict into keyword arguments. **Real use:** `Model(**data)` builds a Pydantic model from a dict (later). Wrappers pass `*args, **kwargs` through.

---

## 3. Scope (LEGB)

### 3.1 Definition
**Scope** = where a name can be seen. Python searches inside-out and stops at the first match:

| Letter | Scope | Meaning |
|---|---|---|
| **L** | Local | Names created inside the current function. |
| **E** | Enclosing | Names in an outer function that contains this one. |
| **G** | Global | Names at the top level of the file or notebook. |
| **B** | Built-in | Names Python provides (`len`, `print`, `sum`). |

🎯 **Interview:** LEGB = Local, Enclosing, Global, Built-in: the lookup order.

### 3.2 ⚠️ Common confusion: why `count += 1` gives `UnboundLocalError`
```python
x = 10
def read_only():
    print(x)              # 10  (only reading: finds the global x)

def read_then_assign():
    print(x)              # UnboundLocalError
    x = 20

count = 0
def bad():
    count += 1            # UnboundLocalError (count += 1 means count = count + 1)
```
Python decides **before running**: **if a name is assigned anywhere inside a function, it is local to the whole function.** So `print(x)` looks for a **local** `x` with no value yet.

| Situation | What happens |
|---|---|
| Only **reading** an outer name | Works (searches outward). |
| **Assigning** it with no declaration | Creates a new local name; the outer one is untouched. |
| Reading, then assigning the same name | `UnboundLocalError`. |
| Assigning with `global` / `nonlocal` declared | Changes the outer name. |

**Syntax:**
```
global name        # inside a function: "name is the module-level variable"
nonlocal name      # inside an inner function: "name is the enclosing function's variable"
```
```python
x = 10
def change():
    global x          # "x means the module-level x"
    x = 20
change()
print(x)              # 20

def outer():
    y = 1
    def inner():
        return y + 1  # only reads y: no keyword needed
    return inner()
outer()               # 2
```

---

## 4. Closures

### 4.1 Definition and syntax
A **closure** is an inner function that **remembers the variables** of the outer function, even after the outer function has finished. Think of a function carrying a **backpack**.
```
def outer(parameter):
    remembered = ...
    def inner(argument):
        nonlocal remembered       # only if you re-assign it
        ...
        return result
    return inner                  # no brackets: return the function itself
```

### 4.2 Example: a counter that remembers
```python
def make_counter():
    count = 0
    def inc():
        nonlocal count        # we re-assign the enclosing variable
        count += 1
        return count
    return inc                # return the function itself, NOT inc()

c = make_counter()
print(c(), c(), c())          # 1 2 3
d = make_counter()            # a new call: a new count
print(d())                    # 1
```
1. `make_counter()` creates `count = 0` and `inc`, then returns `inc`.
2. `count` is **not** destroyed: `inc` still uses it (it is in the backpack).
3. Each `c()` updates that same `count`. A second `make_counter()` makes a **separate** `count`.

### 4.3 ⚠️ Common confusion: `nonlocal`, and `return inc` vs `return inc()`
**Why `nonlocal`?** Without it, `count += 1` is an assignment, so `count` becomes local to `inc` (same rule as 3.2). **Rule:** read-only → nothing needed. Re-assigning → `nonlocal`.
```python
def make_multiplier(n):
    def multiply(x):
        return x * n          # only reading n: no nonlocal needed
    return multiply

double = make_multiplier(2)
double(5)                     # 10
```
| Written as | What `c` becomes |
|---|---|
| `return inc` | The inner **function**, so `c()` works and counts 1, 2, 3. |
| `return inc()` | The **number** `1` (the function ran right now), so `c()` gives `TypeError: 'int' object is not callable`. |

**Rule of thumb:** brackets = "run it now". No brackets = "hand the function over to run later".
```python
c = make_counter()
c.__code__.co_freevars            # ('count',)   what it borrows from outside
c.__closure__[0].cell_contents    # 0   current value (see the backpack)
```
**Real use:** build a configured function once and reuse it.
```python
def make_min_filter(min_marks):
    def keep(student):
        return student["marks"] >= min_marks
    return keep

students = [{"name": "A", "marks": 90}, {"name": "B", "marks": 60}]
list(filter(make_min_filter(80), students))     # [{'name': 'A', 'marks': 90}]
```

---

## 5. Decorators

### 5.1 Definition
A **decorator** is a function that **takes a function and returns a new function** wrapping it with extra behaviour (timing, logging, login check, caching). `@name` above a `def` is shorthand:
```
@timed
def load_data(): ...
# is exactly the same as:  load_data = timed(load_data)
```

### 5.2 Example: time any function
**Syntax:**
```
from functools import wraps

def decorator_name(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        ...before...
        result = fn(*args, **kwargs)
        ...after...
        return result
    return wrapper

@decorator_name              # same as: my_func = decorator_name(my_func)
def my_func(...): ...
```
```python
import time
from functools import wraps

def timed(fn):                                  # fn = the original function
    @wraps(fn)                                  # keep the original name and docstring
    def wrapper(*args, **kwargs):               # accept ANY arguments
        start = time.perf_counter()
        result = fn(*args, **kwargs)            # run the original
        print(f"{fn.__name__} took {time.perf_counter() - start:.4f}s")
        return result                           # give back the original's result
    return wrapper

@timed
def big_sum():
    return sum(range(1_000_000))

print(big_sum())      # big_sum took 0.0085s  then  499999500000
```

### 5.3 ⚠️ Common confusion: when does each line run?
```python
def timed(fn):
    print("1. timed() is running, decorating", fn.__name__)
    def wrapper(*args, **kwargs):
        print("3. wrapper is running")
        result = fn(*args, **kwargs)
        print("4. original finished")
        return result
    print("2. timed() finished, returning wrapper")
    return wrapper

@timed
def greet():
    return "hi"

print("--- decorated, now calling ---")
print(greet())
# 1. timed() is running, decorating greet
# 2. timed() finished, returning wrapper
# --- decorated, now calling ---
# 3. wrapper is running
# 4. original finished
# hi
```
- Steps **1 and 2 run once**, at definition. Steps **3 and 4 run on every call** (`greet` now points to `wrapper`).
- `wrapper` is a **closure**: it remembers `fn`. That is why closures come before decorators.
- **`fn(*args, **kwargs)`:** the wrapper's `*args, **kwargs` **pack** what it receives; the call **unpacks** it for the original.
- **Why save `result`?** Run the original, **then** stop the clock, **then** return. `return` ends the function at once.

| If you forget this | What happens |
|---|---|
| `return result` | The decorated function always returns `None`. |
| `*args, **kwargs` in the wrapper | `TypeError` as soon as the function has arguments. |
| The call `fn(...)` | The original never runs. |
| `@wraps(fn)` | Still works, but `greet.__name__` becomes `"wrapper"` and the docstring is lost. |

🎯 **Interview:** `@decorator` means `f = decorator(f)`. The decorator runs once; the wrapper runs on every call.

### 5.4 A decorator with an argument needs one more layer
```
def decorator_with_arg(arg):          # 1st layer: gets the argument
    def decorator(fn):                # 2nd layer: gets the function
        @wraps(fn)
        def wrapper(*args, **kwargs): # 3rd layer: runs on each call
            ...
        return wrapper
    return decorator

@decorator_with_arg(3)
def my_func(...): ...
```
```python
def repeat(n):
    def decorator(fn):
        @wraps(fn)
        def wrapper(*args, **kwargs):
            for _ in range(n):
                result = fn(*args, **kwargs)
            return result
        return wrapper
    return decorator
```
`@repeat(3)` first calls `repeat(3)`, which returns `decorator`, which is then applied to the function. **Real use:** `@app.get("/items")` in FastAPI stores your function in a table of routes. **Logging, auth, retry and caching are usually decorators.**

---

## 6. Lambda and the late-binding trap

### 6.1 Definition and syntax
A **lambda** is a small anonymous function with **one expression**. Use it for short throwaway functions, mostly as `key=`. For anything longer, use `def`.
```
lambda parameters: expression       # no return keyword
```
```python
sq = lambda x: x * x
sq(4)                                               # 16
(lambda a, b: a + b)(2, 3)                          # 5
sorted(["bb", "a", "ccc"], key=lambda s: -len(s))   # ['ccc', 'bb', 'a']

def apply(fn, value):          # a function can be passed like any value
    return fn(value)
apply(str.upper, "hi")         # 'HI'
callable(apply), callable(5)   # (True, False)
```

### 6.2 ⚠️ Common confusion: why `[2, 2, 2]`?
```python
fs = [lambda: i for i in range(3)]
print([f() for f in fs])         # [2, 2, 2]   (not [0, 1, 2])
```
Each lambda stores a link to the **variable** `i`, not its **value**, and looks it up **when called**. By then the loop is done and `i == 2`. All three share one variable: `fs[0].__closure__[0] is fs[1].__closure__[0]` is `True`.

| Fix | Code | Why it works |
|---|---|---|
| Default argument | `lambda i=i: i` | The default is evaluated at **creation**, so each lambda keeps its own copy. |
| Factory function | `def make(i): return lambda: i` | Each call to `make` creates a new scope with its own `i`. |
| `functools.partial` | `partial(show, i)` | `partial` stores the current value at creation time. |
```python
fs = [lambda i=i: i for i in range(3)]
print([f() for f in fs])         # [0, 1, 2]
```
**Rule:** a closure remembers the **variable**, not the value at that moment. A normal `def` inside a loop has the same trap.

---

## 7. map, filter, reduce and `key=`

### 7.1 Definition
They process a sequence **with a function instead of a loop** (**higher-order functions**).

| Tool | Its one job | Result size |
|---|---|---|
| `map(f, items)` | **Transform** every item. | Same number of items. |
| `filter(f, items)` | **Keep** items where `f(item)` is true. | Same or fewer. |
| `reduce(f, items, start)` | **Combine** all items into one value. | One value. |

### 7.2 map and filter
```
map(function, iterable)  /  map(function, iterable1, iterable2)    filter(function, iterable)    filter(None, iterable)
list(map(...))   list(filter(...))       # needed to see the results
```
```python
texts = ["  Apple ", "", "MANGO pie", "   "]
stripped = map(str.strip, texts)             # a map object, not a list!
list(stripped)                               # ['Apple', '', 'MANGO pie', '']
list(stripped)                               # []   already used up
list(filter(None, map(str.strip, texts)))    # ['Apple', 'MANGO pie']
list(map(lambda x: x * 2, [1, 2, 3]))        # [2, 4, 6]
list(filter(lambda x: x > 1, [1, 2, 3]))     # [2, 3]
```
**Important points**
- **`map` and `filter` return lazy iterators**: computed one item at a time. **An iterator can be used once**, then it is **exhausted**.
- **`filter(None, items)` keeps only truthy items** (drops `""`, `0`, `None`, `[]`).
- `map(print, items)` prints nothing (nothing consumes it). For side effects use a `for` loop.
- `map` with two iterables stops at the shortest.
- Prefer a **comprehension** when the logic is new (`[t.strip() for t in texts if t.strip()]`). Use `map`/`filter` when a named function already exists.

| `map` / `filter` | List comprehension |
|---|---|
| They return lazy iterators that can be used only once, so nothing is computed until you loop or call `list()`. | A list comprehension builds the whole list at once, and a list can be looped over many times. |
| They need a function, and a long lambda makes them hard to read. | The expression and condition are written inline, which is usually easier to read. |

### 7.3 reduce
```
from functools import reduce
reduce(function, iterable, initial_value)      # function(accumulator, item) -> new accumulator
```
`reduce` keeps an **accumulator** (running result) and combines it with the next item. The function takes exactly **two arguments**.
```python
from functools import reduce
texts = ["apple", "banana", "cherry"]
reduce(lambda acc, t: acc + len(t), texts, 0)    # 0+5=5, 5+6=11, 11+6=17  ->  17
```
- Empty input **without** an initializer raises `TypeError`; **with** one it returns the initializer. **Always give one if the input might be empty.**
- **Prefer built-ins:** `sum`, `math.prod`, `max`, `min`, `all`, `any`, `"".join(...)`. Here `sum(map(len, texts))` does the same. Use `reduce` only for a custom combining rule.

### 7.4 `key=` functions (`sorted`, `min`, `max`)
```
sorted(iterable, key=function, reverse=False)     min(iterable, key=function)     lst.sort(key=function)
```
`key` is called **once per item** to get a sort value. Items are compared by it, but the **original items** are returned. Sorting is stable. A tuple key sorts by several fields: `key=lambda p: (p.age, p.name)`.
```python
words = ["bb", "a", "ccc"]
players = [{"name": "A", "score": 41}, {"name": "B", "score": 93}]
sorted(words, key=len)                                      # ['a', 'bb', 'ccc']
max(words, key=len)                                         # 'ccc'
sorted(players, key=lambda p: p["score"], reverse=True)[:3] # top-3 players
```
🎯 **Interview:** `map` returns a lazy iterator, not a list. `reduce` needs an import and an initializer. Prefer comprehensions and built-ins.

**Real use:** Pandas `Series.map()` and `.apply()` pass a function to every value. Later: `map(embed, texts)` turns texts into numbers.

---

## 8. functools: partial and lru_cache

### 8.1 partial: pre-fill some arguments
```
from functools import partial
new_function = partial(original_function, argument_or_keyword=value)
```
```python
from functools import partial

def power(base, exponent):
    return base ** exponent

square = partial(power, exponent=2)      # a new function with exponent fixed to 2
cube = partial(power, exponent=3)
square(5), cube(2)                       # (25, 8)
```
Use it to adapt a function for something that expects fewer arguments (callbacks, `map`).

### 8.2 lru_cache: remember results (memoization)
```
from functools import lru_cache
@lru_cache(maxsize=128)        # maxsize=None means unlimited
def my_func(hashable_args): ...
my_func.cache_info()           my_func.cache_clear()
```
**Memoization** = store a result so the same call returns instantly next time. (LRU = least recently used: when full, the oldest unused result is dropped.)
```python
from functools import lru_cache

@lru_cache(maxsize=1000)
def slow_square(n):                 # imagine this is slow, or a paid API call
    print("calculating", n)
    return n * n

slow_square(4)                      # prints "calculating 4", returns 16
slow_square(4)                      # instant, no print: from the cache
slow_square.cache_info()            # CacheInfo(hits=1, misses=1, maxsize=1000, currsize=1)
```
**Important points**
- The cache is a **dict keyed by the arguments**, so **arguments must be hashable** (a `list` raises `TypeError`).
- **Only cache pure functions.** Caching something that reads the time or a database returns stale answers.
- `fib(n)` without a cache is about 2ⁿ calls; with `@lru_cache` about n. Also common: `@lru_cache def get_settings()` in FastAPI.

---

## 9. Recursion, docstrings, pure functions

### 9.1 Recursion
```
def solve(problem):
    if problem_is_small_enough:        # base case: stop here
        return answer
    return combine(solve(smaller_problem))      # the function calls itself
```
A **recursive** function calls itself on a **smaller** problem. It needs a **base case**, or you get `RecursionError` (limit about 1000 nested calls). Each call gets its own scope on the **call stack**.
```python
def fact(n):
    if n <= 1:                 # base case
        return 1
    return n * fact(n - 1)     # smaller problem each time
fact(5)                        # 120

def flatten(items):            # real use: nested data
    out = []
    for x in items:
        if isinstance(x, list):
            out.extend(flatten(x))
        else:
            out.append(x)
    return out
flatten([1, [2, [3, 4]], 5])   # [1, 2, 3, 4, 5]

def countdown(n):
    if n == 0:
        print("done")
        return
    print(n)
    countdown(n - 1)
countdown(3)                   # 3 / 2 / 1 / done
```
(Later, text splitters for AI documents use the same idea: if a piece is still too big, split it again.)

### 9.2 Docstring
A string as the **first statement** of a function. Python keeps it in `f.__doc__`, `help(f)` shows it, and FastAPI uses it in the API docs.
```python
def area(r):
    """Return the area of a circle with radius r."""
    return 3.14159 * r * r

area.__doc__          # 'Return the area of a circle with radius r.'
area.__name__         # 'area'
```

### 9.3 Pure vs impure
- A **pure** function depends only on its inputs and has **no side effects**.
- A **side effect** is anything besides returning a value: printing, writing a file, changing a global or a mutable argument, calling an API.

Pure functions are easy to test, cache and reuse. Keep core logic pure and push side effects (I/O, API calls) to the edges.

---

## 10. Patterns to remember
**Pure helper** (easy to test) · **Config factory** (closure, section 4) · **Decorator** (`wrapper` + `@wraps`) · **Decorator with argument** (3 layers) · **Registry decorator** (store `fn`, `return fn`) · **Cache** (`@lru_cache`) · **Sort/filter by rule** · **Recursion** (base case + smaller call).

```python
def retry(times):                                  # RETRY (decorator with argument)
    def decorator(fn):
        @wraps(fn)
        def wrapper(*args, **kwargs):
            for attempt in range(1, times + 1):
                try:
                    return fn(*args, **kwargs)
                except Exception as e:
                    print("attempt", attempt, "failed:", e)
                    if attempt == times:
                        raise              # out of attempts: let the error out
        return wrapper
    return decorator

calls = {"n": 0}

@retry(3)
def flaky():
    calls["n"] += 1
    if calls["n"] < 3:
        raise ValueError("boom")
    return "ok"

print(flaky())     # attempt 1 failed: boom / attempt 2 failed: boom / ok
```
(`try`/`except` is Topic 08: `try` runs the code, `except` runs if it raised an error.)
```python
routes = {}                                        # REGISTRY (how @app.get works, simplified)

def route(path):
    def decorator(fn):
        routes[path] = fn      # store the function under its path
        return fn              # give the same function back
    return decorator

@route("/items")
def list_items():
    return ["a", "b"]

@route("/health")
def health():
    return "ok"

sorted(routes)                 # ['/health', '/items']
routes["/items"]()             # ['a', 'b']
```

---

## 11. Use this when building (project guide)
- **FastAPI:** `@app.get(...)` is a registry decorator. Route functions are plain functions; defaults and keyword arguments decide the URL options.
- **Data and AI pipelines (later):** write each step as a **small pure function** (`clean`, `split`, `score`). `lru_cache` for slow steps, `partial` or a config factory for settings, `sorted(..., key=...)` for top-K.
- **Pandas:** `df["col"].apply(clean)` takes your function directly. **Pytest:** pure functions are easiest to test; fixtures are built on decorators.
- **Production:** timing, logging, retry and auth are **decorators**: write them once.

**Checklist:** does it **return** (not print)? Are mutable defaults avoided? Can the core logic be pure? Lambdas built in a loop (late binding)? Need `@wraps`?

---

## 🧠 Quick Revision
- A function is an **object**. **`f` is the function, `f()` calls it.** No `return` → `None`. `print` shows, **`return` hands back**.
- Parameters: positional, default, `*args` (tuple), keyword-only, `**kwargs` (dict). Stars in a **call** unpack. Keyword-only: `*` before the name. Positional-only: `/` after.
- **LEGB** lookup. **Assigning inside a function makes the name local**, so `count += 1` needs `nonlocal` or `global`. Reading needs nothing.
- **Closure** = inner function + remembered outer variables. **`return inner`**, not `inner()`.
- **Decorator:** `@d` above `def f` means **`f = d(f)`**. Decorator runs once; wrapper runs on every call. Wrapper: `*args, **kwargs`, call `fn`, `return result`, `@wraps(fn)`.
- **Lambda in a loop captures the variable, not the value**: use `lambda i=i: i`.
- `map` transforms, `filter` keeps, `reduce` combines (give an initializer). **`map`/`filter` are lazy and one-use.** Prefer comprehensions and built-ins.
- `key=` is called once per item; `sorted(x, key=..., reverse=True)[:k]` is top-K.
- `partial(f, size=100)` pre-fills arguments. **`@lru_cache`**: hashable arguments, pure functions only.
- **Recursion needs a base case.** **Pure function** = same input, same output, no side effects.