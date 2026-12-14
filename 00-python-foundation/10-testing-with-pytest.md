# 10 — Testing with pytest

> **Phase 0 · Step 10.** Order (easy → hard): **why test → first test → `assert` → expecting errors → parametrize → fixtures → temporary files → env variables → mocks → reading a failure.**
> Everything below was run as **one mini project** and the outputs are real.
> Install in your venv: `python -m pip install pytest`.

### How to use the 📺 links
- Watch the **first** link of a section before reading it. Then read the notes and type the project yourself.
- If a video feels unclear, try the next one. They were picked from titles and descriptions, so skip any that do not match what the section teaches.
- Older videos still work: the pytest basics did not change.

---

## 1. Why test, and what a test is

### What it is
- A **test** is a small function that **runs your code and checks the result**. If the result is wrong, the test **fails** and tells you.
- You change code later → run the tests → you know **right away** if something broke.
- Java comparison: JUnit. pytest is simpler: plain functions and plain `assert`.

> **Story.** A test is a **smoke alarm**. You do not stare at the kitchen all day. You write the alarm once, and it rings when something goes wrong.

### The pattern: Arrange, Act, Assert
```text
Arrange : prepare the data           cart = Cart(); cart.add("pen", 10, 2)
Act     : run the code               total = cart.total()
Assert  : check the answer           assert total == 20
```

### 📺 Videos
- [pytest beginner's guide](https://www.youtube.com/watch?v=c5NxPksbLOc): the simplest start.
- [How To Write Unit Tests in Python • Pytest Tutorial](https://www.youtube.com/watch?v=YbpKMIUjvK8): the description lists chapters for `assert`, testing errors, fixtures and mocking, so it follows the order of these notes.

---

## 2. The project we will test

```text
p10/
├── shop.py                 <- the code we test
├── pyproject.toml          <- pytest settings (section 11)
└── tests/
    ├── conftest.py         <- shared fixtures
    └── test_shop.py        <- the tests
```
```python
# shop.py
import os


def add(a, b):
    return a + b


def divide(a, b):
    if b == 0:
        raise ValueError("cannot divide by zero")
    return a / b


def is_even(n):
    return n % 2 == 0


class Cart:
    def __init__(self):
        self.items = {}                         # name -> (price, qty)

    def add(self, name, price, qty=1):
        if qty <= 0:
            raise ValueError("qty must be positive")
        self.items[name] = (price, qty)

    def total(self):
        return sum(price * qty for price, qty in self.items.values())


def read_names(path):
    with open(path, encoding="utf-8") as f:
        return [line.strip() for line in f if line.strip()]


def get_api_key():
    return os.environ.get("API_KEY", "none")


def fetch_price(client, name):
    """client.get(name) talks to a real server (slow, needs internet)."""
    data = client.get(name)
    return data["price"] * 1.18
```

---

## 3. Your first test and how pytest finds tests

### Rules (pytest finds tests by **name**)
| What | Rule |
|---|---|
| test file | name starts with `test_` (`test_shop.py`) or ends with `_test.py` |
| test function | name starts with `test_` |
| test class (optional) | name starts with `Test`, no `__init__` |
| check | a plain `assert` |

### Syntax
```
def test_something():
    assert actual == expected
```

### Example
```python
# tests/test_shop.py
from shop import add

def test_add():
    assert add(2, 3) == 5
```

### Run it
```powershell
python -m pytest            # run all tests
python -m pytest -v         # verbose: one line per test
python -m pytest -q         # quiet: short summary
```
```text
tests/test_shop.py::test_add PASSED
```
- A test **passes** if it finishes with no error. It **fails** if `assert` is False or any error is raised.
- `assert` with a message: `assert total == 70, "cart total is wrong"`.

---

## 4. Useful `assert` tricks

### 4.1 Floats: `pytest.approx`
```python
import pytest

def test_float():
    assert 0.1 + 0.2 == pytest.approx(0.3)      # plain == would fail (Topic 01)
```

### 4.2 Expecting an error: `pytest.raises`
> **Story.** Sometimes the **correct** behaviour is to **raise an error** (Topic 08). The test then says: "an error here is what I want. Fail if it does *not* happen".
```python
from shop import divide

def test_divide_by_zero():
    with pytest.raises(ValueError, match="zero"):      # match = text must be in the message
        divide(1, 0)
```
**Flowchart**
```text
with pytest.raises(ValueError):
      code runs
         |
   ValueError raised?
   | yes                    | no error / other error
   v                        v
 test PASSES            test FAILS
```

### 4.3 Other checks
```text
assert x in items            assert not result            assert len(items) == 3
assert result is None        assert "ab" in text          assert a == b
```

---

## 5. `parametrize`: one test, many inputs

### What it is
- Instead of copying a test 4 times, write it once and give it a **table of inputs**.
- Each row becomes its **own test**, so you see exactly which input failed.

### Syntax
```
@pytest.mark.parametrize("arg1, arg2", [(value1, value2), (value3, value4)])
def test_name(arg1, arg2):
    ...
```

### Example
```python
from shop import is_even

@pytest.mark.parametrize("n, expected", [(2, True), (3, False), (0, True), (-4, True)])
def test_is_even(n, expected):
    assert is_even(n) == expected
```
```text
test_is_even[2-True]   PASSED
test_is_even[3-False]  PASSED
test_is_even[0-True]   PASSED
test_is_even[-4-True]  PASSED
```
- Good for **edge cases**: zero, negative, empty, very large.

### 📺 Video
- [Parametrizing tests in pytest](https://www.youtube.com/watch?v=0Vjr5UHLOFk)

---

## 6. Fixtures: shared setup

### What it is
> **Story.** Many tests need the same **prepared starting point** (a cart with 2 items, a database, a temp file). A **fixture** is a **function that prepares it**. A test asks for it **by putting its name in the parameters**, and pytest delivers it. Each test gets a **fresh** one.

### Syntax
```
@pytest.fixture
def name():
    ... prepare ...
    return thing                # or: yield thing  (then clean-up code after the yield)

def test_x(name):               # pytest sees "name" and calls the fixture for you
    ...
```

### Example
```python
# tests/conftest.py   (fixtures here are shared by ALL test files)
import pytest
from shop import Cart


@pytest.fixture
def cart():
    c = Cart()
    c.add("pen", 10, 2)
    c.add("book", 50)
    return c
```
```python
# tests/test_shop.py
def test_cart_total(cart):                # "cart" comes from the fixture
    assert cart.total() == 70             # 10*2 + 50

def test_cart_rejects_zero_qty(cart):
    with pytest.raises(ValueError):
        cart.add("x", 5, 0)
```
**Flowchart**
```text
pytest runs test_cart_total(cart)
      |
      v
 sees parameter "cart"  ->  finds @pytest.fixture def cart()  (in conftest.py)
      |
      v
 runs the fixture -> gets a prepared Cart
      |
      v
 passes it into the test -> test runs -> result
```

### 6.1 Set-up and clean-up with `yield`
```python
@pytest.fixture
def db():
    print("setup")
    data = {"rows": []}
    yield data                 # the test runs here
    print("teardown")          # runs after the test, even if the test failed

def test_a(db):
    db["rows"].append(1)
    assert db["rows"] == [1]
```
```text
setup
.teardown
```
- Use `yield` for things you must **close or delete** (files, connections).

### 6.2 `conftest.py` and scope
- **`conftest.py`** = a special file; fixtures in it are available to **every test file** in that folder, with no import.
- **Scope:** by default a fixture runs **once per test**. `@pytest.fixture(scope="module")` runs once per file, and `"session"` once for the whole run (use for slow things like loading a model).

### 📺 Videos
- [pytest fixtures (with chapters)](https://www.youtube.com/watch?v=PM4k_Y3O0Ig): has chapters starting with "what are fixtures?".
- [Pytest fixtures: scope and parametrize](https://www.youtube.com/watch?v=djTYajTtY40): reusable fixtures and scope.
- [conftest.py in pytest](https://www.youtube.com/watch?v=t0R6zNNS4-8)

---

## 7. Built-in fixtures: `tmp_path`, `monkeypatch`, `capsys`

### 7.1 `tmp_path`: a temporary folder (for file code, Topic 08)
```python
from shop import read_names

def test_read_names(tmp_path):
    f = tmp_path / "names.txt"
    f.write_text("Ann\n\nBob\n", encoding="utf-8")
    assert read_names(f) == ["Ann", "Bob"]        # blank line ignored
```
- pytest creates a **new empty folder** for each test and removes it later. Never test with your real data files.

### 7.2 `monkeypatch`: change something **only for one test**
```python
from shop import get_api_key

def test_api_key(monkeypatch):
    monkeypatch.setenv("API_KEY", "abc123")
    assert get_api_key() == "abc123"

def test_api_key_missing(monkeypatch):
    monkeypatch.delenv("API_KEY", raising=False)
    assert get_api_key() == "none"
```
- After the test, the environment goes back to normal. Also: `monkeypatch.setattr(obj, "name", value)`.

### 7.3 `capsys`: check what was printed
```python
def test_print(capsys):
    print("hello")
    assert capsys.readouterr().out == "hello\n"
```

---

## 8. Mocks: a fake instead of the real thing

### What it is
> **Story.** Your code calls a **real server** (slow, costs money, needs internet, might be down). In a test you hand it a **stunt double**: a fake that returns the answer you choose. Then you test only **your** logic.

### Syntax
```
from unittest.mock import Mock, patch
fake = Mock()
fake.method.return_value = value          # what the fake returns
fake.method.assert_called_once_with(arg)  # was it called as expected?
```

### Example
```python
from unittest.mock import Mock
from shop import fetch_price

def test_fetch_price():
    fake_client = Mock()
    fake_client.get.return_value = {"price": 100}       # the fake server's answer
    assert fetch_price(fake_client, "pen") == pytest.approx(118)   # 100 * 1.18 tax
    fake_client.get.assert_called_once_with("pen")      # our code asked correctly
```
- This is **dependency injection** (Topic 06): `fetch_price` receives `client` as a parameter, so a test can pass a fake. Code that receives its helpers is easy to test.
- `patch("module.name")` replaces something your code imports directly. You will meet it when you test API and LLM calls.
- 🎯 **Interview:** why mock? Tests must be **fast, repeatable and offline**; you do not want to call a paid LLM API in every test run.

### 📺 Videos
- [Intro to Python Mocks](https://www.youtube.com/watch?v=xT4SV7AH3G8): what mocks are, why and when to use them.

---

## 9. Skip and expected failure
```python
@pytest.mark.skip(reason="not written yet")
def test_later():
    assert False

@pytest.mark.xfail(reason="known bug")
def test_known_bug():
    assert add(1, 1) == 3
```
- `skip` = do not run. `xfail` = "I expect this to fail"; it only complains if it unexpectedly **passes**.

---

## 10. Running tests and reading a failure

### Full run of our project (with one deliberately failing test)
```text
tests/test_fail_demo.py::test_wrong FAILED
tests/test_shop.py::test_add PASSED
 ... 
tests/test_shop.py::test_later SKIPPED (not written yet)
tests/test_shop.py::test_known_bug XFAIL (known bug)

================================== FAILURES ==================================
__________________________________ test_wrong __________________________________

    def test_wrong():
        result = add(2, 2)
>       assert result == 5
E       assert 4 == 5

tests/test_fail_demo.py:6: AssertionError
=========================== short test summary info ===========================
FAILED tests/test_fail_demo.py::test_wrong - assert 4 == 5
======== 1 failed, 14 passed, 1 skipped, 1 xfailed in 0.06s ========
```
**How to read it**
```text
>        the line that failed (assert result == 5)
E        the explanation: result was 4, expected 5
last line: how many passed / failed / skipped
```
- A failing test means **either the code is wrong or the test is wrong**. Read the `E` lines first.

### Useful commands
| Command | Does |
|---|---|
| `python -m pytest tests/test_shop.py` | run one file |
| `python -m pytest tests/test_shop.py::test_add` | run one test |
| `python -m pytest -k "even"` | run tests whose name contains `even` |
| `python -m pytest -x` | **stop** at the first failure |
| `python -m pytest -s` | show `print` output |
| `python -m pytest -v` | verbose |

---

## 11. ⚠️ The import problem and its fix

```text
ModuleNotFoundError: No module named 'shop'        <- when you run plain  pytest
```
- Plain `pytest` does not add your project root to the import path, so `from shop import ...` fails. (`python -m pytest` adds the current folder, so it works.)
- **Fix (one time):** put this in `pyproject.toml` at the project root. Then plain `pytest` works too:
```toml
[tool.pytest.ini_options]
pythonpath = ["."]
testpaths = ["tests"]
```
- For a real package (Topic 05), the fix is `python -m pip install -e .` (editable install).

---

## 12. What to test (use this when building)
- **Happy path:** normal input gives the right answer.
- **Edge cases:** `0`, negative, empty list, empty string, `None`.
- **Errors:** bad input raises the right exception (`pytest.raises`).
- One idea per test; name it like a sentence: `test_cart_rejects_zero_qty`.
- **Do not** test Python itself or other libraries. Test **your** functions.
- Never hit the real internet or a paid API in a test: use `Mock`.
- Use `tmp_path` for files and `monkeypatch` for environment variables.
- Keep tests in a `tests/` folder next to your code (Topic 05 layout); add `tests/` to Git.
- File 12 (Transaction Data Processor) will use these tests for validation, grouping and file reading.

---

## 🧠 Quick Revision
- A test = a function named `test_...` in `test_....py`, with a plain `assert`. Run: `python -m pytest`.
- Pattern: **Arrange, Act, Assert**.
- Floats: `pytest.approx`. Errors: `with pytest.raises(Type, match="text")`.
- `@pytest.mark.parametrize("a, b", [(..), (..)])`: one test, many inputs.
- **Fixture:** a function that prepares data; a test asks for it by parameter name; `yield` for clean-up; `conftest.py` shares it; `scope` controls how often it runs.
- Built-ins: `tmp_path` (temp folder), `monkeypatch` (change env or attributes for one test), `capsys` (read printed output).
- **Mock:** a fake object with `return_value`; check with `assert_called_once_with`; keeps tests fast and offline.
- `skip` and `xfail` markers; `-k`, `-x`, `-s`, `-v` options.
- `ModuleNotFoundError` with plain `pytest` → `pythonpath = ["."]` in `pyproject.toml`.
- **Next:** 11 Standard library (logging, env, datetime, uuid, re).
