# 04 — Functions, Scope, Closures and Decorators

> **Phase 0 · Step 4 of 7.** Order (easy → hard): **define and call → parameters → return → scope → lambda → map/filter → recursion → closures → decorators.**
> Closures and decorators are the two "story" topics. Output is in `# comments`.

---

## 1. Define, call, return

### What it is
- A **function** is a named block of code you can run again and again.
- `def` creates it, `return` sends a value back. No `return` → it returns `None`.

### Syntax
```
def name(parameters):
    """Short description (docstring)."""
    ...
    return value

name(arguments)
```

### Example
```python
def add(a, b):
    """Return the sum of a and b."""
    return a + b

print(add(2, 3))              # 5

def say_hi(name):
    print("Hi", name)         # prints, but returns nothing

result = say_hi("Ann")        # Hi Ann
print(result)                 # None
```

### Return many values (really one tuple)
```python
def min_max(nums):
    return min(nums), max(nums)

low, high = min_max([4, 9, 2])
print(low, high)              # 2 9
```

### Remember
- `print` **shows** a value; `return` **gives it back** to the caller. Functions you want to reuse should `return`.
- The **docstring** (text in `"""`) explains the function; see it with `help(add)`.
- A function runs only when **called** with `()`.

---

## 2. Parameters (the 5 kinds)

### Syntax (all in one picture)
```
def f(a, b=10, *args, key=None, **kwargs):
        |    |     |       |         |
        |    |     |       |         +-- extra keyword arguments  -> dict
        |    |     |       +-- keyword-only (must be written key=...)
        |    |     +-- extra positional arguments -> tuple
        |    +-- default value (optional)
        +-- required
```

### 2.1 Positional, default, keyword
```python
def power(base, exp=2):
    return base ** exp

print(power(3))               # 9     (exp uses default 2)
print(power(3, 3))            # 27
print(power(exp=3, base=2))   # 8     (keywords: order does not matter)
```
- Parameters with defaults must come **after** those without.

### 2.2 `*args`: any number of values
```python
def total(*nums):
    print(nums)               # (1, 2, 3)   a tuple
    return sum(nums)

print(total(1, 2, 3))         # 6
```

### 2.3 `**kwargs`: any number of named values
```python
def show(**info):
    print(info)               # {'name': 'Ann', 'age': 20}   a dict

show(name="Ann", age=20)
```

### 2.4 Unpacking when calling
```python
def add3(a, b, c):
    return a + b + c

nums = [1, 2, 3]
print(add3(*nums))            # 6       * spreads a list into arguments
cfg = {"a": 1, "b": 2, "c": 3}
print(add3(**cfg))            # 6       ** spreads a dict into named arguments
```

### 2.5 Keyword-only (after `*`)
```python
def connect(host, *, timeout=5):
    return f"{host} timeout={timeout}"

print(connect("db", timeout=10))   # db timeout=10
# connect("db", 10)                # TypeError: takes 1 positional argument
```
- Use keyword-only for options so calls are readable.
- Positional-only (before `/`) also exists: `def f(a, b, /)` means `a`, `b` cannot be passed by name. Rare; you will see it in library docs.
- **Order rule:** `required, defaults, *args, keyword-only, **kwargs`.

### Remember
- Never use `[]` or `{}` as a default (Topic 03, trap 2).
- ⚠️ `TypeError: f() missing 1 required positional argument` = you passed too few values.

---

## 3. Scope: where a name lives (LEGB)

### What it is
- Python looks for a name in this order: **L**ocal → **E**nclosing → **G**lobal → **B**uilt-in.

```text
Built-in   (print, len ...)
  Global   (names at file level)
    Enclosing (outer function, if nested)
      Local  (names inside this function)   <- searched first
```

### Example
```python
x = "global"

def show():
    x = "local"          # a NEW local variable
    print(x)             # local

show()
print(x)                 # global    (untouched)
```

### Changing an outer name: `global` / `nonlocal`
```python
count = 0
def bump():
    global count         # say: I mean the global one
    count += 1

bump(); bump()
print(count)             # 2
```
- ⚠️ Without `global`, `count += 1` raises **UnboundLocalError** (Python treats `count` as local).
- Prefer passing values in and returning results over using `global`.

---

## 4. Lambda, `map`, `filter`, `sorted(key=)`

### 4.1 Lambda (a one-line nameless function)
**Syntax:** `lambda parameters: expression`
```python
square = lambda n: n * n
print(square(4))              # 16
```
- Use it only for tiny, throw-away functions.

### 4.2 `map` and `filter`
```python
nums = [1, 2, 3, 4]
print(list(map(lambda n: n * 2, nums)))        # [2, 4, 6, 8]
print(list(filter(lambda n: n % 2 == 0, nums)))# [2, 4]
```
- A list comprehension is often clearer: `[n * 2 for n in nums]`.

### 4.3 `sorted` / `max` with `key=`
```python
words = ["pear", "fig", "banana"]
print(sorted(words, key=len))                  # ['fig', 'pear', 'banana']
print(max(words, key=lambda w: w[-1]))         # pear
```

### 4.4 ⚠️ Lambda in a loop (late binding)
```python
funcs = [lambda: i for i in range(3)]
print([f() for f in funcs])                    # [2, 2, 2]   all see the final i

funcs = [lambda i=i: i for i in range(3)]      # fix: save i as a default
print([f() for f in funcs])                    # [0, 1, 2]
```
- A lambda looks up `i` **when it runs**, not when it is created.

---

## 5. Recursion

### What it is
- A function that **calls itself** on a smaller problem.
- It needs a **base case** (when to stop) and a **recursive case**.

### Example: factorial
```python
def fact(n):
    if n <= 1:              # base case
        return 1
    return n * fact(n - 1)  # recursive case

print(fact(4))              # 24
```
**Flowchart of `fact(3)`**
```text
fact(3) -> 3 * fact(2)
                 |
                 +-> 2 * fact(1)
                          |
                          +-> 1          (base case)
          values come back:  1 -> 2*1=2 -> 3*2=6
```
- ⚠️ No base case → **RecursionError** (default limit about 1000 calls).
- Use a loop when depth can be large.

---

## 6. Functions are objects (needed for closures and decorators)

### What it is
- A function is a **value** like a number or a list. You can store it in a variable, put it in a list, pass it to another function and return it.
- `f` = the function itself. `f()` = **run** it.

### Example
```python
def greet(name):
    return "Hi " + name

say = greet                       # no brackets: a second name for the function
print(say("Ann"))                 # Hi Ann

def run_twice(func, value):       # a function that takes a function
    return func(func(value))

print(run_twice(lambda n: n + 1, 5))      # 7

ops = {"double": lambda n: n * 2, "square": lambda n: n * n}
print(ops["square"](4))                   # 16   (a dict of functions)
```
- ⚠️ `say = greet()` runs `greet` now and stores its result. Leave out the brackets to store the function.
- This is what `map`, `sorted(key=...)`, callbacks and decorators rely on.

---

## 7. Closures (story)

### What it is
> **Story.** An outer function builds a small **machine** (an inner function) and hands it to you. Even after the outer function has finished, the machine **remembers the values** it was built with, like a backpack it carries.

### Syntax
```
def outer(setting):
    def inner(x):
        return ... setting ...      # uses outer's variable
    return inner                    # return the function, NOT inner()
```

### Example
```python
def make_multiplier(n):
    def multiply(x):
        return x * n               # n is remembered
    return multiply

double = make_multiplier(2)
triple = make_multiplier(3)
print(double(5))                   # 10
print(triple(5))                   # 15
```
```text
make_multiplier(2) --> returns multiply  [backpack: n = 2]  --> double
make_multiplier(3) --> returns multiply  [backpack: n = 3]  --> triple
```

### Changing a remembered value: `nonlocal`
```python
def counter():
    count = 0
    def step():
        nonlocal count            # change the outer variable
        count += 1
        return count
    return step

c = counter()
print(c(), c(), c())              # 1 2 3
```
- Closure = state **without** a class. Used for configuration and decorators.

---

## 8. Decorators (story)

### What it is
> **Story.** A decorator is a **gift wrapper for a function**. The original function stays inside, but the wrapper does extra work **before and after** it (timing, logging, checking).

- A **decorator** is a function that takes a function and returns a new function.
- `@name` above a `def` is a short way to apply it.

### Syntax
```
def decorator(func):
    def wrapper(*args, **kwargs):
        ...before...
        result = func(*args, **kwargs)
        ...after...
        return result
    return wrapper

@decorator
def my_func(): ...          # same as  my_func = decorator(my_func)
```

### Example: log every call
```python
def log_calls(func):
    def wrapper(*args, **kwargs):
        print("calling", func.__name__)
        result = func(*args, **kwargs)
        print("done")
        return result
    return wrapper

@log_calls
def add(a, b):
    return a + b

print(add(2, 3))
# calling add
# done
# 5
```
**Flowchart 1: what `@log_calls` does (runs once, when Python reads the code)**
```text
def add(a, b): ...        ->  original add is created
        |
@log_calls                ->  Python runs:  add = log_calls(add)
        |
        v
log_calls(add) builds wrapper, which remembers the original add
        |
        v
the name "add" now points to WRAPPER  (original add is hidden inside it)
```
**Flowchart 2: what happens on every call `add(2, 3)`**
```text
you call add(2, 3)
        |
        v
  [ wrapper ]  <- this is what "add" really is now
        | print "calling add"
        v
  [ original add(2, 3) ]  -> returns 5
        |
        v
  [ wrapper ]  print "done", return 5
        |
        v
   you get 5
```

### 8.1 Keep the function's name: `@wraps`
```python
from functools import wraps

def log_calls(func):
    @wraps(func)                       # keeps name and docstring
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs)
    return wrapper

@log_calls
def add(a, b):
    """Add two numbers."""
    return a + b

print(add.__name__)                    # add    (without @wraps it would be 'wrapper')
```
**Flowchart: what `@wraps(func)` does**
```text
WITHOUT @wraps                           WITH @wraps(func)

add = wrapper                            add = wrapper
add.__name__  -> "wrapper"  (wrong)      @wraps copies name + docstring from the
add.__doc__   -> None                    original function onto wrapper
                                         add.__name__  -> "add"        (correct)
                                         add.__doc__   -> "Add two numbers."
```
- Same behaviour when you call it. Only the **name and docstring** are kept, which matters for debugging, logs and tools like FastAPI.

### 8.2 Decorator with its own argument (3 layers)
```python
from functools import wraps

def repeat(times):                     # layer 1: takes the setting
    def decorator(func):               # layer 2: takes the function
        @wraps(func)
        def wrapper(*args, **kwargs):  # layer 3: runs on each call
            for _ in range(times):
                func(*args, **kwargs)
        return wrapper
    return decorator

@repeat(3)
def hello():
    print("hello")

hello()                                # hello  hello  hello
```
- `@repeat(3)` first calls `repeat(3)`, which returns the decorator.

**Flowchart A: how it is built (runs once)**
```text
@repeat(3)
def hello(): ...

step 1:  repeat(3)          -> layer 1 runs, remembers times = 3
                               and returns "decorator"
            |
            v
step 2:  decorator(hello)   -> layer 2 runs with the original hello
                               and returns "wrapper"
            |
            v
step 3:  hello = wrapper    (wrapper remembers: times = 3 and the original hello)
```
**Flowchart B: the call `hello()`**
```text
hello()  ==  wrapper()
     |
     v
 repeat 3 times  (times = 3 was remembered, this is a closure)
     |
     +--> run original hello()  -> prints "hello"
     +--> run original hello()  -> prints "hello"
     +--> run original hello()  -> prints "hello"
     |
     v
   end
```
- **Memory trick:** `@repeat(3)` has **brackets**, so there are **3 layers**: setting → function → call. Without brackets (`@log_calls`) there are only 2 layers.

### 8.2b Two decorators on one function
```python
def bold(f):
    return lambda: "<b>" + f() + "</b>"

def italic(f):
    return lambda: "<i>" + f() + "</i>"

@bold
@italic
def text():
    return "hi"

print(text())                  # <b><i>hi</i></b>
```
- The one **closest to `def`** is applied first (`italic`), then `bold` wraps it.

**Flowchart A: how it is built (runs once, when Python reads the code)**
```text
text = original function
   |
   |  @italic  (closest to def, applied FIRST)
   v
text = italic(text)   ->  box 1: [ italic wrapper { original text } ]
   |
   |  @bold   (applied SECOND)
   v
text = bold(text)     ->  box 2: [ bold wrapper { box 1 } ]

Gift picture:  bold( italic( original ) )   ->  wrapped in italic first, then in bold
```
**Flowchart B: the call `text()` (goes in through the outer, out through the same)**
```text
text()
  |
  v
[ bold wrapper ] -- calls inside --> [ italic wrapper ] -- calls inside --> [ original text ]
                                                                                  |
                                                                       returns "hi"
                                                                                  |
                                    italic adds tags: "<i>hi</i>"  <--------------+
                                                  |
        bold adds tags: "<b><i>hi</i></b>"  <-----+
                  |
                  v
          you get <b><i>hi</i></b>
```

### 8.2c A decorator that checks its input
```python
from functools import wraps

def positive_only(func):
    @wraps(func)
    def wrapper(n):
        if n < 0:
            raise ValueError("n must be positive")
        return func(n)
    return wrapper

@positive_only
def root(n):
    return n ** 0.5

print(root(9))                 # 3.0
```
**Flowchart: `root(9)` (good input) and `root(-4)` (bad input)**
```text
you call root(9)  or  root(-4)
        |
        v
  [ wrapper(n) ]
        |
        v
     n < 0 ?
     |no (9)                        |yes (-4)
     v                              v
 [ original root(9) ]          raise ValueError
     returns 3.0               (original root is NEVER run)
     |
     v
 you get 3.0
```
- A decorator can **stop** the call before the original function runs. This is how login checks and input checks work.

### 8.3 Decorators you will meet later
- `@property`, `@staticmethod`, `@classmethod` (Topic 06).
- `@app.get("/")` in FastAPI, `@pytest.fixture` in pytest, `@dataclass` (Topic 09).

---

## 9. Handy tools from `functools`

### 9.1 `lru_cache`: remember results
```python
from functools import lru_cache

@lru_cache(maxsize=None)
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)

print(fib(30))                         # 832040   (fast, each value computed once)
```

### 9.2 `partial`: fix some arguments
```python
from functools import partial

def power(base, exp):
    return base ** exp

square = partial(power, exp=2)
print(square(5))                       # 25
```

### 9.3 `reduce`: combine into one value
```python
from functools import reduce
print(reduce(lambda a, b: a + b, [1, 2, 3, 4]))     # 10
```

---

## 10. Good habits ("use this when building")
- One function = **one job**, with a clear name (`clean_text`, `load_rows`).
- **Pure function** (same input → same output, no side effects) is easiest to test.
- Write a one-line **docstring**.
- Return values instead of printing inside logic.
- Use `*args` / `**kwargs` mostly in wrappers and decorators.

---

## 🧠 Quick Revision
- `def name(params): ... return value`; no `return` gives `None`; `return a, b` gives a tuple.
- Parameters: required, default, `*args` (tuple), keyword-only (after `*`), `**kwargs` (dict). Call with `f(*list)` / `f(**dict)`.
- Scope **LEGB**; assigning inside a function makes a local name; use `global` / `nonlocal` only when needed.
- `lambda x: expr` = tiny function; loop lambdas need `i=i`.
- `map`, `filter`, `sorted(key=...)`; comprehensions are usually clearer.
- Recursion needs a **base case**.
- **Closure:** inner function remembers outer variables (`nonlocal` to change them).
- **Decorator:** `wrapper` around a function; use `@wraps(func)`; with arguments it has 3 layers.
- `lru_cache` for speed, `partial` to pre-fill arguments.
- **Next:** 05 Modules, packages, pip and virtual environments.