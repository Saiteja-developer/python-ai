# 01 — Python Basics: Types, Numbers, Strings, Conditions, Loops

> **Phase 0 · Step 1 of 7.** Learn in this order: **variables → numbers → strings → True/False → if → loops.**
> Each concept: **What it is → Syntax → Example → Remember.**
> `⚠️` = a mistake people make. `🎯` = interview point. Output is written in `# comments`.

---

## 1. Variables and data types

### What it is
- A **variable** is a name that points to a value.
- Python has **no type declaration**: `x = 5` is enough (Java: `int x = 5;`).
- The type belongs to the **value**, not the name. The same name can point to a different type later.

### The 5 basic types
| Type | Meaning | Example |
|---|---|---|
| `int` | whole number | `10`, `-3` |
| `float` | decimal number | `3.14` |
| `str` | text | `"hello"` |
| `bool` | `True` or `False` | `True` |
| `NoneType` | "no value" (Java `null`) | `None` |

### Syntax
```
name = value
type(name)                 # find the type
isinstance(name, int)      # True / False check
int("5")  float("2.5")  str(10)  bool(0)     # convert types
```

### Example
```python
age = 20
price = 99.5
name = "Veeraj"
passed = True
nothing = None

print(type(age))            # <class 'int'>
print(type(price))          # <class 'float'>
print(type(name))           # <class 'str'>
print(type(nothing))        # <class 'NoneType'>

age = "twenty"              # same name, new type: allowed
print(type(age))            # <class 'str'>
```

### Converting types
```python
print(int("5") + 1)         # 6
print(float("2.5"))         # 2.5
print(str(10) + "!")        # 10!
print(int(3.9))             # 3   (cuts the decimal, does not round)
```
- `int("abc")` raises **ValueError**. Only number-looking text can be converted.
- `"5" + 1` raises **TypeError**. Python never mixes text and numbers by itself.

### Remember
- Variable names: letters, digits, `_`; cannot start with a digit; case matters (`age` ≠ `Age`).
- Style: `snake_case` for variables, `UPPER_CASE` for constants.
- Multiple assignment: `a, b = 1, 2` and swap with `a, b = b, a`.

---

## 1b. `print`, `input` and comments

### Syntax
```
print(value1, value2, sep=" ", end="\n")
name = input("message: ")        # always returns a STRING
# a one-line comment
"""a docstring or multi-line text"""
```

### Example
```python
print("a", "b", "c")                 # a b c
print("a", "b", sep="-")             # a-b
print("loading", end="...")          # loading...   (no new line after it)
print()                              # empty line
print("done")                        # done

# age = input("Enter age: ")         # user types 20  ->  age is "20" (a str!)
# age = int(input("Enter age: "))    # convert to a number
```
- ⚠️ `input()` always gives **text**. `"20" + 1` fails; use `int(...)` first.
- Comments start with `#`. Write **why**, not what.
- Number literals: `1_000_000` (underscores for reading), `0b101` (binary), `0xFF` (hex), `1e3` = `1000.0`.

---

## 2. Numbers and operators

### What it is
- `int` has **no size limit** (Java `int` overflows, Python does not).
- `float` is a decimal number stored in binary, so it is **slightly inexact** (see 2.3).

### Syntax
| Operator | Meaning | Example | Result |
|---|---|---|---|
| `+ - *` | add, subtract, multiply | `7 * 2` | `14` |
| `/` | divide (**always float**) | `7 / 2` | `3.5` |
| `//` | floor divide (whole part) | `7 // 2` | `3` |
| `%` | remainder | `7 % 2` | `1` |
| `**` | power | `2 ** 3` | `8` |

### 2.1 Example
```python
print(7 / 2)        # 3.5
print(7 // 2)       # 3
print(7 % 2)        # 1
print(2 ** 10)      # 1024
print(-7 // 2)      # -4   (rounds DOWN, not towards zero like Java)
print(2 ** 100)     # 1267650600228229401496703205376  (no overflow)
```
- ⚠️ **Java difference:** `7 / 2` is `3` in Java but `3.5` in Python. Use `//` for whole-number division.

### 2.2 Shortcuts and useful functions
```python
x = 10
x += 5              # same as x = x + 5  -> 15
print(abs(-4))      # 4
print(max(3, 9, 5)) # 9
print(min(3, 9, 5)) # 3
print(sum([1, 2, 3]))   # 6
print(divmod(17, 5))    # (3, 2)   quotient and remainder
```

### 2.2b `math` module (common functions)
```python
import math
print(math.sqrt(25))        # 5.0
print(math.floor(3.7))      # 3     round down
print(math.ceil(3.2))       # 4     round up
print(math.pi)              # 3.141592653589793
print(math.factorial(5))    # 120
print(math.gcd(12, 18))     # 6
print(math.log(100, 10))    # 2.0
print((5.0).is_integer())   # True
print(True + True)          # 2     bool is a number: True = 1, False = 0
```

### 2.3 Float is not exact (a short story)
> A computer stores numbers in binary. Just like `1/3` cannot be written exactly in decimal (0.3333…), `0.1` cannot be written exactly in binary. So tiny errors appear.

```python
print(0.1 + 0.2)                    # 0.30000000000000004
print(0.1 + 0.2 == 0.3)             # False
```
**Fix 1: compare with a tolerance**
```python
import math
print(math.isclose(0.1 + 0.2, 0.3))     # True
```
**Fix 2: use `Decimal` for money**
```python
from decimal import Decimal
print(Decimal("0.1") + Decimal("0.2"))  # 0.3
```
- Always give `Decimal` a **string** (`Decimal("0.1")`), not a float.
- 🎯 **Interview:** why is `0.1 + 0.2 != 0.3`? Binary floating point. Never use `==` on floats.

### 2.4 Rounding
```python
print(round(3.14159, 2))    # 3.14
print(round(2.5))           # 2    (banker's rounding: .5 goes to the EVEN number)
print(round(3.5))           # 4
print(round(0.5))           # 0
```
- ⚠️ `round(2.5)` is `2`, not `3`. Python rounds exact halves to the nearest **even** number.

---

## 3. Strings

### What it is
- A **string** is text inside quotes: `'hi'` or `"hi"` (same thing).
- Strings are **immutable**: you cannot change one character; you make a new string.
- Each character has a position (**index**) starting at `0`. Negative index counts from the end.

### Syntax
```
s = "Python"
s[0]            # first character
s[-1]           # last character
s[start:stop]   # slice: stop is NOT included
s[start:stop:step]
len(s)          # length
"th" in s       # membership check
```

### 3.1 Indexing and slicing
```text
 P   y   t   h   o   n
 0   1   2   3   4   5      <- index
-6  -5  -4  -3  -2  -1      <- negative index
```
```python
s = "Python"
print(s[0])         # P
print(s[-1])        # n
print(s[0:3])       # Pyt      (index 0,1,2)
print(s[2:])        # thon     (from 2 to end)
print(s[:2])        # Py       (start to 1)
print(s[::2])       # Pto      (every 2nd)
print(s[::-1])      # nohtyP   (reverse)
print(len(s))       # 6
print("th" in s)    # True
```

### 3.2 Immutable
```python
s = "Python"
# s[0] = "J"        # TypeError: 'str' object does not support item assignment
s = "J" + s[1:]     # make a NEW string instead
print(s)            # Jython
```

### 3.3 Common methods (all return a **new** string)
| Method | What it does | Example | Result |
|---|---|---|---|
| `upper()` / `lower()` | change case | `"Hi".upper()` | `HI` |
| `strip()` | remove spaces at both ends | `"  hi ".strip()` | `hi` |
| `replace(a, b)` | replace text | `"cat".replace("c","b")` | `bat` |
| `split(sep)` | text → list | `"a,b".split(",")` | `['a','b']` |
| `join(list)` | list → text | `"-".join(["a","b"])` | `a-b` |
| `startswith(x)` / `endswith(x)` | check start / end | `"file.py".endswith(".py")` | `True` |
| `find(x)` | index of x, or `-1` | `"hello".find("l")` | `2` |
| `count(x)` | how many times | `"banana".count("a")` | `3` |
| `isdigit()` | only digits? | `"123".isdigit()` | `True` |

```python
text = "  Hello, World  "
print(text.strip())                  # Hello, World
print(text.strip().lower())          # hello, world
print("a,b,c".split(","))            # ['a', 'b', 'c']
print("-".join(["2026", "12", "13"]))# 2026-12-13
print("banana".count("a"))           # 3
print("hello world".title())         # Hello World
```
- ⚠️ `text.upper()` does **not** change `text`. Write `text = text.upper()`.
- **Chaining** works left to right: `text.strip().lower().split()`.

### 3.3b More string tools
```python
print("ab" + "cd")                 # abcd      join with +
print("ab" * 3)                    # ababab    repeat with *
print("hello".capitalize())        # Hello
print("5".zfill(3))                # 005       pad with zeros
print("abc".isalpha())             # True      only letters?
print("abc1".isalnum())            # True      letters or digits only?
print("  hi".lstrip(), "hi  ".rstrip() + "|")   # hi hi|
print("a-b-c".split("-", 1))       # ['a', 'b-c']   split only once
print("a b".replace(" ", ""))      # ab
print("it's")                      # it's      different quote outside = no escape needed
print('say "hi"')                  # say "hi"
print("Hello" < "hello", "a" < "b")# True True   compared by character code, capitals first
```
- Old styles you may see in other code: `"Hi %s" % name` and `"Hi {}".format(name)`. Use f-strings.
- ⚠️ `"5" + 5` is an error, `"5" * 5` is `55555`.

### 3.4 f-strings (the best way to build text)
**Syntax:** `f"text {expression:format} text"`
```python
name, marks = "Ann", 87.456
print(f"{name} scored {marks}")          # Ann scored 87.456
print(f"{marks:.1f}")                    # 87.5       (1 decimal)
print(f"{1234567:,}")                    # 1,234,567  (commas)
print(f"{5:03d}")                        # 005        (pad with zeros)
print(f"{name:>6}|{name:<6}|{name:^6}|") #    Ann|Ann   | Ann  |
print(f"{2 + 3 = }")                     # 2 + 3 = 5  (debug style)
```
- Format codes after `:` → `.2f` decimals, `,` commas, `>` right, `<` left, `^` centre, `05d` zero pad.
- `{name!r}` shows quotes (the "repr"), useful in debugging.

### 3.5 Special strings
```python
print("line1\nline2")           # \n = new line
print(r"C:\new\folder")         # r"..." raw string: backslash stays as it is
note = """first line
second line"""                  # triple quotes: many lines
print(note)
```
- **Windows paths:** use raw strings `r"C:\Users\me"` (or forward slashes).

### 3.6 Unicode in one minute
- Python 3 strings are **Unicode**, so `"नमस्ते"` and `"😀"` work.
- `ord("A")` → `65`, `chr(65)` → `A`.
- Text ↔ bytes: `"é".encode("utf-8")` → `b'\xc3\xa9'`, and `.decode("utf-8")` goes back.
- `len("é")` counts **characters**, `len("é".encode())` counts **bytes** (2).
- Always read and write files with `encoding="utf-8"` (Topic 08).

---

## 4. True / False: comparison, logic, truthiness

### What it is
- **Comparison** gives `True` or `False`: `== != < > <= >=`.
- **Logic** joins them: `and`, `or`, `not`.
- **Truthiness:** every value counts as `True` or `False` inside an `if`.

### Syntax
```
a == b      a != b      a < b      a <= b
x and y     x or y      not x
a < b < c               # chained comparison
x is None               # identity check
x in collection         # membership
```

### 4.1 Example
```python
age = 20
print(age >= 18 and age < 60)    # True
print(18 <= age < 60)            # True   (chained, same meaning)
print(not (age > 30))            # True
print("a" in "cat")              # True
```

### 4.2 Falsy values (everything else is truthy)
```text
FALSY (counts as False)            TRUTHY (counts as True)
0   0.0                            any other number  (5, -1)
""  (empty string)                 any non-empty string ("0", " ")
[]  ()  {}  set()  (empty)         any non-empty list/tuple/dict/set
None                               everything else
```
```python
name = ""
if not name:
    print("name is empty")      # name is empty

items = [1, 2]
if items:
    print("has items")          # has items
```
- ⚠️ `"0"` and `" "` are **truthy** (non-empty text). Only `""` is falsy.
- ⚠️ `0` is falsy, so `if count:` is wrong when `0` is a valid value. Use `if count is not None:`.

### 4.3 `is None` vs `== None`
```python
x = None
print(x is None)        # True   <- always use this
```
- `None` is a single object, so test with **`is`**, never `==`.

### 4.4 Short-circuit `and` / `or`
- `a and b` → if `a` is falsy return `a`, else return `b`.
- `a or b` → if `a` is truthy return `a`, else return `b`.
```python
print(0 or "default")           # default
print("Ann" or "default")       # Ann
print([] and "never")           # []
name = "" or "Guest"            # a handy default
print(name)                     # Guest
```
- The second side is **not evaluated** when the first side decides the result.

---

## 5. Decisions: `if`, `elif`, `else`, `match`

### Syntax
```
if condition:
    ...
elif other_condition:
    ...
else:
    ...
```
- The **indentation (4 spaces)** is the code block. There are no `{ }`.
- The line ending the condition needs a **colon `:`**.

### 5.1 Example
```python
marks = 72
if marks >= 90:
    grade = "A"
elif marks >= 60:
    grade = "B"
else:
    grade = "C"
print(grade)            # B
```
- Python checks from top to bottom and runs **only the first true branch**.

### 5.2 One-line if (ternary)
**Syntax:** `value_if_true if condition else value_if_false`
```python
age = 20
status = "adult" if age >= 18 else "minor"
print(status)           # adult
```

### 5.3 `match` (Python 3.10+; Java `switch`)
**Syntax**
```
match value:
    case pattern1:
        ...
    case pattern2 | pattern3:
        ...
    case _:                  # default
        ...
```
```python
command = "stop"
match command:
    case "go":
        print("moving")
    case "stop" | "halt":
        print("stopping")        # stopping
    case _:
        print("unknown")
```
Match a **list shape**:
```python
point = [0, 5]
match point:
    case [0, y]:
        print("on the y axis at", y)     # on the y axis at 5
    case [x, y]:
        print("point", x, y)
```
- No `break` is needed; only one case runs.

---

## 6. Loops

### 6.1 `for` loop
**What it is:** goes through items one by one.

**Syntax**
```
for item in something:
    ...
```
```python
for ch in "abc":
    print(ch)                    # a  b  c  (one per line)
```

### 6.2 `range()`: numbers in a row
**Syntax:** `range(stop)`, `range(start, stop)`, `range(start, stop, step)` — `stop` is **not included**.
```python
print(list(range(5)))            # [0, 1, 2, 3, 4]
print(list(range(2, 6)))         # [2, 3, 4, 5]
print(list(range(10, 0, -3)))    # [10, 7, 4, 1]
for i in range(3):
    print("round", i)            # round 0, round 1, round 2
```

### 6.3 `while` loop
**What it is:** repeats while the condition is `True`.
```python
n = 3
while n > 0:
    print(n)                     # 3  2  1
    n -= 1
```
- ⚠️ Forget `n -= 1` and the loop never ends. Stop with **Ctrl + C**.

### 6.4 `break`, `continue`, `else`
- `break` → leave the loop now.
- `continue` → skip to the next round.
- `else` on a loop → runs **only if the loop finished without `break`**.

```python
for n in [1, 3, 5, 6, 7]:
    if n % 2 == 0:
        print("first even:", n)     # first even: 6
        break
else:
    print("no even number")
```
**Flowchart of the example above**
```text
        start
          |
          v
   +--> next n? --no more items--> run else: "no even number" --> end
   |      | yes
   |      v
   |   n % 2 == 0 ?
   |      | no                 | yes
   +------+                    v
 (go to next n)         print n, BREAK --> end   (else is skipped)
```
- 🎯 **Interview:** `for-else` runs the `else` block only when no `break` happened. Use it for "search and not found".

### 6.4b Nested loops, `pass`, and looping with an index
```python
for i in range(1, 3):
    for j in range(1, 4):
        print(i * j, end=" ")      # 1 2 3 2 4 6
    print()                        # new line after each row

for i in range(3):
    pass                           # pass = do nothing (placeholder for code to write later)

word = "cat"
for i in range(len(word)):         # works, but `for ch in word` or enumerate is nicer
    print(i, word[i])              # 0 c   1 a   2 t
```
- `while True:` with a `break` inside is the usual way to loop until something happens.
- A `while` loop also has an `else` (runs if no `break`), like `for`.

### 6.5 Walrus `:=` (assign and use in one step)
```python
text = "hello world"
if (n := len(text)) > 5:
    print(f"long text of {n} characters")   # long text of 11 characters
```
- Use it only when it makes code shorter and still clear.

### 6.6 Putting it together: clean a message
```python
raw = "  HELLO   World!  "
clean = " ".join(raw.lower().split())
print(clean)                     # hello world!
```
- `split()` with no argument splits on any spaces and drops empty parts; `join` glues back with one space.

---

## 🧠 Quick Revision
- **Types:** `int float str bool None`; use `type()`, convert with `int() float() str()`.
- **Numbers:** `/` gives float, `//` whole part, `%` remainder, `**` power. Floats are inexact: use `math.isclose` or `Decimal("...")`. `round(2.5)` is `2`.
- **Strings:** immutable, index from 0, slice `s[a:b:c]`, methods return **new** strings, build text with **f-strings** (`{x:.2f}`, `{n:,}`).
- **Truthiness:** falsy = `0, 0.0, "", [], (), {}, set(), None`; test `None` with `is None`.
- `and` / `or` return one of their values, and they stop early.
- **Decisions:** `if / elif / else` (indentation + colon), ternary `a if cond else b`, `match` with `case _:` default.
- **Loops:** `for x in items`, `range(start, stop, step)`, `while`, `break`, `continue`, loop `else` (runs if no `break`).
- **Next:** 02 Collections (list, tuple, dict, set).