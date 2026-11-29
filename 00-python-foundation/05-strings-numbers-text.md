# 05 — Strings, Numbers, Text and Control Flow

> Phase 0 · Python foundation. Almost every AI project starts with **text**: clean it, group it, split it, put it into a prompt. This file is that toolbox, plus the `if` / loop logic that glues programs together.
> Running example: **short messages**. Each section: Definition → Important points → Syntax → Examples (output in comments).
> `🎯 Interview:` = remember for interviews. `⚠️ Common confusion:` = where I got stuck.

---

## 1. Core types, conversion and truthiness

### 1.1 Definition
| Type | Example | What it is |
|---|---|---|
| `int` | `42` | A whole number of any size. |
| `float` | `3.14` | A decimal number (small precision errors, section 2.2). |
| `str` | `"hello"` | Text. |
| `bool` | `True`, `False` | A yes/no value. A kind of `int` (`True == 1`). |
| `NoneType` | `None` | "No value". Only one `None` exists. |

### 1.2 Syntax and examples
`type(value)`, `isinstance(value, type)`, `int(value)`, `float(value)`, `str(value)`, `bool(value)`
```python
type(42), type(3.14), type("hi"), type(True), type(None)    # int, float, str, bool, NoneType
1_000_000      # 1000000   underscores only help reading
10 ** 30       # int has no size limit
True + True    # 2
isinstance(3, int)             # True
isinstance("3", int)           # False    "3" is text
isinstance(3.0, (int, float))  # True     a tuple means "any of these types"

int("5")            # 5          float("2.5")  # 2.5          str(42)  # '42'
int(3.9)            # 3          cuts the decimal part, does NOT round
int("3.9")          # ValueError  (go through float: int(float("3.9")) -> 3)
float("3")          # 3.0
str(3) + "1"        # '31'       str(3) is text, so + joins text
```
**Text from files and APIs is always `str`.** Convert it before maths.

### 1.3 Truthiness
In an `if`, every value counts as true or false. `bool(x)` **always returns `True` or `False`**, never the value itself.
**Falsy:** `0`, `0.0`, `""`, `[]`, `{}`, `set()`, `None`, `False`. **Everything else is truthy.**
```python
bool(0), bool(""), bool([]), bool(None)    # all False
bool("0")    # True   non-empty text, even though it says 0
bool([0])    # True   a list with one item is not empty
bool(" ")    # True   one space is still a character

text = ""
if not text:
    print("empty")      # empty
```
⚠️ **Common confusion:** `bool(None)` is `False`. I answered `none`, thinking `bool` gives the value back. It gives only `True`/`False`.
⚠️ Many bugs come from **`"0"` and `[0]` being truthy**. Use `== 0` or `len(x) == 0` when you mean that.

---

## 2. Numbers

### 2.1 Operators
| Operator | Meaning | Example |
|---|---|---|
| `/` | Division. **Always gives a float.** | `10 / 2` gives `5.0` |
| `//` | Floor division: rounds **down**. | `7 // 2` gives `3` |
| `%` | Remainder. | `7 % 3` gives `1` |
| `**` | Power. | `2 ** 10` gives `1024` |

Syntax: `a + b`, `a - b`, `a * b`, `a / b`, `a // b`, `a % b`, `a ** b`, `a += 1`
```python
10 / 2      # 5.0      float, even though whole        7 / 2    # 3.5
10 // 2     # 5        int                             7 // 2   # 3
-7 // 2     # -4       "down" = toward minus infinity, not toward zero
10 % 2      # 0        remainder 0 means even
abs(-5)         # 5       max(3, 9, 4)   # 9        min(3, 9, 4)   # 3
divmod(17, 5)   # (3, 2)  quotient and remainder together
import math
math.floor(2.7), math.ceil(2.1), math.sqrt(16)    # (2, 3, 4.0)
```
⚠️ **Common confusion:** `type(10 / 2)` is `float`. **`/` always returns a float.** I answered `int`. Use `//` for a whole number (e.g. how many boxes fit).

### 2.2 ⚠️ Float precision (a classic bug)
Decimals are stored in binary, so many cannot be exact.
```python
0.1 + 0.2            # 0.30000000000000004
0.1 + 0.2 == 0.3     # False
import math
math.isclose(0.1 + 0.2, 0.3)    # True    compare floats like this, never with ==
round(0.1 + 0.2, 2)             # 0.3     or round when printing

from decimal import Decimal
Decimal("0.1") + Decimal("0.2")   # Decimal('0.3')     for MONEY, build from a STRING
Decimal(0.1)                      # Decimal('0.1000000000000000055511...')  a float copies its error
```
🎯 **Interview:** **never compare floats with `==`**; use `math.isclose`. Use `Decimal` for money. In AI work this appears when comparing scores or thresholds.

### 2.3 ⚠️ `round()` uses banker's rounding
Syntax: `round(number)`, `round(number, ndigits)`. A `.5` goes to the nearest **even** number.
```python
round(2.5)          # 2     2 is even          round(3.5)   # 4     4 is even
round(0.5)          # 0                        round(1.5)   # 2
round(3.14159, 2)   # 3.14  second argument = decimal places
round(1234, -2)     # 1200  negative = hundreds
```
I answered `round(3.5)` as `3`. The rule is "go to even", not "go down".

---

## 3. Strings: the basics

### 3.1 Definition
A **string** is an **immutable** sequence of characters (Topic 01). Index and slice it like a list (Topic 02), but you cannot change it in place.

### 3.2 Indexing, slicing, length
Syntax: `s[index]`, `s[start:stop:step]`, `len(s)`. `0` is first, `-1` last.
```python
s = "Hello, World"
s[0], s[-1], s[0:5], s[::-1], len(s)    # ('H', 'd', 'Hello', 'dlroW ,olleH', 12)
```

### 3.3 ⚠️ Strings are immutable: methods return a NEW string
The most important rule in strings.
```python
t = "hello"
t.upper()        # makes a NEW string 'HELLO'... and nothing keeps it
print(t)         # hello      t did not change
t = t.upper()    # the fix: point the name t at the new string
t[0] = "J"       # TypeError: 'str' object does not support item assignment
```
I printed `hello` and said "it was not updated": `upper()` built a new string and I threw it away. **Rule: a string method returns a new string. Catch it with `=`.**

### 3.4 Joining with `+` and `*`
```python
"ab" + "cd"    # 'abcd'          "ab" * 3    # 'ababab'          "-" * 10   # '----------'
```
`+=` in a loop builds a new string every time. For many pieces use `"".join(parts)` (4.3).

---

## 4. String methods

### 4.1 Cleaning and case
Syntax: `s.strip()`, `lstrip()`, `rstrip()`, `strip(chars)`, `lower()`, `upper()`, `title()`, `capitalize()`, `swapcase()`
```python
"  hi ".strip()          # 'hi'      both ends     lstrip() -> 'hi '    rstrip() -> '  hi'
"xxhixx".strip("x")      # 'hi'      strip chosen characters
"Hello".lower()          # 'hello'   lowercase before comparing text
"hello world".title()    # 'Hello World'       capitalize() -> 'Hello world' (first letter only)
"Hello".swapcase()       # 'hELLO'
```

### 4.2 `replace`
Syntax: `s.replace(old, new)`, `s.replace(old, new, count)`
```python
"a!b!".replace("!", "")        # 'ab'       remove by replacing with nothing
"a-a-a".replace("a", "x", 2)   # 'x-x-a'    only the first 2
```

### 4.3 `split` and `join` (very important)
`split` cuts a string into a **list**. `join` glues a list into a **string**.
Syntax: `s.split()`, `s.split(sep)`, `s.split(sep, maxsplit)`, `s.splitlines()`, `"glue".join(list_of_strings)`
```python
"a,b,c".split(",")        # ['a', 'b', 'c']        "a,b,c".split(",", 1)   # ['a', 'b,c']
"a  b   c".split()        # ['a', 'b', 'c']   NO argument: any whitespace, no empty pieces
"a  b   c".split(" ")     # ['a', '', 'b', '', '', 'c']   with " ": empty pieces appear
"a\nb\nc".splitlines()    # ['a', 'b', 'c']
"-".join(["a", "b", "c"])       # 'a-b-c'      the glue goes in FRONT of .join
" ".join("too    many   spaces".split())   # 'too many spaces'   the famous whitespace cleaner
```
🎯 **Interview:** `join` is the fast way to build one string from many pieces. Do not add strings in a loop with `+`.

### 4.4 Searching: `in`, `find`, `index`, `count`, `startswith`, `endswith`
Syntax: `sub in s`, `s.find(sub)`, `s.index(sub)`, `s.count(sub)`, `s.startswith(prefix)`, `s.endswith(suffix)`
```python
"ref" in "refund"       # True          "z" not in "refund"     # True
"hello".find("l")       # 2     position of the first match
"hello".find("h")       # 0     found at position 0
"hello".find("z")       # -1    find gives -1 when missing
"hello".index("z")      # ValueError: substring not found   (index raises instead)
"banana".count("a")     # 3
"refund.pdf".startswith("ref"), "refund.pdf".endswith(".pdf")    # (True, True)
```
⚠️ **Confusion 1: `find` returns a number, not True/False.** I answered `false` for `"hello".find("z")`; it is `-1`. `-1` is truthy and `0` is falsy, so `if s.find("h"):` is **False when found** and `if s.find("z"):` is **True when missing**. To ask "is it inside?" use `in`.

⚠️ **Confusion 2: the direction of `in`.** `A in B` asks "is **A inside B**?". The thing you look for goes on the **left**.
```python
"refund" in "refund not received"      # True
"refund not received" in "refund"      # False   (backwards)
"" in "refund"                         # True    the empty string is inside EVERY string
```
In my assignment I wrote `text in "apple"` (backwards): real messages gave `False` (became `"other"`), and **empty** messages gave `True` (became `"fruit"`).

⚠️ **Confusion 3: `==` vs `in`.** `text == "refund"` = the **whole text is exactly** `"refund"`; a sentence never matches. `"refund" in text` = the word appears somewhere. Lowercase first (`"Refund"` is not `"refund"`).

### 4.5 Checking and padding
Syntax: `s.isdigit()`, `isalpha()`, `isalnum()`, `isspace()` (True/False); `s.zfill(width)`, `s.center(width, ch)`, `s.ljust(width, ch)`, `s.rjust(width, ch)`
```python
"123".isdigit()    # True       "abc".isalpha()   # True      "ab1".isalnum()   # True      "   ".isspace()   # True
"5".zfill(3)           # '005'          "ab".center(6, "*")   # '**ab**'
"ab".ljust(5, ".")     # 'ab...'        "ab".rjust(5)         # '   ab'
```

### 4.6 Chain them: the cleaning pipeline
```python
raw = "  Order #4412: REFUND not received!!  "
step1 = raw.strip()                 # 'Order #4412: REFUND not received!!'
step2 = step1.lower()               # 'order #4412: refund not received!!'
step3 = step2.replace("!", "")      # 'order #4412: refund not received'
words = step3.split()               # ['order', '#4412:', 'refund', 'not', 'received']
"-".join(words)                     # 'order-#4412:-refund-not-received'
```
Save each step in its own variable while learning; chain later: `raw.strip().lower().replace("!", "")`. **Order matters:** remove unwanted characters first, then collapse spaces with `" ".join(text.split())`.

---

## 5. f-strings and formatting

### 5.1 Definition and syntax
An **f-string** puts values inside text: start with `f`, write expressions in `{}`.
Syntax: `f"text {expression} text"`, and `f"{value:spec}"` where `spec = [align][width][,][.precision][type]`
- align: `<` left, `>` right, `^` centre. width: minimum characters (`0` in front pads with zeros).
- `,` thousands separator. `.2` two digits after the point. type: `f` decimals, `d` integer, `%` percent, `b` binary, `x` hex.
```python
name = "Ann"
f"Hi {name}", f"{2 + 3}", f"{name.upper()}"     # ('Hi Ann', '5', 'ANN')   any expression works
price = 1234567.891
f"{price:,.2f}"     # '1,234,567.89'          f"{3.14159:.2f}"   # '3.14'
f"{0.8567:.1%}"     # '85.7%'                 f"{42:05d}"        # '00042'
f"{'Ann':>8}|"      # '     Ann|'             f"{'Ann':<8}|"     # 'Ann     |'     f"{'Ann':^8}|"   # '  Ann   |'
f"{255:b}", f"{255:x}"    # ('11111111', 'ff')
n = 42
f"{n=}"             # 'n=42'    shows name and value (debugging)
f"{name!r}"         # "'Ann'"   !r shows the quotes
"{} is {}".format("Ann", 20)    # old style, 'Ann is 20'. Use f-strings in new code.
```

### 5.2 ⚠️ Common confusion: building a prompt (a text template with holes)
Three steps: (1) variables for the changing parts, (2) fixed text in a triple-quoted f-string with `{variable}` where they go, (3) print it. **Without the `f`, the braces print literally.**
```python
policy = "Items can be returned within 30 days."
question = "Can I return my shoes after 2 weeks?"

prompt = f"""You are a support assistant. Use only the policy below.

Policy:
{policy}

Customer question: {question}
Answer:"""
print(prompt)
```
Later, `policy` will be text **found by a search** and `question` what the user typed. The code is identical.

### 5.3 Raw strings, escapes, triple quotes
`\n` new line, `\t` tab, `\\` one backslash, `\"` a quote. A **raw string** `r"..."` keeps backslashes as typed.
```python
len("\n")                # 1      one new-line character
len(r"\n")              # 2      a backslash and an n
print(r"C:\new\table")  # C:\new\table     use r"" for Windows paths and regex
```

---

## 6. Unicode: `str` vs `bytes`

### 6.1 Definition and syntax
`str` is **text** (characters). `bytes` is **raw data** (numbers 0 to 255) used by files and networks. **Encode** = text → bytes. **Decode** = bytes → text. Use **UTF-8** almost always.
Syntax: `text.encode("utf-8")`, `raw.decode("utf-8")`, `text.encode("ascii", errors="replace")`, `ord(char)`, `chr(number)`
```python
t = "café"
len(t)                       # 4       characters
b = t.encode("utf-8")        # b'caf\xc3\xa9'
len(b)                       # 5       bytes
b.decode("utf-8")            # 'café'
t.encode("ascii")                       # UnicodeEncodeError   ascii cannot hold é
t.encode("ascii", errors="replace")     # b'caf?'          errors="ignore" -> b'caf'
"café".encode("utf-8").decode("latin-1")    # 'cafÃ©'   wrong decoding = garbled text (mojibake)
ord("A"), chr(97), ord("é")  # (65, 'a', 233)
```
⚠️ **Common confusion: why 4 characters but 5 bytes?** `len(text)` counts **characters**; `len(text.encode())` counts **bytes**. Plain English letters take 1 byte; `é` takes 2 (`\xc3\xa9`); so `1+1+1+2 = 5`. An emoji is 1 character and 4 bytes (`len("😀".encode("utf-8"))` is `4`). File sizes and API limits count **bytes**; token limits count **tokens**. Do not assume `len(text)` equals either.

### 6.2 Same-looking text can be different (normalization)
`é` can be one character, or `e` plus a separate accent. They look the same but compare as different:
```python
import unicodedata
a = "caf\u00e9"                 # é as one character
b = "cafe\u0301"                # e + combining accent
a == b                          # False     looks identical, is not equal
len(a), len(b)                  # (4, 5)
unicodedata.normalize("NFC", a) == unicodedata.normalize("NFC", b)   # True
```
Normalize text before comparing or embedding it. Garbled text like `Ã©` means "decoded with the wrong encoding". Always open files with `encoding="utf-8"` (Topic 08). A wrong encoding silently damages text before it becomes embeddings.

---

## 7. Control flow

### 7.1 `if` / `elif` / `else`
```
if condition1:
    ...
elif condition2:
    ...
else:
    ...
value = a if condition else b       # one-line version (ternary)
```
Python checks top to bottom and runs only the **first** true branch.
```python
for score in (0.95, 0.8, 0.3):
    if score > 0.9:
        label = "strong"
    elif score > 0.7:
        label = "ok"
    else:
        label = "weak"
    print(score, label)         # 0.95 strong / 0.8 ok / 0.3 weak
```

### 7.2 Loops: `for`, `range`, `while`, `break`, `continue`
```
for item in iterable:         range(stop)   range(start, stop)   range(start, stop, step)   # stop NOT included
while condition:
break       # leave the loop now          continue    # skip to the next item
```
```python
for i in range(2, 10, 3):
    print(i, end=" ")             # 2 5 8
a = 0
while a < 3:
    a += 1                        # change something inside, or it never stops
for x in [1, 2, 3, 4]:
    if x == 3:
        break                     # stop the whole loop
    print("x", x)                 # x 1 / x 2
for x in range(1, 11):
    if x % 3 == 0:
        continue                  # skip numbers divisible by 3
    print(x, end=" ")             # 1 2 4 5 7 8 10
```

### 7.3 ⚠️ `for ... else`: the "search" pattern
The `else` runs **only if the loop finished without `break`**.
```
for item in iterable:
    if found_it:
        ...
        break
else:
    ...          # runs only when nothing was found
```
```python
for i in [1, 3, 5]:
    if i % 2 == 0:
        print("found", i)
        break
else:
    print("none found")        # none found   (with [1, 3, 6]: "found 6" and the else does not run)
```
⚠️ **Common confusion: indentation decides who owns the `else`.** I lined it up with the `if`, so it ran on **every** odd item:
```python
for x in [1, 3, 5]:
    if x % 2 == 0:
        print("found")
        break
    else:                       # belongs to the IF: "this item is not even"
        print("not found")      # printed 3 times, and no "none found" ever
```
Under `if` = "this item failed". Lined up with **`for`** = "the whole search failed".

### 7.4 Short-circuit `or` / `and`
`a or b` gives `a` if `a` is truthy, else `b`. `a and b` gives `a` if `a` is falsy, else `b`. They return one of the **values**.
```python
"" or "default"        # 'default'        "hi" or "default"   # 'hi'        0 or "default"   # 'default'
"" and "x"             # ''               "a" and "b"         # 'b'
```
⚠️ `name or "guest"` also replaces `0` and `""`. If `0` is valid, write `x if x is not None else default`.

### 7.5 Chained comparison and walrus
Syntax: `low < x < high`, `if (name := expression) > value:`
```python
0 < 0.5 < 1               # True     same as 0 < 0.5 and 0.5 < 1
if (n := len("hello world")) > 10:     # := assigns and tests in one line
    print("long", n)                    # long 11
```

### 7.6 `match` (Python 3.10+)
```
match value:
    case pattern1:
        ...
    case pattern2 | pattern3:     # | means "or"
        ...
    case _:                       # default
        ...
```
```python
for cmd in ["refund", "hello"]:
    match cmd:
        case "refund":
            print("go billing")      # go billing
        case "login" | "password":
            print("go login")
        case _:
            print("other")           # other
```
`match` compares the **whole value** (like `==`), not "contains". To search inside a sentence, use `in`.

---

## 8. Worked example: the message cleaner (assignment)
Task: clean each message, **skip empty ones**, group each, print a numbered line, count per group, print percentages.
```python
def clean_text(raw):
    text = raw.strip().lower()
    text = text.replace("!", "").replace("?", "")
    return " ".join(text.split())

def classify(text):
    if "apple" in text or "mango" in text:        # the word goes on the LEFT of in
        return "fruit"
    elif "red" in text or "blue" in text:
        return "color"
    else:
        return "other"

messages = ["  I like APPLE pie!!  ", "The sky is BLUE   ", "", "   ", "Red and green apple???", "Hello there"]

skipped = 0
kept = 0
counts = {}
cleaned_messages = []

for raw in messages:
    cleaned = clean_text(raw)
    if not cleaned:                       # empty text is falsy: skip it
        skipped += 1
        continue
    kept += 1                             # number only the messages we keep
    group = classify(cleaned)
    counts[group] = counts.get(group, 0) + 1      # dict counter
    cleaned_messages.append((group, cleaned))
    print(f"{kept:02d} | {group:<6} | {cleaned}")

print("skipped", skipped)
for group, count in counts.items():
    print(f"{group}: {count} ({count / kept:.0%})")

for group, cleaned in cleaned_messages:         # for-else search
    if group == "color":
        print("first color message:", cleaned)
        break
else:
    print("no color message")
```
**Output:**
```
01 | fruit  | i like apple pie
02 | color  | the sky is blue
03 | fruit  | red and green apple
04 | other  | hello there
skipped 2
fruit: 2 (50%)
color: 1 (25%)
other: 1 (25%)
first color message: the sky is blue
```
**Mistakes in my first attempt**
1. **`text in "apple"` (backwards)** (4.4): real messages became `"other"`, empty ones became `"fruit"`. **Write `"apple" in text`.**
2. **Counting `"other"` as skipped.** Skip only **empty** messages (`if not cleaned:`). `"other"` is a real group.
3. **Variable named `str`.** It hides the built-in (shadowing, Topic 04): after `str = "fruit"`, `str(5)` gives `TypeError: 'str' object is not callable`. **Never name a variable `str`, `list`, `dict`, `type`, `max`, `sum`, `id`.** Use `group`.
4. **Numbering every message**, including skipped ones. Number only the **kept** ones. Name variables by what they hold.
5. **Separate counters** (`fruit_count`...) need a new variable and `elif` per group. **One dict** (`counts[group] = counts.get(group, 0) + 1`) handles any group.
6. **No alignment or percentage.** `{group:<6}` aligns; `{count / kept:.0%}` gives a percentage.

Already right: `clean_text`, the `{kept:02d}` format and the `if / elif` structure.

---

## 9. Patterns to remember
- **Cleaning pipeline:** `strip` → `lower` → remove characters → `" ".join(text.split())`. **Skip empty:** `if not cleaned: continue`.
- **Count with a dict:** `counts[key] = counts.get(key, 0) + 1` (or `Counter`, Topic 02). **Search:** `for` + `break` + `else`.
- **Default:** `value = given or "default"` (careful with `0`). **Normalize first:** `unicodedata.normalize("NFC", text)`, then lowercase.
- **Prompt template:** triple-quoted f-string with `{context}` and `{question}`.

**Rules table** (same classifier, data instead of repeated `elif`):
```python
RULES = [
    ("fruit", ["apple", "mango"]),
    ("color", ["red", "blue"]),
]

def classify(text):
    for group, words in RULES:
        if any(w in text for w in words):      # is at least one word inside?
            return group
    return "other"

classify("the sky is blue")    # 'color'
classify("hello")              # 'other'
```
**To add a group, add one line to `RULES`.**

**Structure of a text function:** 1. clean (strip, lower, remove, collapse) → 2. check (`if not cleaned: skip`) → 3. decide (classify with `in`) → 4. report (f-string line, counts in a dict).

---

## 10. Use this when building (project guide)
- **Clean text before any AI step:** normalize Unicode, strip, collapse whitespace, drop empty pieces.
- **Prompts:** a triple-quoted f-string with the found text and the question. **`print(prompt)` before sending.**
- **Sizes:** characters, bytes and tokens are **three different counts**. API limits use tokens.
- **Scores:** compare floats with `math.isclose` or `>=`/`<=`, never `==`. Log with `f"{score:.3f}"`. **Money:** `Decimal("...")`.
- **Rules:** keyword rules (`in`) are a good first sorter and a baseline to beat later. **Files:** `open(path, encoding="utf-8")`.

**Checklist:** stored the result of each string method? Search word on the **left** of `in`? Lowercased before comparing? Handled empty text? `else` lined up with the `for` or the `if` I meant? Avoided names like `str`, `list`, `max`?

---

## 🧠 Quick Revision
- `int`, `float`, `str`, `bool`, `None`. `int("3.9")` fails; `int(3.9)` cuts to 3.
- **Falsy:** `0`, `0.0`, `""`, `[]`, `{}`, `set()`, `None`, `False`. `"0"` and `[0]` are truthy. **`bool(...)` gives only `True`/`False`.**
- **`/` always gives a float.** `//` rounds down (`-7 // 2` is `-4`). **Floats are inexact:** `math.isclose`; `Decimal("...")` for money. `round(2.5)` is 2, `round(3.5)` is 4 (**ties go to even**).
- **Strings are immutable:** methods return a new string, so `s = s.strip()`.
- `split()` (no argument) splits on any whitespace; `"-".join(list)` glues; `" ".join(s.split())` collapses spaces.
- **`find` gives a position or `-1`.** For "is it inside?" use `"word" in text`, word on the **left**. `""` is inside every string. **`==` = exactly equal, `in` = contained.**
- f-string: `f"{value:,.2f}"`, `f"{x:.1%}"`, `f"{n:05d}"`, `f"{s:<8}"`, `f"{n=}"`. **No `f` means no replacement.** `r"..."` for Windows paths and regex.
- `str` = text, `bytes` = raw. `encode`/`decode` with `"utf-8"`. Characters, bytes, tokens differ. Normalize with `unicodedata.normalize("NFC", text)`.
- `if / elif / else` runs the first true branch. `range(start, stop, step)` (stop excluded). **`for ... else`: `else` lined up with `for` runs only if there was no `break`.**
- `a or b` returns the first truthy value. `match` compares whole values; use `in` to search inside text.
- **Never name a variable `str`, `list`, `dict`, `max`, `sum`, `type`, `id`.** Rules table + `any(...)` replaces long `elif` chains.