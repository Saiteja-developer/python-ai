# 11 — Standard Library: logging, environment variables, datetime, uuid, re

> **Phase 0 · Step 11.** Order (easy → hard): **`sys` basics → environment variables → `.env` → `uuid` → `datetime` → `logging` → `re` (regex).**
> All code was run; outputs in `# comments` are real.
> Install once in your venv: `python -m pip install python-dotenv`. Everything else is **built into Python**.
> You already know `pathlib`, `json`, `csv`, `math`, `collections`, `itertools`.

### How to use the 📺 links
- Watch the **first** link of a section before reading it. Then read the notes and type the examples.
- If a video feels unclear, try the next one. They were picked from titles and descriptions, so skip any that do not match what the section teaches.

---

## 1. `sys`: a quick look

| Code | Meaning |
|---|---|
| `sys.argv` | the words typed after `python` (`argv[0]` is the script name). |
| `sys.exit(code)` | stop the program. `0` = success, anything else = error. |
| `sys.path` | the list of folders Python searches for imports (Topic 05). |
| `sys.platform` | `'win32'`, `'linux'`, `'darwin'`. |
| `sys.version_info` | the Python version, e.g. `(3, 13, ...)`. |

```python
import sys
print(sys.argv)                 # ['script.py', 'a', 'b']   if you ran:  python script.py a b
print(sys.version_info[:2] >= (3, 9))    # True
sys.exit(3)                     # the shell sees exit code 3
```
- You will use `sys.argv` and `sys.exit` in small command-line scripts.

---

## 2. Environment variables (`os.environ`)

### What it is
- **Environment variables** are **settings that live outside your code** (API keys, passwords, mode = dev or prod).
- ⚠️ **Never write secrets inside your code or Git.** Read them from the environment.

> **Story.** The code is a **recipe** you share with everyone. The API key is the **key to your house**. You do not print the key in the recipe. The recipe says: "get the key from the hook by the door" (the environment).

### Syntax
```
import os
os.environ["NAME"]           # value, or KeyError if missing
os.environ.get("NAME")       # value, or None
os.getenv("NAME", "default") # value, or your default
os.environ["NAME"] = "value" # set (only for this program)
```

### Example
```python
import os
print(os.getenv("NOPE"), os.getenv("NOPE", "default"))   # None default
os.environ["MODE"] = "dev"
print(os.environ["MODE"])                                # dev

try:
    os.environ["MISSING"]
except KeyError as e:
    print("KeyError", e)                                 # KeyError 'MISSING'
```
- ⚠️ Values are **always strings**: `os.getenv("PORT")` gives `"8000"`. Convert yourself: `int(os.getenv("PORT", "80"))`.

### Set one in the terminal (PowerShell)
```powershell
$env:API_KEY = "abc123"        # only for this terminal window
python app.py
```

### 📺 Video
- [Manage Environment Variables in Python, the easy way](https://www.youtube.com/watch?v=vU8Toal5b1A)

---

## 3. `.env` files and `python-dotenv`

### What it is
- Typing `$env:...` every time is tiring. A **`.env` file** is a small text file with `NAME=value` lines.
- `load_dotenv()` reads it and puts the values in `os.environ`.

### Steps
**1) Create `.env`** (same folder as your script, no quotes needed):
```text
API_KEY=abc123
DEBUG=true
PORT=8000
```
**2) Read it:**
```python
import os
from dotenv import load_dotenv      # python -m pip install python-dotenv

load_dotenv()                       # reads .env into os.environ
api_key = os.getenv("API_KEY")
debug = os.getenv("DEBUG") == "true"       # "true" is a string, so compare
port = int(os.getenv("PORT", "80"))

print(api_key, debug, port)         # abc123 True 8000
```
**3) Add `.env` to `.gitignore`** (Topic 05) so it is **never** committed:
```text
.env
```
**Flowchart**
```text
.env file (on your computer only)  ->  load_dotenv()  ->  os.environ  ->  os.getenv("API_KEY")
        ^
 listed in .gitignore, so it never reaches GitHub
```
- Good habit: commit a `.env.example` with **fake values** so others know which settings are needed.
- If a real key was pushed to GitHub, treat it as **stolen**: delete it from the provider and make a new one.
- 🎯 **Interview:** how do you keep API keys safe? Environment variables or `.env` (ignored by Git), never in code.

### 📺 Videos
- [Master .env Files with Dotenv, step by step](https://www.youtube.com/watch?v=riptPbTMLVQ)
- [Manage Environment Variables in Python, the easy way](https://www.youtube.com/watch?v=vU8Toal5b1A): this link is also in section 2; it covers both.

---

## 4. `uuid`: unique IDs

### What it is
- A **UUID** is a random 128-bit ID, written as 36 characters. The chance of two being equal is practically zero.
- Use it for order IDs, file names and request IDs, when you do not want to count 1, 2, 3.

### Syntax and example
```python
import uuid

u = uuid.uuid4()                       # random UUID (the one you will use)
print(type(u).__name__, len(str(u)), len(u.hex), str(u).count("-"))
# UUID 36 32 4        e.g.  3f2b8c1e-5d4a-4e1b-9c7a-1a2b3c4d5e6f

print(uuid.uuid4() == uuid.uuid4())             # False  (always different)
print(uuid.UUID(str(u)) == u)                   # True   (text -> UUID back)

a = uuid.uuid5(uuid.NAMESPACE_DNS, "a.com")     # same input -> same UUID
print(a == uuid.uuid5(uuid.NAMESPACE_DNS, "a.com"))   # True
```
- `str(u)` has dashes, `u.hex` has none. Store IDs as **strings** in JSON.
- `uuid4` = random; `uuid5` = made from a name, so the same name gives the same ID.

### 📺 Videos
- [Generate Unique IDs in Python (UUIDs)](https://www.youtube.com/watch?v=2zsxlA0OPrY)
- [UUID explanation and generation](https://www.youtube.com/watch?v=JtTpeaAbFX8)

---

## 5. `datetime`: dates and times

### The 3 main classes
| Class | Holds | Example |
|---|---|---|
| `date` | year, month, day | `2026-12-14` |
| `datetime` | date **and** time | `2026-12-14 09:30:05` |
| `timedelta` | a **length of time** (not a point in time) | `10 days, 2 hours` |

### 5.1 Create and read
```python
from datetime import datetime, date, timedelta, timezone

d = date(2026, 12, 14)
print(d, d.year, d.weekday(), d.strftime("%A"))      # 2026-12-14 2026 0 Monday   (Monday = 0)

t = datetime(2026, 12, 14, 9, 30, 5)
print(t)                                              # 2026-12-14 09:30:05
now = datetime.now()                                  # your computer's time right now
today = date.today()
```

### 5.2 Date to text: `strftime` ("f" = format)
```python
print(t.strftime("%d-%m-%Y %H:%M"))          # 14-12-2026 09:30
print(t.strftime("%b %d, %Y %I:%M %p"))      # Dec 14, 2026 09:30 AM
```
| Code | Meaning | Code | Meaning |
|---|---|---|---|
| `%Y` | 4-digit year (2026) | `%H` | hour 00-23 |
| `%m` | month number (12) | `%I` | hour 01-12 (with `%p` = AM/PM) |
| `%d` | day (14) | `%M` | minute |
| `%b` / `%B` | Dec / December | `%S` | second |
| `%A` | Monday | `%p` | AM or PM |

### 5.3 Text to date: `strptime` ("p" = parse)
> **Story.** `strftime` = **f**ormat for people (date → text). `strptime` = **p**arse text (text → date). You must tell Python the **pattern** of the text.
```python
p = datetime.strptime("25/12/2026 18:45", "%d/%m/%Y %H:%M")
print(p, type(p).__name__)                  # 2026-12-25 18:45:00 datetime

try:
    datetime.strptime("2026-13-45", "%Y-%m-%d")
except ValueError as e:
    print("ValueError", e)                   # time data '2026-13-45' does not match format '%Y-%m-%d'
```
- Useful for CSV dates (file 12). A bad date raises `ValueError`; catch it (Topic 08).

### 5.4 ISO format (the standard, easiest)
```python
print(datetime.fromisoformat("2026-12-14T09:30:00"))   # 2026-12-14 09:30:00
print(t.isoformat())                                    # 2026-12-14T09:30:05
```
- Use ISO text (`2026-12-14T09:30:05`) when saving dates to JSON or a database.

### 5.5 Maths with dates: `timedelta`
```python
print(p - t)                         # 11 days, 9:14:55           (date - date = timedelta)
print((p - t).days)                  # 11
print((p - t).total_seconds())       # 983695.0
print(t + timedelta(days=10, hours=2))     # 2026-12-24 11:30:05
print(d - timedelta(weeks=1))              # 2026-12-07
print(sorted([date(2026, 5, 1), date(2025, 1, 1)]))
# [datetime.date(2025, 1, 1), datetime.date(2026, 5, 1)]    dates compare and sort
```
- You can compare dates with `<` and `>`; you can **add or subtract** a `timedelta`.

### 5.6 Time zones (basic)
- A datetime **without** a time zone is called **naive**. One **with** a time zone is **aware**.
- ⚠️ You cannot compare naive and aware datetimes (it raises `TypeError`).
- **Rule:** for stored or shared times, use UTC: `datetime.now(timezone.utc)`.
```python
u = datetime(2026, 12, 14, 9, 30, tzinfo=timezone.utc)
print(u, u.tzinfo)                           # 2026-12-14 09:30:00+00:00 UTC
print(datetime.now(timezone.utc).tzinfo)     # UTC
```
- For named zones (`Asia/Kolkata`) use `zoneinfo.ZoneInfo`, built into Python 3.9+; learn it when a project needs it.

### 📺 Videos
- [Python datetime module: dates, times, timedeltas, timezones](https://www.youtube.com/watch?v=eirjjyP2qcQ)
- [Python DateTime made super easy for beginners](https://www.youtube.com/watch?v=4zbQHaOco5k)

---

## 6. `logging`: record what your program does

### What it is
- **Logging** = writing messages about what the program is doing, with a **level** (how serious).
- Why not `print`? Logs have **levels**, **timestamps**, can go to a **file**, and you can **turn them down** without deleting lines.
- Your project (file 12) will log bad records to a file.

### The 5 levels (small → big)
| Level | When to use |
|---|---|
| `DEBUG` | detail for you while developing. |
| `INFO` | normal events ("order placed"). |
| `WARNING` | something odd, but it still works. |
| `ERROR` | something failed. |
| `CRITICAL` | the program may not continue. |

- A logger shows messages **at or above** its level. Level `INFO` hides `DEBUG`.

### 6.1 Quick start: `basicConfig`
```python
import logging
logging.basicConfig(level=logging.DEBUG,
                    format="%(levelname)s | %(name)s | %(message)s")
log = logging.getLogger("shop")          # a named logger (use your module name)

log.debug("cart opened")
log.info("order placed")
log.warning("low stock")
log.error("payment failed")
log.info("user %s bought %d items", "Ann", 3)    # use %s placeholders, not f-strings
```
```text
DEBUG | shop | cart opened
INFO | shop | order placed
WARNING | shop | low stock
ERROR | shop | payment failed
INFO | shop | user Ann bought 3 items
```

### 6.2 Log an error with its traceback: `log.exception`
```python
try:
    1 / 0
except ZeroDivisionError:
    log.exception("math problem")        # use inside except: logs the message AND the traceback
```
```text
ERROR | shop | math problem
Traceback (most recent call last):
  File "a.py", line 9, in <module>
    1/0
ZeroDivisionError: division by zero
```
- Use this inside `except` (Topic 08) instead of `print(e)`: you keep the full traceback.

### 6.3 Save to a file
```python
import logging
logging.basicConfig(level=logging.INFO, filename="app.log",
                    format="%(asctime)s | %(levelname)s | %(message)s")
logging.info("started")
```
- `app.log` gets lines like `2026-12-14 09:30:05,123 | INFO | started`.
- ⚠️ `basicConfig` works **only once**, and only if nothing is configured yet. For more control use handlers (next).

### 6.4 The 4 parts (for real projects)
> **Story.** A **logger** is the **person who speaks** ("payment failed"). A **handler** decides **where it goes** (screen or file). A **formatter** decides **how it looks**. A **level** decides **what is worth saying**.
```text
log.info("in both")
      |
      v
  Logger (name "app", level DEBUG)  - passes it on if level is enough
      |
      +--> Handler 1: console  (level INFO)   --Formatter--> screen
      |
      +--> Handler 2: file     (level DEBUG)  --Formatter--> app.log
```
```python
import logging
from logging.handlers import RotatingFileHandler

log = logging.getLogger("app")
log.setLevel(logging.DEBUG)
fmt = logging.Formatter("%(asctime)s | %(levelname)s | %(name)s | %(message)s",
                        datefmt="%H:%M:%S")

con = logging.StreamHandler()                     # to the screen
con.setLevel(logging.INFO)
con.setFormatter(fmt)

fil = RotatingFileHandler("app.log", maxBytes=100000, backupCount=2, encoding="utf-8")
fil.setLevel(logging.DEBUG)                       # to a file; starts a new file at 100 KB
fil.setFormatter(fmt)

log.addHandler(con)
log.addHandler(fil)

log.debug("only in file")          # not on screen (console level is INFO)
log.info("in both")                # 03:55:14 | INFO | app | in both    (on the screen too)
```
- Typical setup: **console = INFO**, **file = DEBUG**.
- `RotatingFileHandler` keeps the log file from growing forever.

### Common format codes
`%(asctime)s` time · `%(levelname)s` level · `%(name)s` logger name · `%(message)s` text · `%(lineno)d` line number · `%(funcName)s` function.

### Good habits
- One logger per file: `log = logging.getLogger(__name__)`.
- **Libraries** only create loggers. The **main script** sets up handlers once.
- Never log **passwords or API keys**.
- 🎯 **Interview:** `print` vs logging? Logging has levels, timestamps and handlers (files), and can be switched on and off by configuration.

### 📺 Videos
- [How to Use Python Logging: beginner's guide](https://www.youtube.com/watch?v=xVzi7O9Gn8E)
- [Python logging basics: files, levels, formatting](https://www.youtube.com/watch?v=-ARI4Cz-awo)
- [Python logging: loggers, handlers, formatters](https://www.youtube.com/watch?v=b4Ms4wxJuPg): for 6.4.

---

## 7. `re`: regular expressions (patterns in text)

### What it is
- A **regex** is a **pattern** that describes text: "5 digits, a dash, 5 digits".
- Use it to **find, check or replace** text that follows a pattern (phones, emails, IDs).
- Java comparison: same idea as `java.util.regex` (`Pattern`, `Matcher`).
- Always write patterns as **raw strings**: `r"\d+"`. The `r` stops Python from changing the `\`.

### 7.1 Pattern symbols (learn these first)
| Symbol | Meaning |
|---|---|
| `\d` | one digit. `\D` = not a digit |
| `\w` | one letter, digit or `_`. `\W` = not that |
| `\s` | one space, tab or newline |
| `.` | any one character (except a new line) |
| `[abc]` | one of a, b or c. `[a-z]` = a to z. `[^0-9]` = anything but a digit |
| `^` / `$` | start / end of the text |
| `*` | 0 or more of the thing before |
| `+` | 1 or more |
| `?` | 0 or 1 |
| `{5}` / `{2,4}` | exactly 5 / between 2 and 4 |
| `( )` | a **group** (a part you can pull out) |
| <code>a&#124;b</code> | a **or** b |

### 7.2 The main functions
| Function | Does | Returns |
|---|---|---|
| `re.search(p, text)` | find the **first** match anywhere | match object or `None` |
| `re.match(p, text)` | match only at the **start** | match object or `None` |
| `re.fullmatch(p, text)` | the **whole** text must match | match object or `None` |
| `re.findall(p, text)` | find **all** matches | list of strings |
| `re.sub(p, new, text)` | replace matches | new string |
| `re.split(p, text)` | split at the matches | list |
| `re.compile(p)` | prepare a pattern to reuse | pattern object |

```python
import re
text = "Call Ann at 98765-43210 or Bob at 91234-56789. Mail: ann@x.com"

print(re.search(r"\d{5}-\d{5}", text).group())     # 98765-43210
print(re.findall(r"\d{5}-\d{5}", text))            # ['98765-43210', '91234-56789']
print(re.match(r"Call", text) is not None)         # True   (text starts with "Call")
print(re.match(r"Ann", text))                      # None   (text does not START with Ann)
print(re.sub(r"\d", "#", "a1b22"))                 # a#b##
print(re.split(r"[,;]\s*", "a, b;c"))              # ['a', 'b', 'c']
```
- ⚠️ `search` and `match` return **`None`** when nothing is found. Check it before `.group()`, or you get `AttributeError`:
```python
m = re.search(r"\d+", "none")
print(m)                      # None
if m:
    print(m.group())
```

### 7.3 Validate a whole value: `fullmatch`
```python
print(re.fullmatch(r"\d{10}", "9876543210") is not None)   # True
print(re.fullmatch(r"\d{10}", "98765") is not None)        # False
```

### 7.4 Groups: pull out parts
> **Story.** Put `( )` around the parts you want, like highlighting parts of a sentence. `group(0)` is the whole match, `group(1)` the first highlight, and so on.
```python
m = re.search(r"(\w+)@(\w+)\.com", text)
print(m.group(0), m.group(1), m.group(2), m.groups())
# ann@x.com ann x ('ann', 'x')

m = re.search(r"(?P<user>\w+)@(?P<dom>\w+)\.com", text)     # named groups
print(m["user"], m.groupdict())                              # ann {'user': 'ann', 'dom': 'x'}
```

### 7.5 Reuse and options
```python
pat = re.compile(r"[A-Z][a-z]+")           # compile once, reuse (good in loops)
print(pat.findall("Ann and Bob"))          # ['Ann', 'Bob']

print(re.search("ann", "Ann", re.IGNORECASE) is not None)   # True   (ignore upper/lower case)
```

### 7.6 Greedy vs lazy (a common trap)
```python
print(re.findall(r"a.*b",  "aXbaYb"))      # ['aXbaYb']        greedy: takes as MUCH as possible
print(re.findall(r"a.*?b", "aXbaYb"))      # ['aXb', 'aYb']    lazy (?): takes as LITTLE as possible
```

### Habits
- Start simple. Test patterns on a small sample before using them.
- `re.search` to find, `re.fullmatch` to validate, `findall` to collect.
- For emails or strict formats, a short regex is only a **first check**. Libraries (Pydantic `EmailStr`) check better.
- If a regex gets long and unreadable, use normal string methods (`split`, `startswith`, `in`), which you already know.
- 🎯 **Interview:** `re.match` vs `re.search`? `match` checks only the **start** of the text, `search` looks **anywhere**.

### 📺 Videos
- [Python re module: write and match regular expressions](https://www.youtube.com/watch?v=K8L6KVGG-7o)
- [Python re: search, findall, match and groups (Beginner Lesson #26)](https://www.youtube.com/watch?v=3K1NVJFA678)
- [Regex tutorial for beginners](https://www.youtube.com/watch?v=2CgWJsWd7l4)

---

## 8. How these fit in file 12 (Transaction Data Processor)
```text
.env            -> input/output folders, log level            (os.getenv, load_dotenv)
CSV / JSON in   -> parse dates with strptime/fromisoformat    (datetime)
each record     -> give it an ID                              (uuid4)
bad record      -> log.error(...) to a file, keep going       (logging + Topic 08)
phone/ID check  -> re.fullmatch                               (re)
export          -> ISO date text in JSON                      (isoformat)
tests           -> pytest                                     (Topic 10)
```

---

## 🧠 Quick Revision
- **`sys`:** `argv`, `exit(code)`, `path`, `platform`, `version_info`.
- **Environment variables:** `os.getenv("X", default)`; values are **strings**; secrets never go in code. **`.env`** + `load_dotenv()`; put `.env` in `.gitignore`.
- **`uuid4()`**: random unique ID; `str(u)` gives the text form.
- **datetime:** `date`, `datetime`, `timedelta`. `strftime` (date → text), `strptime` (text → date), `isoformat`/`fromisoformat`, `date - date = timedelta`. Use UTC for stored times; do not mix naive and aware.
- **logging:** levels DEBUG < INFO < WARNING < ERROR < CRITICAL; `getLogger(__name__)`; `log.exception` inside `except`; handlers (console + file) and a formatter; `%s` placeholders; never log secrets.
- **re:** raw strings `r"..."`; `search` (anywhere), `match` (start), `fullmatch` (whole), `findall`, `sub`, `split`; `( )` groups; `None` check; `*?` lazy.
- **Next:** 12 Project: Transaction Data Processor.
