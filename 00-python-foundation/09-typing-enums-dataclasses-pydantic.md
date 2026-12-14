# 09 — Type Hints, Enums, Dataclasses, Pydantic

> **Phase 0 · Step 9.** Order (easy → hard): **type hints → enums → dataclasses → generics → Pydantic.**
> Each concept: **What it is → Syntax → Example → Remember → 📺 videos.**
> Before you start: `python -m pip install pydantic mypy`. Output is in `# comments`.

### How to use the 📺 links
- Watch the **first** link of a section **before** reading it, to see the idea once. Then read the notes and type the examples.
- If a video feels unclear, try the next one. I picked them from their titles and descriptions; skip any that does not match what the section teaches.
- Older videos still work: the basic ideas did not change. Use `list[int]` and `X | None` (the new style) when you write code.

---

## PART A: Type hints

## 1. What a type hint is

### What it is
- A **type hint** is a **label** that says what type a value should be.
- ⚠️ Python **does not enforce** it. Labels are for **you, your editor and tools** (mypy, VS Code, FastAPI, Pydantic).
- Java comparison: Java **checks** types before running; Python only **labels**.

> **Story.** A hint is a **label on a box** ("numbers inside"). Nobody stops you from putting text in. But anyone reading the label (you, your editor, a checking tool) can **warn you** before the program runs.

### Syntax
```
variable: type = value
def function(param: type, param2: type = default) -> return_type:
```

### Example
```python
def add(a: int, b: int) -> int:
    return a + b

print(add(2, 3))          # 5
print(add("x", "y"))      # xy      <- not stopped: hints are only labels
print(add.__annotations__)
# {'a': <class 'int'>, 'b': <class 'int'>, 'return': <class 'int'>}

name: str = "Ann"
age: int = 20

def greet(n: str) -> None:        # None = returns nothing
    print("Hi", n)
```

### 📺 Videos
- [Type Hints explained: functions, lists, dict, Optional](https://www.youtube.com/watch?v=fndH4xtVKhc): the simplest start.
- [How to use Python Type Hints](https://www.youtube.com/watch?v=8UkXiV_7G0U): written for people who come from strongly typed languages (like your Java background).

---

## 2. Hints for collections

| Hint | Meaning |
|---|---|
| `list[int]` | list of ints |
| `dict[str, int]` | keys are str, values are int |
| `set[str]` | set of strings |
| `tuple[int, str]` | exactly 2 items: an int, then a str |
| `tuple[int, ...]` | any number of ints |

```python
scores: list[int] = [90, 80]
ages: dict[str, int] = {"Ann": 20}
point: tuple[int, int] = (3, 4)
nums: tuple[int, ...] = (1, 2, 3, 4)
tags: set[str] = {"a", "b"}

def avg(values: list[float]) -> float:
    return sum(values) / len(values)

print(avg([1.0, 2.0, 4.5]))    # 2.5
```
- Old style (`from typing import List, Dict`) still appears in old code. Write the lowercase version (Python 3.9+).

---

## 3. "Maybe None" and "one of these": `|`

### What it is
- `str | None` = "a string **or nothing**". `int | str` = "an int **or** a str".
- Old names: `Optional[int]` is `int | None`, `Union[int, str]` is `int | str`.

> **Story.** The tool sees `str | None` and says: "this might be `None`, **check before you use it**". That one rule prevents the common crash `'NoneType' object has no attribute ...`.

```python
def find_user(uid: int) -> str | None:
    users = {1: "Ann"}
    return users.get(uid)

r = find_user(2)
if r is not None:              # check first (this is called "narrowing")
    print(r.upper())
else:
    print("not found")          # not found

def show(x: int | str) -> str:
    return f"{x!r}"

print(show(5), show("5"))      # 5 '5'
```
**Flowchart of the check**
```text
r = find_user(uid)      type of r:  str | None
        |
   r is not None ?
   | yes                       | no
   v                           v
 r is now a plain str       r is None
 r.upper() is safe          do the "not found" path
```
### 📺 Video
- [Optional Type Annotation](https://www.youtube.com/watch?v=MkmaS787aAw): explains `Optional` for beginners.

---

## 4. Other useful hints, and mypy

| Hint | Meaning |
|---|---|
| `Any` | anything (switches checking off, use rarely) |
| `Callable[[int], int]` | a function taking an int and returning an int |
| `Literal["r", "w"]` | only these exact values |
| `Iterator[int]` | something you can loop, giving ints (generators, Topic 07) |
| `Matrix = list[list[float]]` | an **alias**: your own short name |

```python
from typing import Any, Callable, Literal, Iterator

def apply(f: Callable[[int], int], v: int) -> int:
    return f(v)
print(apply(lambda n: n * 2, 4))     # 8

def set_mode(mode: Literal["r", "w"]) -> str:
    return mode
print(set_mode("r"))                 # r

Matrix = list[list[float]]
def first_row(m: Matrix) -> list[float]:
    return m[0]
print(first_row([[1.0, 2.0], [3.0, 4.0]]))    # [1.0, 2.0]

def count_to(n: int) -> Iterator[int]:
    for i in range(1, n + 1):
        yield i
print(list(count_to(3)))             # [1, 2, 3]
```

### mypy: the checker (try it in the terminal)
Save as `bad.py`, run `python -m mypy bad.py`:
```text
def add(a: int, b: int) -> int:
    return a + b
add("x", "y")

def find(uid: int) -> str | None:
    return None
find(1).upper()
```
```text
bad.py:3: error: Argument 1 to "add" has incompatible type "str"; expected "int"
bad.py:3: error: Argument 2 to "add" has incompatible type "str"; expected "int"
bad.py:6: error: Item "None" of "str | None" has no attribute "upper"
Found 3 errors in 1 file
```
- mypy reads the labels **without running** the code. VS Code shows the same warnings as you type.
- 🎯 **Interview:** are Python type hints enforced? **No**: tools check them, and libraries like Pydantic and FastAPI **use** them.

---

## PART B: Enums

## 5. Enum (a fixed set of choices)

### What it is
- An **Enum** is a group of **named constants**. Use it instead of loose strings like `"done"` (a typo would be silent).
- Each member has a **name** (`DONE`) and a **value** (`"done"`).

### Syntax
```
from enum import Enum, auto, StrEnum
class Name(Enum):
    MEMBER = value
Name.MEMBER   Name.MEMBER.name   Name.MEMBER.value
Name("value")   Name["MEMBER"]          # find a member
```

### Example
```python
from enum import Enum, auto, StrEnum

class Status(Enum):
    PENDING = "pending"
    DONE = "done"
    FAILED = "failed"

print(Status.DONE, Status.DONE.name, Status.DONE.value)   # Status.DONE DONE done
print(Status("done"))                       # Status.DONE      (find by value)
print(Status["FAILED"])                     # Status.FAILED    (find by name)
print(Status.DONE is Status("done"))        # True
print([s.value for s in Status])            # ['pending', 'done', 'failed']

try:
    Status("bad")
except ValueError as e:
    print("ValueError:", e)                 # 'bad' is not a valid Status

class Color(Enum):
    RED = auto()          # auto gives 1, 2, 3 ...
    GREEN = auto()
print(Color.RED.value, Color.GREEN.value)   # 1 2

class Level(StrEnum):     # members ARE strings (Python 3.11+)
    LOW = "low"
print(Level.LOW == "low", f"{Level.LOW}")   # True low
print(Status.DONE == "done")                # False   (a plain Enum is NOT equal to its value)
```
### Remember
- Java comparison: same as a Java `enum`.
- ⚠️ `Status.DONE == "done"` is **False**. Compare with `Status.DONE`, or use `StrEnum` when the value must also act as a string (JSON, FastAPI).

### 📺 Video
- [Enums explained in under 12 minutes](https://www.youtube.com/watch?v=TAMbq0iRUsA): basics, `auto()` and `Flag`.

---

## PART C: Dataclasses

## 6. Why dataclasses

### What it is
- A plain class for simple data needs `__init__`, `__repr__` and `__eq__` written by hand (Topic 06).
- **`@dataclass`** writes them for you, from the hints.

### The problem
```python
class PlainPoint:
    def __init__(self, x, y):
        self.x, self.y = x, y

print(PlainPoint(1, 2))                       # <__main__.PlainPoint object at 0x...>    unreadable
print(PlainPoint(1, 2) == PlainPoint(1, 2))   # False   (compares identity)
```

### Syntax
```
from dataclasses import dataclass, field, asdict, replace
@dataclass
class Name:
    field1: type
    field2: type = default
    field3: list[str] = field(default_factory=list)    # mutable default
```

### The solution
```python
from dataclasses import dataclass, field, asdict, replace

@dataclass
class Point:
    x: int
    y: int = 0

print(Point(1, 2), Point(1), Point(1, 2) == Point(1, 2))
# Point(x=1, y=2) Point(x=1, y=0) True
```
**What `@dataclass` builds for you**
```text
class Point:  x: int, y: int = 0
      |
      v   @dataclass reads the labels and writes:
  __init__(self, x, y=0)   -> self.x = x ; self.y = y
  __repr__(self)           -> "Point(x=1, y=2)"
  __eq__(self, other)      -> compares x and y
```
- Java comparison: a `record`.
- ⚠️ A dataclass **does not check types**: `Point("a", "b")` works. (Pydantic does, section 9.)

### 📺 Videos
- [@dataclass explained for beginners](https://www.youtube.com/watch?v=yotgiR69tAE): what it is and what it writes for you.
- [@dataclass, field, frozen, post_init (Tutorial #30)](https://www.youtube.com/watch?v=EUq1GsfGy0g): covers section 7 below.

---

## 7. Dataclass details

### 7.1 Mutable default needs `field(default_factory=...)`
```python
@dataclass
class Order:
    id: int
    items: list[str] = field(default_factory=list)   # a NEW list for each object
    status: Status = Status.PENDING

o1, o2 = Order(1), Order(2)
o1.items.append("pen")
print(o1)    # Order(id=1, items=['pen'], status=<Status.PENDING: 'pending'>)
print(o2)    # Order(id=2, items=[], status=<Status.PENDING: 'pending'>)

try:
    @dataclass
    class Bad:
        items: list = []
except ValueError as e:
    print("ValueError:", e)
# ValueError: mutable default <class 'list'> for field items is not allowed: use default_factory
```
- This is the Topic 03 trap again. A dataclass **blocks** it for you.

### 7.2 `frozen=True` (cannot change) and helpers
```python
@dataclass(frozen=True)
class Money:
    amount: int
    cur: str = "INR"

m = Money(5)
try:
    m.amount = 9
except Exception as e:
    print(type(e).__name__)            # FrozenInstanceError

print(asdict(m))                       # {'amount': 5, 'cur': 'INR'}        to dict
print(replace(m, amount=10))           # Money(amount=10, cur='INR')        copy with one change
print(hash(m) == hash(Money(5)))       # True   frozen = hashable: usable as a dict key or in a set
```

### 7.3 `order=True` (sorting)
```python
@dataclass(order=True)
class Ver:
    major: int
    minor: int

print(sorted([Ver(1, 5), Ver(1, 2), Ver(0, 9)]))
# [Ver(major=0, minor=9), Ver(major=1, minor=2), Ver(major=1, minor=5)]
```
- Compares field by field, in the order written.

### 7.4 `__post_init__` (code that runs right after creation)
```python
@dataclass
class Account:
    owner: str
    balance: float = 0.0

    def __post_init__(self):
        if self.balance < 0:
            raise ValueError("balance cannot be negative")
        self.owner = self.owner.strip().title()

print(Account("  ann  ", 5))      # Account(owner='Ann', balance=5)
try:
    Account("x", -1)
except ValueError as e:
    print(e)                      # balance cannot be negative
```

### When dataclass, when plain class?
| Use `@dataclass` when | Use a plain class when |
|---|---|
| the class mostly **holds data** (an order, a point, a record). | the class is mostly **behaviour** with little data. |
| you want a readable `print` and `==` for free. | you need full control over `__init__`. |

---

## PART D: Generics (basics)

## 8. Generics: "any type, but the same one"

### What it is
- A **generic** says: "works for **any** type `T`, and the output type matches the input type".
- Tools then know `first([1, 2])` gives an `int` and `first(["a"])` gives a `str`.
- You will mostly **read** generics (`list[str]`, `dict[str, Any]`). Writing your own is rare.

### Syntax
```
T = TypeVar("T")                          # works in every version
def first(items: list[T]) -> T: ...

def first[T](items: list[T]) -> T: ...    # new style, Python 3.12+
class Box[T]: ...
```
```python
from typing import TypeVar

T = TypeVar("T")

def first(items: list[T]) -> T:
    return items[0]

print(first([1, 2]), first(["a", "b"]))    # 1 a

class Box[T]:                  # Python 3.12+ style
    def __init__(self, item: T):
        self.item = item
    def get(self) -> T:
        return self.item

print(Box(5).get(), Box("x").get())        # 5 x
```
- Java comparison: `List<T>` and `<T> T first(List<T> items)`.

---

## PART E: Pydantic

## 9. Pydantic: type hints that are really checked

### What it is
- **Pydantic** = a library that turns your type hints into **real validation**.
- A **model** is a class that inherits `BaseModel`. When you create it, Pydantic **checks and converts** the data.
- **FastAPI** uses Pydantic for every request and response (Phase 4).

### Dataclass vs Pydantic
| Dataclass | Pydantic `BaseModel` |
|---|---|
| Stores data and does **not** check types. | Stores data and **checks and converts** types. |
| Built into Python. | Installed with pip (`pydantic`). |
| Best for data you already trust, inside your code. | Best for **data from outside**: JSON, files, users, APIs. |

### Syntax
```
from pydantic import BaseModel, Field, ValidationError
class Name(BaseModel):
    field: type
    field2: type | None = None
obj = Name(field=...)        obj.model_dump()        obj.model_dump_json()
Name.model_validate(a_dict)  Name.model_validate_json(json_text)
```

### Example
```python
from pydantic import BaseModel, ValidationError

class User(BaseModel):
    name: str
    age: int
    email: str | None = None

u = User(name="Ann", age="20")         # "20" is converted to 20
print(u, type(u.age))                  # name='Ann' age=20 email=None <class 'int'>
print(u.model_dump())                  # {'name': 'Ann', 'age': 20, 'email': None}
print(u.model_dump_json())             # {"name":"Ann","age":20,"email":null}

try:
    User(name="Bob", age="abc")
except ValidationError as e:
    print(e.error_count(), e.errors()[0]["loc"], e.errors()[0]["msg"])
    # 1 ('age',) Input should be a valid integer, unable to parse string as an integer

try:
    User(name="Bob")
except ValidationError as e:
    print(e.errors()[0]["type"], e.errors()[0]["loc"])      # missing ('age',)
```
**Flowchart: what happens at `User(name="Ann", age="20")`**
```text
input data  ->  for each field, check the label
                 name: str   "Ann"  -> ok
                 age: int    "20"   -> can be converted? yes -> 20
                 email: str | None -> missing -> default None
        |
   all fields OK ?
   | yes                        | no
   v                            v
 a User object              raise ValidationError
                            (list of: loc = which field, msg = what is wrong, type = kind)
```
- Pydantic **converts** when it is safe (`"20"` → `20`) and **raises `ValidationError`** when it is not.

### 📺 Videos
- [Pydantic Tutorial EP1: basic models, optionals, defaults](https://www.youtube.com/watch?v=wTHq_5jZmmY): the easiest start.
- [Pydantic 2 Crash Course](https://www.youtube.com/watch?v=ToKhyARQgCA): covers the model, validation and errors.
- [Pydantic V2 full course](https://www.youtube.com/watch?v=7aBRk_JP-qY): longer, for later when you build with FastAPI.

---

## 10. Rules with `Field`, nested models, custom checks

### 10.1 `Field` rules
```python
from pydantic import Field

class Product(BaseModel):
    name: str = Field(min_length=2)
    price: float = Field(gt=0)                 # greater than 0
    qty: int = Field(default=1, ge=0, le=100)  # 0 to 100

print(Product(name="Pen", price="9.5"))        # name='Pen' price=9.5 qty=1

for bad in [{"name": "P", "price": 5},
            {"name": "Pen", "price": 0},
            {"name": "Pen", "price": 1, "qty": 500}]:
    try:
        Product(**bad)
    except ValidationError as e:
        print([(x["loc"][0], x["msg"]) for x in e.errors()])
# [('name', 'String should have at least 2 characters')]
# [('price', 'Input should be greater than 0')]
# [('qty', 'Input should be less than or equal to 100')]
```
- Rules: `gt` greater than, `ge` greater or equal, `lt`, `le`, `min_length`, `max_length`, `pattern` (regex).

### 10.2 Nested models, and loading from a dict or JSON text
```python
class Address(BaseModel):
    city: str

class Person(BaseModel):
    name: str
    address: Address
    tags: list[str] = []         # Pydantic gives each object its own copy (safe)

p = Person(name="Ann", address={"city": "Pune"}, tags=["a"])
print(p.address.city, p)         # Pune name='Ann' address=Address(city='Pune') tags=['a']

print(Person.model_validate({"name": "Cy", "address": {"city": "Goa"}}))
# name='Cy' address=Address(city='Goa') tags=[]
print(Person.model_validate_json('{"name":"Di","address":{"city":"Hyd"}}'))
# name='Di' address=Address(city='Hyd') tags=[]
```

### 10.3 Your own check: `@field_validator`
```python
from pydantic import field_validator

class Tx(BaseModel):
    amount: float

    @field_validator("amount")
    @classmethod
    def positive(cls, v):
        if v <= 0:
            raise ValueError("amount must be positive")
        return v

try:
    Tx(amount=-5)
except ValidationError as e:
    print(e.errors()[0]["msg"])       # Value error, amount must be positive
```

---

## 11. Gotchas and where it is used
```python
u = User(name="A", age=1)
u.age = "30"                          # assignment is NOT checked by default
print(repr(u.age))                    # '30'     still a string!
print(u.model_copy(update={"age": 2}))   # name='A' age=2 email=None
print(User.model_fields.keys())       # dict_keys(['name', 'age', 'email'])
```
- ⚠️ Pydantic checks only when the object is **created** (or `model_validate`), not when you set a field later (unless you turn on `validate_assignment`).
- Pydantic **v2** names: `model_dump`, `model_validate`. Older v1 names (`.dict()`, `.parse_obj()`) appear in old tutorials.
- **Where you will use it:** FastAPI request bodies; reading JSON/CSV rows and rejecting bad ones (file 12 project); LLM structured output (the model must return JSON matching your class); config from `.env` (Topic 11).

---

## 🧠 Quick Revision
- **Hints** are labels (`int`, `list[str]`, `str | None`, `Callable`, `Literal`); not enforced; **mypy** and editors check them.
- `X | None` means "check for `None` first".
- **Enum** = fixed named choices: `.name`, `.value`, `Status("done")`; plain Enum ≠ its value, `StrEnum` is a string.
- **`@dataclass`** writes `__init__`, `__repr__`, `__eq__`; `field(default_factory=list)`; `frozen=True`; `order=True`; `__post_init__`; **no type checking**.
- **Generics:** `TypeVar` / `def f[T]` = same type in and out.
- **Pydantic `BaseModel`:** checks and converts; `ValidationError` with `loc`/`msg`/`type`; `Field(gt=0)`; nested models; `model_dump`, `model_validate`; assignment is not checked.
- **Next:** 10 Testing with pytest.
