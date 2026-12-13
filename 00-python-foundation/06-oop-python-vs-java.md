# 06 — OOP: Classes and Objects (Python vs Java)

> **Phase 0 · Step 6 of 7.** You already know OOP from Java, so each idea is shown **Python on the left, Java on the right** (same example, same output). Java's `main` wrapper is hidden; `// in main():` marks the calling lines.
> Order (easy → hard): **class and object → attributes → methods → printing → privacy and `@property` → inheritance → polymorphism → abstract classes → composition → multiple inheritance.**

---

## 0. Java word → Python word

| Java | Python |
|---|---|
| `this` | `self` (written as the **first parameter** of every method) |
| `new Ticket(...)` | `Ticket(...)` (no `new`) |
| constructor | `__init__` |
| `static` field / method | class attribute / `@staticmethod` |
| `private` | `_name` convention (nothing is truly private) |
| getter / setter | `@property` / `@name.setter` |
| `toString()` / `equals()` / `hashCode()` | `__repr__` or `__str__` / `__eq__` / `__hash__` |
| `extends` / `super(...)` | `class Child(Parent):` / `super().__init__(...)` |
| `abstract class` / `interface` | `ABC` + `@abstractmethod` / `Protocol` |
| `instanceof` / `null` | `isinstance(obj, Class)` / `None` |

Big differences: Python checks types **while running**, has **no field declarations**, **no overloading**, and trusts the programmer about privacy.

---

## 1. Class, object, constructor, `self`

### What it is
- A **class** = blueprint. An **object** = one thing made from it.
- `__init__` = constructor. `self` = the object being built (Java `this`).
- Attributes are created by `self.name = value`; there is **no field list** at the top.

### Syntax
```
class ClassName:
    def __init__(self, param1, param2="default"):
        self.param1 = param1
        self.param2 = param2

    def method_name(self, other):
        return ...

obj = ClassName(value)       # create (no 'new')
obj.param1                   # read attribute
obj.method_name(arg)         # call method (self is passed automatically)
```

### Example: a ticket
```text
PYTHON                                              | JAVA
----------------------------------------------------+---------------------------------------------------------------
class Ticket:                                       | class Ticket {
    def __init__(self, id, text, category="other"): |     int id;
        self.id = id                                |     String text;
        self.text = text                            |     String category;
        self.category = category                    |
                                                    |     Ticket(int id, String text, String category) {
    def short(self):                                |         this.id = id;
        return f"#{self.id}: {self.text[:10]}"      |         this.text = text;
                                                    |         this.category = category;
t = Ticket(101, "Refund not received", "billing")   |     }
t2 = Ticket(102, "Cannot login now")                |
print(t.short())        # #101: Refund not          |     // no default values in Java: overload instead
print(t2.category)      # other                     |     Ticket(int id, String text) {
                                                    |         this(id, text, "other");
                                                    |     }
                                                    |
                                                    |     String shortText() {
                                                    |         return "#" + id + ": " + text.substring(0, 10);
                                                    |     }
                                                    | }
                                                    |
                                                    | // in main():
                                                    | Ticket t = new Ticket(101, "Refund not received", "billing");
                                                    | Ticket t2 = new Ticket(102, "Cannot login now");
                                                    | System.out.println(t.shortText());      // #101: Refund not
                                                    | System.out.println(t2.category);        // other
```

### Remember
- `t.short()` is the same as `Ticket.short(t)`: `self` is just the object passed first.
- Python has **no overloading**: one `__init__` with **default values** replaces many constructors.
- Useful checks: `type(t)`, `isinstance(t, Ticket)`, `t.__dict__` (all attributes).

### ⚠️ Two `self` mistakes
```python
class Account:
    def __init__(self, owner):
        owner = owner              # BUG: only a local variable, nothing stored

a = Account("Ann")
# a.owner  ->  AttributeError: 'Account' object has no attribute 'owner'
# Fix:  self.owner = owner
```
```python
class NoSelf:
    def hello():                   # BUG: forgot self in the parameter list
        return "hi"

# NoSelf().hello()  ->  TypeError: hello() takes 0 positional arguments but 1 was given
```
- **Rule:** every method starts with `self`; every attribute is read and written as `self.name`.

---

## 2. Instance vs class attributes

### What it is
- **Instance attribute** (`self.x = ...`): each object has its **own** copy. Java: normal field.
- **Class attribute** (written in the class body): **one copy shared by all**. Java: `static` field.

### Syntax
```
class ClassName:
    shared = 0                 # class attribute
    def __init__(self):
        self.own = 1           # instance attribute
ClassName.shared               # read through the class
```

### Example
```python
class Counter:
    total = 0                      # shared
    def __init__(self):
        Counter.total += 1
        self.n = Counter.total     # own copy

a = Counter()
b = Counter()
print(a.n, b.n, Counter.total)     # 1 2 2
```
Java equivalent: `static int total = 0;` and `int n;`, with `total++; n = total;` in the constructor.

### ⚠️ The Java habit that creates a bug
> In Java a list written in the class body is **one per object**. In Python it is **one for everybody**.
```python
class Bad:
    tags = []                      # class attribute: SHARED
    def add(self, x):
        self.tags.append(x)

p, q = Bad(), Bad()
p.add("a")
print(q.tags)                      # ['a']    q got p's tag

class Good:
    def __init__(self):
        self.tags = []             # a NEW list for each object
    def add(self, x):
        self.tags.append(x)

p, q = Good(), Good()
p.add("a")
print(q.tags)                      # []
```
- **Rule:** put **changing data** in `__init__` with `self.`. Use class attributes only for **constants** and **shared counters**.
- Change a class attribute through the class name (`Counter.total += 1`), not `self.total += 1`.

---

## 3. Methods: instance, class, static

| Kind | Syntax | First parameter | Use when |
|---|---|---|---|
| Instance | `def m(self)` | `self` (the object) | it needs the object's data. |
| Class | `@classmethod def m(cls)` | `cls` (the class) | it builds objects (**alternative constructor**). |
| Static | `@staticmethod def m()` | none | it is just a related helper function. |

### Example
```python
class Account:
    def __init__(self, owner, balance=0.0):
        self.owner = owner
        self.balance = balance

    def deposit(self, amount):                 # instance method
        self.balance += amount
        return self.balance

    @classmethod
    def from_csv(cls, line):                   # alternative constructor
        owner, bal = line.split(",")
        return cls(owner, float(bal))

    @staticmethod
    def is_valid_amount(amount):               # no self, no cls
        return amount > 0

a = Account("Ann", 100.0)
print(a.deposit(50.0))                         # 150.0
b = Account.from_csv("Bob,20")
print(b.owner, b.balance)                      # Bob 20.0
print(Account.is_valid_amount(-5))             # False
```
Java: the same three are a normal method, a `static` factory method (`fromCsv`) and a `static` helper.

### Why class methods are special
```python
class Savings(Account):
    pass

s = Savings.from_csv("Cy,10")
print(type(s).__name__)                        # Savings   (cls = the class it was called on)
```
- A Java `static` factory would still return the parent type.
- 🎯 **Interview:** instance vs class vs static method. Real examples: Pandas `DataFrame.from_dict(...)`, Pydantic `Model.model_validate(...)`.

---

## 4. Printing, equality, ordering (dunder methods)

### What it is
- **Dunder** = double underscore, e.g. `__repr__`. Python calls them **for you** at special moments.

| Java | Python | Python calls it when |
|---|---|---|
| `toString()` | `__repr__` / `__str__` | `print(obj)` or showing in a list |
| `equals()` | `__eq__` | `a == b` |
| `hashCode()` | `__hash__` | object goes into a `set` / dict key |
| `compareTo()` | `__lt__` | `a < b`, `sorted(...)` |
| `size()` | `__len__` | `len(obj)` |
| `get(i)` | `__getitem__` | `obj[i]` |

### Remember
- In Python **`==` compares values** (calls `__eq__`); `is` compares identity (Java's `==`).
- If you write `__eq__`, also write `__hash__`.
- Write **`__repr__`** first (print falls back to it). Show the **real class name and every attribute**.

### Example
```python
class Transaction:
    def __init__(self, id, amount):
        self.id = id
        self.amount = amount

    def __repr__(self):                      # like toString()
        return f"Transaction(id={self.id}, amount={self.amount})"

    def __eq__(self, other):                 # like equals()
        return isinstance(other, Transaction) and self.id == other.id

    def __hash__(self):                      # like hashCode()
        return hash(self.id)

    def __lt__(self, other):                 # like compareTo() (used by sorted)
        return self.amount < other.amount

a, b, c = Transaction(1, 500), Transaction(1, 900), Transaction(2, 100)
print(a)                          # Transaction(id=1, amount=500)
print(a == b)                     # True   (same id)
print(a is b)                     # False  (different objects)
print(len({a, b, c}))             # 2      (a and b count as one)
print(sorted([a, c]))             # [Transaction(id=2, amount=100), Transaction(id=1, amount=500)]
```
Java: the same four jobs are `toString()`, `equals()`, `hashCode()` and `compareTo()` (`implements Comparable`).

### ⚠️ Mistake: a wrong `__repr__`
```python
class Transaction:
    def __init__(self, id, amount, status="pending"):
        self.id = id
        self.amount = amount
        self.status = status

    def __repr__(self):
        return f"Transaction(id={self.id!r}, amount={self.amount!r}, status={self.status!r})"

print(Transaction(1, 500))       # Transaction(id=1, amount=500, status='pending')
```
- An f-string only **makes** text; you must `print(...)` it to see it.

### `__len__`, `__getitem__`, `__call__`
```python
class Basket:
    def __init__(self, items):
        self.items = items
    def __len__(self):
        return len(self.items)
    def __getitem__(self, i):
        return self.items[i]

class Doubler:
    def __call__(self, x):         # object used like a function
        return x * 2

b = Basket(["apple", "mango", "grape"])
print(len(b), b[1])                # 3 mango
print(Doubler()(5))                # 10
```
- Java needs `b.size()` / `b.get(1)`; Python lets your object use the normal syntax.
- PyTorch `model(x)` works because `nn.Module` defines `__call__`.

### `__str__` vs `__repr__`
- `__repr__` = for **developers** (exact, looks like code). `__str__` = for **users** (friendly text).
- `print(obj)` uses `__str__` if present, else `__repr__`. Lists and notebooks always show `__repr__`.
```python
class Ticket:
    def __init__(self, id, text):
        self.id, self.text = id, text
    def __repr__(self):
        return f"Ticket(id={self.id!r}, text={self.text!r})"
    def __str__(self):
        return f"Ticket #{self.id}: {self.text}"

t = Ticket(7, "No refund")
print(t)              # Ticket #7: No refund        (__str__)
print([t])            # [Ticket(id=7, text='No refund')]   (__repr__ inside a list)
print(repr(t))        # Ticket(id=7, text='No refund')
```

### More dunders: operators, `in`, `bool`, loops
```python
class Money:
    def __init__(self, amount):
        self.amount = amount
    def __add__(self, other):            # a + b
        return Money(self.amount + other.amount)
    def __repr__(self):
        return f"Money({self.amount})"
    def __bool__(self):                  # if m:
        return self.amount != 0
    def __contains__(self, x):           # x in m
        return x <= self.amount
    def __iter__(self):                  # for x in m  (Topic 07)
        yield from range(self.amount)

m = Money(2) + Money(1)
print(m)                  # Money(3)
print(bool(Money(0)))     # False
print(2 in m)             # True
print(list(m))            # [0, 1, 2]
```
- Other operators: `__sub__ -, __mul__ *, __truediv__ /, __getitem__ [], __setitem__ [] =`.

### Handy attribute functions
```python
t = Ticket(1, "hi")
print(hasattr(t, "text"))            # True
print(getattr(t, "text"))            # hi
print(getattr(t, "owner", "none"))   # none     (default if missing)
setattr(t, "text", "new")
print(t.text)                        # new
```
- Used when the attribute **name is in a variable** (config-driven code).

---

## 5. Privacy and `@property`

### What it is
| Java | Python |
|---|---|
| `public` | plain name `balance` (default for everything) |
| `protected` | `_balance`: "internal, please do not touch" (not enforced) |
| `private` | `__pin`: name-mangled to `_Class__pin` (not real security) |

- ⚠️ Python has **no real private**. "We are all consenting adults."
- **`@property`** lets outside code write `a.balance` while a method runs behind it (validation, computed values).

### Syntax
```
@property
def name(self):                 # getter: runs on obj.name
    return self._name

@name.setter
def name(self, value):          # setter: runs on obj.name = value
    ...validate...
    self._name = value
```

### Example
```text
PYTHON                                              | JAVA
----------------------------------------------------+--------------------------------------------------------
class Account:                                      | class Account {
    def __init__(self, owner, balance):             |     private String owner;
        self.owner = owner                          |     // private: only this class can touch it
        # goes through the setter below             |     private double balance;
        self.balance = balance                      |
                                                    |     Account(String owner, double balance) {
    # getter                                        |         this.owner = owner;
    @property                                       |         // validate at creation too
    def balance(self):                              |         setBalance(balance);
        return self._balance                        |     }
                                                    |
    # setter with validation                        |     double getBalance() {                    // getter
    @balance.setter                                 |         return balance;
    def balance(self, value):                       |     }
        if value < 0:                               |
            raise ValueError(                       |     // setter with validation
                "balance cannot be negative")       |     void setBalance(double value) {
        self._balance = value                       |         if (value < 0) {
                                                    |             throw new IllegalArgumentException(
a = Account("Ann", 100.0)                           |                 "balance cannot be negative");
# looks like a normal attribute                     |         }
a.balance = 50.0                                    |         this.balance = value;
print(a.balance)                             # 50.0 |     }
try:                                                | }
    a.balance = -5                                  |
except ValueError as e:                             | // in main():
    # balance cannot be negative                    | Account a = new Account("Ann", 100.0);
    print(e)                                        | // you must call the method
                                                    | a.setBalance(50.0);
                                                    | System.out.println(a.getBalance());  // 50.0
                                                    | try {
                                                    |     a.setBalance(-5);
                                                    | } catch (IllegalArgumentException e) {
                                                    |     // balance cannot be negative
                                                    |     System.out.println(e.getMessage());
                                                    | }
```

### Remember
- Property name `balance`, stored value `_balance`: **two different names** (same name = endless loop).
- In `__init__` write `self.balance = balance` (no underscore) so the **setter runs at creation too**.
- No setter = **read-only**: `@property def is_empty(self): return self._balance == 0`.
- Do **not** write `get_x()` / `set_x()` in Python.
- 🎯 **Interview:** why `@property`? Same attribute syntax, validation can be added later, computed values.

---

## 6. Inheritance, `super()`, overriding

### What it is
- The **child** reuses the **parent's** attributes and methods ("is a").
- The child **overrides** a method by defining one with the same name.

### Syntax
```
class Child(Parent):
    def __init__(self, parent_arg, child_arg):
        super().__init__(parent_arg)      # call parent constructor FIRST
        self.child_attr = child_arg

    def method(self):                     # override
        return ...super().method()...     # optional: reuse parent's version
```

### Example: notifiers
```text
PYTHON                                              | JAVA
----------------------------------------------------+-----------------------------------------------------------------
class Notifier:                                     | class Notifier {
    def __init__(self, name):                       |     String name;
        self.name = name                            |
                                                    |     Notifier(String name) {
    def send(self, msg):                            |         this.name = name;
        return f"{self.name}: {msg}"                |     }
                                                    |
# EmailNotifier "is a" Notifier                     |     String send(String msg) {
class EmailNotifier(Notifier):                      |         return name + ": " + msg;
    def __init__(self, name, address):              |     }
        # call the parent constructor               | }
        super().__init__(name)                      |
        self.address = address                      | // EmailNotifier "is a" Notifier
                                                    | class EmailNotifier extends Notifier {
    # override the parent method                    |     String address;
    def send(self, msg):                            |
        return (f"EMAIL to {self.address} | "       |     EmailNotifier(String name, String address) {
                + super().send(msg))                |         // call the parent constructor
                                                    |         super(name);
n = EmailNotifier("alerts", "a@x.com")              |         this.address = address;
# EMAIL to a@x.com | alerts: Refund done            |     }
print(n.send("Refund done"))                        |
print(isinstance(n, Notifier))        # True        |     // override the parent method
print(issubclass(EmailNotifier, Notifier))   # True |     @Override
                                                    |     String send(String msg) {
                                                    |         return "EMAIL to " + address + " | " + super.send(msg);
                                                    |     }
                                                    | }
                                                    |
                                                    | // in main():
                                                    | EmailNotifier n = new EmailNotifier("alerts", "a@x.com");
                                                    | // EMAIL to a@x.com | alerts: Refund done
                                                    | System.out.println(n.send("Refund done"));
                                                    | System.out.println(n instanceof Notifier);        // true
                                                    | System.out.println(
                                                    |     // true
                                                    |     Notifier.class.isAssignableFrom(EmailNotifier.class));
```

### Remember
- ⚠️ **Python does NOT call the parent constructor for you.** Skip `super().__init__(...)` and the parent's attributes never exist (`AttributeError: ... no attribute 'name'`). Java does this automatically.
- Overriding needs no keyword; a typo in the name silently creates a **new** method.
- `isinstance(obj, Parent)` is true for children too; `issubclass(Child, Parent)` checks classes.

---

## 7. Polymorphism and duck typing

### What it is
- **Polymorphism:** one call, different behaviour per object.
- **Duck typing:** "if it has a `send` method, I can call `send`". No shared parent or `implements` is needed.

### Example
```python
class Email:
    def send(self, msg):
        return "EMAIL: " + msg

class Sms:
    def send(self, msg):
        return "SMS: " + msg

class Slack:                      # no shared parent at all
    def send(self, msg):
        return "SLACK: " + msg

for n in [Email(), Sms(), Slack()]:
    print(n.send("hi"))
# EMAIL: hi
# SMS: hi
# SLACK: hi
```
Java needs `interface Sender` and `implements Sender` on all three classes.

### Remember
- `Protocol` (from `typing`) only **describes** the shape for readers and tools like mypy; classes do not declare it.
- Duck typing is why any object with `.fit()` and `.predict()` works as a scikit-learn model.
- Risk: a typo in a method name appears only when that line runs. Tests (Topic 10) and type hints (Topic 09) protect you.

---

## 8. Abstract classes (force children to implement)

### What it is
- An **abstract class** cannot be created; it lists methods children **must** write.
- Python: inherit `ABC` and mark methods `@abstractmethod`. Creating one raises `TypeError` **when the program runs** (Java: compile error).

### Syntax
```
from abc import ABC, abstractmethod

class Base(ABC):
    @abstractmethod
    def required(self): ...

class Child(Base):
    def required(self): ...      # must implement
```

### Example: a shape with an area
```text
PYTHON                                               | JAVA
-----------------------------------------------------+-------------------------------------------------------------
from abc import ABC, abstractmethod                  | // abstract class
                                                     | abstract class Shape {
# abstract class                                     |     // abstract method: no body
class Shape(ABC):                                    |     abstract int area();
    # abstract method: no body                       | }
    @abstractmethod                                  |
    def area(self):                                  | class Rectangle extends Shape {
        ...                                          |     int w;
                                                     |     int h;
class Rectangle(Shape):                              |
    def __init__(self, w, h):                        |     Rectangle(int w, int h) {
        self.w = w                                   |         this.w = w;
        self.h = h                                   |         this.h = h;
                                                     |     }
    # must implement it                              |
    def area(self):                                  |     // must implement it
        return self.w * self.h                       |     @Override
                                                     |     int area() {
try:                                                 |         return w * h;
    # cannot create an abstract class                |     }
    Shape()                                          | }
except TypeError as e:                               |
    # Can't instantiate abstract class Shape without | // in main():
    # an implementation for abstract method 'area'   | // compile error: Shape is abstract; cannot be instantiated
    print(e)                                         | // new Shape();
                                                     | System.out.println(new Rectangle(3, 4).area());    // 12
# 12                                                 |
print(Rectangle(3, 4).area())                        |
```

### Remember
- A child that forgets an abstract method **cannot be created** either.
- `ABC` = "you must inherit and implement". `Protocol` / duck typing = "it just needs the method".

---

## 9. Composition: "has a" beats "is a"

### What it is
- **Inheritance** = "is a" (`Email` is a `Notifier`). **Composition** = "has a" (a `Car` has an `Engine`).
- **Prefer composition** unless "is a" is really true: easier to change, test and swap.
- The part is passed in through `__init__` (**dependency injection**, used by FastAPI `Depends`).

### Example
```python
from abc import ABC, abstractmethod

class Formatter(ABC):
    @abstractmethod
    def format(self, text): ...

class UpperFormatter(Formatter):
    def format(self, text):
        return text.upper()

class StarFormatter(Formatter):
    def format(self, text):
        return "*** " + text + " ***"

class Report:
    def __init__(self, title, formatter):     # Report HAS a formatter
        self.title = title
        self.formatter = formatter
    def show(self):
        return self.formatter.format(self.title)

print(Report("sales", UpperFormatter()).show())   # SALES
print(Report("sales", StarFormatter()).show())    # *** sales ***
```
```text
Report ----has a----> Formatter (UpperFormatter or StarFormatter)
Add a new style = write one new Formatter. Report does not change.
```

---

## 10. Multiple inheritance, mixins, MRO (advanced)

### What it is
- Python allows **several parents**: `class Service(Loggable, Cacheable):`. Java: one parent class, many interfaces.
- A **mixin** = a small class that adds one ability (logging, caching).
- **MRO** (Method Resolution Order) = the order Python searches for a method. `super()` means **"the next class in the MRO"**, not "the parent".

### Example
```python
class Loggable:
    def log(self, m):
        return "LOG: " + m

class Cacheable:
    def cache(self, k):
        return "CACHED: " + k

class Service(Loggable, Cacheable):
    pass

s = Service()
print(s.log("x"), s.cache("y"))       # LOG: x CACHED: y
```

### The diamond (MRO story)
```python
class A:
    def hello(self):
        return "A"

class B(A):
    def hello(self):
        return "B->" + super().hello()

class C(A):
    def hello(self):
        return "C->" + super().hello()

class D(B, C):
    def hello(self):
        return "D->" + super().hello()

print(D().hello())                              # D->B->C->A
print([k.__name__ for k in D.__mro__])          # ['D', 'B', 'C', 'A', 'object']
```
**Flowchart of `D().hello()`**
```text
D            D.hello  --super()-->
 B           B.hello  --super()-->
  C          C.hello  --super()-->     (C, not A: C comes next in the MRO)
   A         A.hello  returns "A"
answer builds back: "D->" + "B->" + "C->" + "A"
```
- 🎯 **Interview:** what is MRO? (C3 linearization). Keep multiple inheritance to **mixins**.

---

## 11. Dataclass preview (Java `record`)
```python
from dataclasses import dataclass

@dataclass
class Point:
    x: int
    y: int

p = Point(1, 2)
print(p)                      # Point(x=1, y=2)
print(p == Point(1, 2))       # True
```
- It writes `__init__`, `__repr__`, `__eq__` for you. `x: int` is a **type hint** (not enforced). Full coverage in Topic 09.

---

## 12. Class template and project guide
```
class Name:
    CONSTANT = ...                       # class attribute: constants only
    def __init__(self, a, b=default):
        self.a = a                       # changing data here, with self.
        self.items = []                  # lists/dicts created per object
    def __repr__(self):
        return f"Name(a={self.a!r})"
    def action(self): ...
```
- **Pydantic / FastAPI:** request models are classes. **scikit-learn:** `.fit()` / `.predict()` (duck typing). **PyTorch:** `class Net(nn.Module)` with `super().__init__()` and `forward`.
- **Debug recipe:** `obj.__dict__`, `type(obj)`, `Class.__mro__`, `repr(obj)`.
- **Checklist:** `self` in every method? lists in `__init__`? good `__repr__`? `super().__init__()` in child? composition unless "is a"?

---

## 🧠 Quick Revision
- Class = blueprint, object = instance; `__init__` constructor; **`self` = `this`**, first parameter; **no `new`**, no overloading (use defaults).
- Forgetting `self.` stores nothing; forgetting `self` in parameters gives `TypeError`.
- Instance attribute (per object) vs class attribute (shared). **A list in the class body is shared**: create it in `__init__`.
- Instance method (`self`), `@classmethod` (`cls`, alternative constructors), `@staticmethod` (neither).
- Dunders: `__repr__`/`__str__`, `__eq__` + `__hash__`, `__lt__`, `__len__`, `__getitem__`, `__call__`.
- Privacy is a convention (`_x`, `__x`); use `@property` + `@x.setter` for validation.
- Inheritance: `class Child(Parent)`, **always** call `super().__init__(...)`.
- Duck typing needs no `implements`; `ABC` + `@abstractmethod` forces children; prefer **composition**.
- Multiple inheritance = mixins; `Class.__mro__` shows the order; `super()` = next in MRO.
- `@dataclass` = Java `record`.
- **Next:** 07 Iterators and generators.