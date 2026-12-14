# 08 — Error Handling and Files

> **Phase 0 · Step 8.** Order (easy → hard): **exceptions → try/except → hierarchy → else/finally → raise and custom errors → files (`with`, modes, reading) → CSV → JSON → your own `with` → patterns.**
> `⚠️` = a mistake (including the ones from your assignment). `🎯` = interview point. Output is in `# comments`.

---

## PART A — Errors

## 1. What an exception is

### What it is
- An **exception** is an error that happens **while the program runs**.
- Not handled → the program **stops** and prints a **traceback**.
- Handled → you catch it and the program **continues**.

### Common exceptions
| Exception | When it happens |
|---|---|
| `ZeroDivisionError` | `10 / 0` |
| `ValueError` | right type, wrong value: `int("abc")` |
| `TypeError` | wrong type: `"5" + 1`, `int(None)` |
| `KeyError` | missing dict key |
| `IndexError` | list position too big |
| `AttributeError` | `None.upper()` |
| `FileNotFoundError` | wrong file path |
| `PermissionError` | file protected or open in another program |

### Reading a traceback
```text
Traceback (most recent call last):
  File "main.py", line 5, in <module>      <- where it happened (read this second)
    print(10 / 0)
ZeroDivisionError: division by zero         <- type + message (READ THIS FIRST, the last line)
```

---

## 2. `try / except`

### Syntax
```
try:
    risky code
except ErrorType:
    what to do if that error happens
```

### Example
```python
def div(a, b):
    try:
        return a / b
    except ZeroDivisionError:
        return "cannot divide by zero"

print(div(10, 2))      # 5.0
print(div(1, 0))       # cannot divide by zero
```
**Flowchart**
```text
try block runs line by line
   |
   +-- no error --------------> skip except, continue
   |
   +-- error at line X --> rest of try is SKIPPED
                                |
                                v
                      matching except runs --> continue after the whole block
```

### Several `except` blocks and the error object
**Syntax**
```
try: ...
except TypeA: ...
except (TypeB, TypeC) as e:     # one handler for two types; e = the error object
    print(e)
```
```python
for v in ["12", "abc", None]:
    try:
        print(int(v))
    except ValueError:
        print("not a number")
    except TypeError:
        print("wrong type")
# 12
# not a number
# wrong type

d = {"a": 1}
try:
    d["z"]
except KeyError as e:
    print("missing key:", e)       # missing key: 'z'
```
- Same handler for both: `except (ValueError, TypeError): return default` (shorter version of your `safe_int`).

---

## 3. Which `except` runs? The family tree (story)

> **Story.** Exceptions are a **family tree**. `Exception` is the grandparent of almost everything. A handler for a **parent also catches all its children**. Python reads the `except` lines **from top to bottom** and runs the **first one that fits**.

```text
BaseException
 └── Exception
      ├── LookupError ── KeyError, IndexError
      ├── ArithmeticError ── ZeroDivisionError
      ├── ValueError
      ├── TypeError
      └── OSError ── FileNotFoundError, PermissionError
```
```python
def f(x):
    try:
        return 10 / x
    except Exception:              # parent listed FIRST: it catches ZeroDivisionError too
        return "general"
    except ZeroDivisionError:      # never reached
        return "zero"

print(f(0))                        # general
print(KeyError.__mro__)
# (<class 'KeyError'>, <class 'LookupError'>, <class 'Exception'>, <class 'BaseException'>, <class 'object'>)
```
- ⚠️ **Rule: specific first, general last.** Put `ZeroDivisionError` **above** `Exception`. (Java refuses to compile this; Python silently never runs the second block.)
- ⚠️ `except:` (bare) and `except Exception:` everywhere hide real bugs and even catch `Ctrl+C` (bare). Catch only what you can handle.
- 🎯 **Interview:** why is a broad `except Exception` risky? It swallows bugs you did not expect, so they stay hidden.

---

## 4. `else` and `finally`

### What it is
| Block | Runs when |
|---|---|
| `else` | the `try` had **no error** |
| `finally` | **always**: error, no error, even when `return` is used (clean-up) |

### Example
```python
def run(x):
    try:
        n = int(x)
    except ValueError:
        print("bad")
        return
    else:
        print("ok", n)
    finally:
        print("always")

run("5")      # ok 5   /   always
run("x")      # bad    /   always
```
```text
try ──ok──► else ──► finally
 │
 └─error─► except ─► finally
```

### ⚠️ `finally` and `return` (assignment mistake)
```python
def g():
    try:
        print("A")
        return "T"
    finally:
        print("B")

print(g())
# A
# B
# T
```
> **Story.** `return "T"` is like **writing the answer on a note** and walking to the door. `finally` says "wait, clean up first" and prints `B`. **Then** the note is handed over and `print` shows `T`.
```text
g() runs  → prints A
          → return "T" is READY (value kept aside)
          → finally runs → prints B
          → value "T" is handed to the caller
print(...) → prints T
```
- So the order is **A, B, T** (not A, T, B). `finally` always finishes **before** the caller gets the returned value.
- Use `finally` for **closing** things (files, connections), not for returning values.

---

## 5. `raise`, custom errors, `assert`

### Syntax
```
raise ErrorType("message")                  # you throw an error
raise NewError("msg") from original         # keep the original as the cause
class MyError(Exception): ...               # your own error type
assert condition, "message"                 # error if the condition is False
```

### 5.1 `raise`
```python
def set_age(a):
    if a < 0:
        raise ValueError("age cannot be negative")
    return a

try:
    set_age(-1)
except ValueError as e:
    print(e)                       # age cannot be negative
```
- Inside `except`, a bare `raise` **throws the same error again** (after logging it, for example).

### 5.2 Chain: keep the original cause
```python
try:
    try:
        int("x")
    except ValueError as e:
        raise RuntimeError("config broken") from e
except RuntimeError as e:
    print(e, "| cause:", repr(e.__cause__))
# config broken | cause: ValueError("invalid literal for int() with base 10: 'x'")
```

### 5.3 Custom error with data
```python
class InsufficientFunds(Exception):
    def __init__(self, balance, amount):
        super().__init__(f"balance {balance}, need {amount}")
        self.balance = balance
        self.amount = amount

def withdraw(balance, amount):
    if amount <= 0:
        raise ValueError("amount must be positive")
    if amount > balance:
        raise InsufficientFunds(balance, amount)
    return balance - amount
```
- Own errors make code readable: `except InsufficientFunds` says exactly what went wrong.

### ⚠️ Test **every** case separately (assignment mistake)
> In **one** `try` block, the **first** error jumps straight to `except`. The lines after it **never run**, so cases after it are **never tested**.
```python
# WRONG: the ValueError case is never reached
try:
    print(withdraw(1000, 250))
    print(withdraw(100, 500))      # raises here, the try block ends
    print(withdraw(100, -5))       # never runs
except InsufficientFunds as e:
    print("Error:", e)

# RIGHT: one try per case (a loop keeps it short)
for balance, amount in [(1000, 250), (100, 500), (100, -5)]:
    try:
        print("new balance:", withdraw(balance, amount))
    except InsufficientFunds as e:
        print("Error:", e, "| short by", e.amount - e.balance)
    except ValueError as e:
        print("Invalid input:", e)
# new balance: 750
# Error: balance 100, need 500 | short by 400
# Invalid input: amount must be positive
```

### 5.4 `assert` vs `raise`
```python
try:
    assert 1 > 2, "math broke"
except AssertionError as e:
    print("assert:", e)            # assert: math broke
```
| | `raise` | `assert` |
|---|---|---|
| Used for | **bad input or situation** from users, files, APIs (it can happen in real life) | **a bug check by the developer**: "this must never be False" |
| Example | `raise ValueError("age cannot be negative")` | `assert len(items) > 0, "list should not be empty here"` |
| Can be switched off? | no | yes (`python -O` removes asserts) |

- ⚠️ `assert` is **not** only "for math". Never use it to check user input, because it can be disabled.

### 5.5 Style: EAFP vs LBYL (🎯 Interview)
- **LBYL** = "Look Before You Leap": `if key in d: use d[key]`.
- **EAFP** = "Easier to Ask Forgiveness than Permission": `try: use d[key] except KeyError: ...`.
- Python style prefers **EAFP** (shorter, and it avoids the case where something changes between the check and the use).

---

## PART B — Files

## 6. Open, write, read: the `with` statement

### Syntax
```
with open(path, mode, encoding="utf-8") as f:
    ...             # the file is closed automatically at the end of the block
```
| Mode | Meaning |
|---|---|
| `"r"` | read (default); error if the file is missing |
| `"w"` | write: **erases old content**, creates the file if missing |
| `"a"` | append: adds at the **end**, keeps old content |
| `"x"` | create; error if the file already exists |
| `"rb"`, `"wb"` | bytes (images, PDFs) |
| `"r+"` | read **and** write |

> **Story.** `with` is a **door that closes itself**. Even if an error happens inside, the file is closed properly. Plain `open()` needs you to remember `f.close()`, and an error before it leaves the file open.

### Example
```python
with open("demo.txt", "w", encoding="utf-8") as f:
    f.write("line one\nline two\n")
    f.write("line three\n")

with open("demo.txt", encoding="utf-8") as f:
    print(f.read())
# line one
# line two
# line three
```

### ⚠️ Write-only and read-only (assignment mistake)
```python
f = open("log.txt", "w", encoding="utf-8")
# f.read()     # io.UnsupportedOperation: not readable
f.close()
```
- A file opened with `"w"` is **write only**, so `read()` fails.
- ⚠️ Worse: `"w"` **erased** `log.txt` the moment it opened. The old content is already lost.
- **Fix:** open for reading: `open("log.txt", encoding="utf-8")` (mode `"r"`).

### `"w"` vs `"a"` (🎯 Interview)
```python
with open("note.txt", "w", encoding="utf-8") as f:
    f.write("first\n")
with open("note.txt", "w", encoding="utf-8") as f:    # "w" again: old text GONE
    f.write("second\n")
with open("note.txt", "a", encoding="utf-8") as f:    # "a": adds at the end
    f.write("third\n")
print(open("note.txt", encoding="utf-8").read())
# second
# third
```

---

## 7. Four ways to read

| Way | Gives | Use when |
|---|---|---|
| `f.read()` | one big string | small files |
| `f.readline()` | one line | step by step |
| `f.readlines()` | list of lines (each with `\n`) | small files, need a list |
| `for line in f:` | one line at a time | **big files** (lazy, like Topic 07) |

```python
with open("demo.txt", encoding="utf-8") as f:
    print(f.readline().strip())      # line one
    print(f.readlines())             # ['line two\n', 'line three\n']

with open("demo.txt", "a", encoding="utf-8") as f:
    f.write("four\n")

with open("demo.txt", encoding="utf-8") as f:
    for i, line in enumerate(f, 1):
        print(i, line.strip())       # 1 line one ... 4 four
    print(f.closed)                  # False  (inside with)
print(f.closed)                      # True   (closed automatically)
```
- The file remembers its **position**: after `readline()`, `readlines()` continues from there.

### ⚠️ A "blank" line is not empty (assignment mistake)
```python
with open("nums.txt", "w", encoding="utf-8") as f:
    f.write("10\n20\nabc\n\n30\nxyz\n")

with open("nums.txt", encoding="utf-8") as f:
    print([line for line in f])
# ['10\n', '20\n', 'abc\n', '\n', '30\n', 'xyz\n']
```
- Every line keeps its `\n`, so the blank line is `"\n"` with **length 1**, not 0. `if len(line) > 0` is **always true**, so the blank line went to `int("\n")`, failed, and was counted as invalid (answer 3 instead of 2).
- **Fix:** `line = line.strip()` first, then `if not line: continue`.

---

## 8. File errors and the safe pattern

```python
try:
    open("nope.txt")
except FileNotFoundError as e:
    print("FNF:", e)
# FNF: [Errno 2] No such file or directory: 'nope.txt'
```
| Error | Reason | Fix |
|---|---|---|
| `FileNotFoundError` | wrong path or missing folder | check the path (Project Template, section 2) |
| `PermissionError` | file open in Excel or protected | close the other program |
| `UnicodeDecodeError` | wrong encoding | `encoding="utf-8"` |
| `IsADirectoryError` | you opened a folder | check `Path.is_file()` |

### Complete example: `read_numbers` (fixed version of the assignment)
```python
def read_numbers(path):
    """Return (valid ints, number of invalid lines). Blank lines are ignored."""
    nums, bad = [], 0
    try:
        with open(path, encoding="utf-8") as f:
            for line in f:
                line = line.strip()          # remove "\n" and spaces
                if not line:                 # blank line: skip
                    continue
                try:
                    nums.append(int(line))
                except ValueError:           # specific error, not a bare except
                    bad += 1
    except FileNotFoundError:
        return [], 0                         # missing file: required by the task
    return nums, bad

print(read_numbers("nums.txt"))      # ([10, 20, 30], 2)
print(read_numbers("missing.txt"))   # ([], 0)
```
**Flowchart for each line**
```text
line from file
   |
   v
strip()  -> empty? --yes--> skip (not counted)
   | no
   v
int(line) works?
   | yes                | no (ValueError)
   v                    v
 add to nums        bad += 1
```
- ⚠️ Your version used a bare `except:`; it would also hide typos like a wrong variable name. Use `except ValueError:`.
- ⚠️ The file-missing case must be handled, or the program crashes with `FileNotFoundError`.

---

## 9. CSV files (tables)

### Syntax
```
import csv
csv.writer(f).writerow(list)               csv.reader(f)      -> rows as lists
csv.DictWriter(f, fieldnames=[...])        csv.DictReader(f)  -> rows as dicts
open(..., newline="")                      # always use newline="" with csv
```
```python
import csv

with open("s.csv", "w", newline="", encoding="utf-8") as f:
    w = csv.writer(f)
    w.writerow(["name", "marks"])
    w.writerow(["Ann", 90])
    w.writerow(["Bob", 75])

with open("s.csv", newline="", encoding="utf-8") as f:
    for row in csv.reader(f):
        print(row)
# ['name', 'marks']
# ['Ann', '90']          <- everything is TEXT
# ['Bob', '75']

with open("s.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):             # header row becomes the keys
        print(row["name"], int(row["marks"]) + 1)
# Ann 91
# Bob 76
```
- ⚠️ A file has **no types**: CSV values are always **strings**. Convert with `int()` / `float()` before maths or comparing (`"75" > "100"` is `True` as text!).

### Writing from dicts + a small report
```python
with open("students.csv", "w", newline="", encoding="utf-8") as f:
    f.write("name,marks\nAnn,90\nBob,35\nCy,72\nDev,40\n")

total, passed_rows = 0, []
with open("students.csv", newline="", encoding="utf-8") as f:
    rows = list(csv.DictReader(f))
for row in rows:
    marks = int(row["marks"])
    total += marks
    if marks >= 40:
        passed_rows.append({"name": row["name"], "marks": marks})

print(f"{total / len(rows):.2f}")      # 59.25      (:.2f keeps 2 decimals, e.g. 59.50)
print(len(passed_rows))                # 3

with open("passed.csv", "w", newline="", encoding="utf-8") as f:
    w = csv.DictWriter(f, fieldnames=["name", "marks"])
    w.writeheader()
    w.writerows(passed_rows)
```
- Use `f"{x:.2f}"` for "2 decimals"; `round(59.5, 2)` prints `59.5`.

---

## 10. JSON files (nested data)

### Syntax
```
import json
json.dumps(obj) -> text        json.loads(text) -> obj        (s = string)
json.dump(obj, f) -> file      json.load(f) -> obj
indent=2    # pretty print
```
| Python | JSON |
|---|---|
| `dict` / `list` | object `{}` / array `[]` |
| `str`, `int`, `float` | string, number |
| `True` / `False` / `None` | `true` / `false` / `null` |

```python
import json

data = {"name": "Ann", "skills": ["py", "sql"], "active": True, "x": None}
s = json.dumps(data)
print(s)                         # {"name": "Ann", "skills": ["py", "sql"], "active": true, "x": null}
print(json.loads(s)["skills"])   # ['py', 'sql']

with open("d.json", "w", encoding="utf-8") as f:
    json.dump(data, f, indent=2)
with open("d.json", encoding="utf-8") as f:
    print(json.load(f) == data)  # True
```

### Safe loading (assignment task, correct)
```python
def load_config(path):
    try:
        with open(path, encoding="utf-8") as f:
            return json.load(f)
    except (FileNotFoundError, json.JSONDecodeError):   # the two errors to catch
        return {}

with open("good.json", "w", encoding="utf-8") as f:
    json.dump({"theme": "dark", "retries": 3}, f)
with open("bad.json", "w", encoding="utf-8") as f:
    f.write("{bad json}")

print(load_config("good.json"))      # {'theme': 'dark', 'retries': 3}
print(load_config("missing.json"))   # {}
print(load_config("bad.json"))       # {}
```
- The two caught errors: **`FileNotFoundError`** (missing file) and **`json.JSONDecodeError`** (invalid JSON).
- JSON uses **double quotes only**; sets and your own objects cannot be saved directly.

---

## PART C — Deeper

## 11. Your own `with` (context managers)

> **Story.** `with` calls **setup** on entering and **clean-up** on leaving, even after an error. You can build your own.

### Way 1: class with `__enter__` / `__exit__`
```python
class Timer:
    def __enter__(self):
        print("start")
        return self
    def __exit__(self, exc_type, exc_value, tb):
        print("end", exc_type.__name__ if exc_type else None)
        return False                  # False = do not hide the error

try:
    with Timer():
        print("work")
        int("x")
        print("after")                # never runs: the error leaves the block
except ValueError:
    print("caught")
# start
# work
# end ValueError
# caught
```
**Flowchart**
```text
with Timer():      -> __enter__ runs  ("start")
   body line 1     -> "work"
   body line 2     -> ERROR! the rest of the body is skipped
        |
        v
   __exit__ runs ALWAYS ("end ValueError")  -> returns False -> error continues upward
        |
        v
   except ValueError  -> "caught"
```

### Way 2: generator with `@contextmanager` (shorter)
```python
from contextlib import contextmanager

@contextmanager
def tag(name):
    print("<" + name + ">")
    try:
        yield                          # the with-block runs here
    finally:
        print("</" + name + ">")

with tag("b"):
    print("hi")
# <b>
# hi
# </b>
```

---

## 12. Patterns and "use this when building"

### 12.1 Retry a flaky action (API, network)
```python
def flaky(counter=[0]):               # demo only: fails twice, then works
    counter[0] += 1
    if counter[0] < 3:
        raise ConnectionError("network down")
    return "ok"

for attempt in range(1, 4):
    try:
        print(attempt, flaky())
        break
    except ConnectionError as e:
        print(attempt, "failed:", e)
# 1 failed: network down
# 2 failed: network down
# 3 ok
```

### 12.2 Skip bad items, keep going (loading many files or records)
```python
records = ["5", "x", "7"]
good, errors = [], []
for r in records:
    try:
        good.append(int(r))
    except ValueError as e:
        errors.append(f"{r!r}: {e}")
print(good)       # [5, 7]
print(errors)     # ["'x': invalid literal for int() with base 10: 'x'"]
```

### 12.3 Checklist
- Catch **specific** errors; keep the `try` block **small** (only the risky lines).
- Do not hide errors silently (`except: pass`); at least print or **log** them (Topic 11).
- Always `with open(..., encoding="utf-8")`; strip lines; convert CSV text to numbers.
- Test **each** error case separately.
- **Later use:** FastAPI `raise HTTPException(...)`, loading many documents for RAG, closing database connections.

---

## 🧠 Quick Revision
- `try / except Type / else / finally`; **specific first, general last** (first matching `except` wins; `Exception` is the parent).
- `finally` always runs and finishes **before** a `return` value reaches the caller (`A, B, T`).
- `raise Error("msg")`, `raise New from e`, custom `class X(Exception)`; `assert` = developer check, `raise` = bad input.
- One `try` stops at the first error: test each case in its own `try` (or a loop).
- `with open(path, mode, encoding="utf-8")`: `"r"` read, `"w"` erase and write, `"a"` add at end, `"x"` create only.
- A `"w"` file cannot be read (`UnsupportedOperation`), and it erases the file on open.
- Lines keep `\n`: `.strip()` then `if not line: continue`.
- CSV = text rows (convert types, `newline=""`); JSON = `dump/load` (files), `dumps/loads` (strings); catch `FileNotFoundError` and `JSONDecodeError`.
- Own `with`: `__enter__` / `__exit__` or `@contextmanager`.
- **Next:** 09 Type hints, dataclasses and Pydantic.