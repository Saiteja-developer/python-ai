# 05 — Modules, Packages, pip and Virtual Environments

> **Phase 0 · Step 5 of 7.** Real projects = **many files + many installed libraries**. Order: **module → import styles → `__name__` guard → package → pip → venv → project files.**
> Commands are for **Windows PowerShell**. Running example: a small package `textkit` that cleans text.

---

## 1. Module

### What it is
- A **module** = **one `.py` file** with functions, variables or classes you can reuse.
- A **package** = a **folder of modules**. A **library** = a package written for others.
- Three kinds: **standard library** (`os`, `json`, `math`), **third-party** (`requests`, `pandas`; installed with pip), **your own** files.

### Syntax
```
import module                       # use: module.name
import module as alias              # use: alias.name
from module import name             # use: name
from module import name as other    # use: other
```
- **Never write `.py`** in an import: `import helpers`, not `import helpers.py`.
- Put imports **at the top**: standard library first, then third-party, then your own.

### Example: your own module
```text
# helpers.py
PI = 3.14159

def greet(name):
    return f"Hello {name}"
```
```text
# main.py  (same folder)
import helpers
from helpers import greet

print(helpers.greet("Ann"))     # Hello Ann
print(greet("Bob"))             # Hello Bob
print(helpers.PI)               # 3.14159
```

### Example: standard library
```python
import math
from random import choice
import datetime as dt

print(math.sqrt(16))            # 4.0
print(choice([7]))              # 7
print(dt.date(2026, 12, 13))    # 2026-12-13
```

### Remember
- ⚠️ **Avoid `from module import *`** (it hides where names come from).
- `import` runs the file **once**; later imports reuse it.
- ⚠️ `print` inside a module function shows text; use `return` so other code can use the value.

---

## 2. `if __name__ == "__main__":`

### What it is
> **Story.** A file can be used in two ways: **run directly** (`python helpers.py`) or **imported** by another file. You usually want "demo code" to run only in the first case.

- Python sets `__name__` to `"__main__"` when the file is **run directly**.
- When the file is **imported**, `__name__` is the module's name (`"helpers"`).

### Syntax
```
def main():
    ...

if __name__ == "__main__":
    main()
```

### Example
```text
# helpers.py
def greet(name):
    return f"Hello {name}"

if __name__ == "__main__":
    print(greet("test"))
```
```text
python helpers.py          -> prints: Hello test          (run directly)
import helpers             -> prints nothing              (imported)
```
- Java comparison: this is Python's version of `public static void main`.

---

## 3. How Python finds a module (`sys.path`)

### What it is
- On `import x`, Python searches a list of folders in order: **the script's folder → installed packages (`site-packages`) → standard library**.
- That list is `sys.path`.

```python
import sys
print(type(sys.path))           # <class 'list'>
print(sys.prefix != sys.base_prefix)   # True only when you are inside a venv
```

### Two common problems
| Problem | Reason and fix |
|---|---|
| `ModuleNotFoundError: No module named 'helpers'` | The file is not in a searched folder. Run from the right folder, or make a package. |
| Your file named `random.py` or `math.py` breaks imports | Your file **shadows** the real library. **Never name a file after a library.** |

---

## 4. Package

### What it is
- A **folder** containing modules, usually with an `__init__.py` file.
- `__init__.py` runs on import. It can be empty, or **re-export** names for easy use.

### Layout
```text
project/
├── main.py
└── textkit/               <- the package
    ├── __init__.py
    ├── clean.py
    └── split.py
```

### Files
```text
# textkit/clean.py
def clean_text(text):
    return " ".join(text.lower().split())
```
```text
# textkit/split.py
def first_words(text, n):
    return text.split()[:n]
```
```text
# textkit/__init__.py        (re-export: short import path)
from .clean import clean_text
from .split import first_words
```
```text
# main.py
from textkit import clean_text, first_words

t = clean_text("  Hello   WORLD  today ")
print(t)                         # hello world today
print(first_words(t, 2))         # ['hello', 'world']
```

### 4.1 Absolute vs relative imports
- **Absolute:** `from textkit.clean import clean_text` (works from anywhere in the project).
- **Relative:** `from .clean import clean_text` (`.` = this package, `..` = parent). Works **only inside a package**.
- ⚠️ `attempted relative import with no known parent package` = you ran a package file directly. Run `python main.py` from the project root instead.
- ⚠️ `module 'textkit' has no attribute 'clean_text'` = `__init__.py` does not re-export it.

### 4.2 More import forms and tools
```text
import textkit.clean                  # use: textkit.clean.clean_text(...)
from textkit import clean             # use: clean.clean_text(...)
from textkit.clean import clean_text  # use: clean_text(...)
```
```python
import math
print(dir(math)[-3:])                 # last 3 names inside the module (dir lists contents)
print(math.__name__)                  # math
help(math.sqrt)                       # shows the docstring
```
- `__all__ = ["clean_text"]` in a module decides what `from module import *` brings (rarely needed).
- **Run a module as a script:** `python -m textkit.clean` (runs it **as part of the package**, so relative imports work).

### 4.3 ⚠️ Circular import
> `a.py` imports `b.py`, and `b.py` imports `a.py`: each waits for the other, and Python raises `ImportError ... partially initialized module`.
- **Fix:** move the shared code into a third module, or import **inside the function** that needs it.

### 4.4 ⚠️ Notebook keeps the old module
- A notebook imports a module **once**. If you edit `helpers.py`, the notebook still uses the old copy.
- **Fix:** restart the kernel, or run:
```python
import importlib, math          # use your own module name instead of math
importlib.reload(math)
```

---

## 5. pip: the package installer

### What it is
- `pip` downloads third-party packages from **PyPI** (the online store of Python libraries).

### Syntax
```powershell
python -m pip install requests            # install
python -m pip install requests==2.31.0    # exact version
python -m pip install -U requests         # upgrade
python -m pip uninstall requests          # remove
python -m pip list                        # what is installed
python -m pip show requests               # details of one package
python -m pip list --outdated             # which packages have newer versions
python -m pip install -e .                # "editable" install of YOUR project (needs pyproject.toml)
python -m pip install pandas numpy        # several at once
```
- `pip install -e .` makes your own package importable from anywhere in the venv, and edits show up without reinstalling.
- **uv** is a newer, much faster tool (`uv venv`, `uv pip install ...`). Same ideas as pip; know the name.

### Remember
- Prefer **`python -m pip`** over `pip`: it uses the Python you meant.
- Install **inside a virtual environment** (next section), not globally.
- The **import name** can differ from the pip name: `pip install scikit-learn` → `import sklearn`.

---

## 6. Virtual environment (venv)

### What it is
> **Story.** Each project gets its **own private kitchen** (a copy of Python with its own libraries). Project A can use Pandas 1.5 while project B uses 2.2, and nothing clashes.

### Syntax
```powershell
python -m venv .venv                  # create (once per project)
.venv\Scripts\Activate.ps1            # activate: prompt shows (.venv)
deactivate                            # leave
where.exe python                      # first line should end with .venv\Scripts\python.exe
```

### Step by step
```text
1. open project folder in VS Code terminal
2. python -m venv .venv
3. .venv\Scripts\Activate.ps1           -> prompt shows (.venv)
4. python -m pip install requests
5. python main.py                       -> uses the venv's libraries
```

### Notebook in VS Code
- Pick the **`.venv` kernel** (top right shows `.venv (3.x)`), otherwise terminal installs are invisible to the notebook.
- A notebook needs only **`ipykernel`**, not the whole `jupyter`.

### Windows problems and fixes
| Problem | Fix |
|---|---|
| `Activate.ps1` is blocked | Run once: `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned` |
| A library tries to compile and fails (e.g. PyYAML) | No ready-made **wheel** for your Python version. Use `pip install --only-binary :all: <pkg>` or a venv with Python 3.12 / 3.13. |
| `An Application Control policy has blocked this file` | Windows blocked a file made while compiling. Use wheels and install only what you need. |

---

## 7. Project files: what to record

### 7.1 `requirements.txt` (the shopping list)
```
package                 # any version
package==1.2.3          # exactly this
package>=1.2            # at least this
package~=1.2            # compatible (1.2 up to below 2.0)
```
```powershell
pip freeze > requirements.txt          # save installed packages
pip install -r requirements.txt        # rebuild elsewhere
```
- `pip freeze` lists **everything, including hidden dependencies**. In real projects keep only your **direct** packages (`requests`, `fastapi`).

### 7.2 `pyproject.toml` (modern project file)
```toml
[project]
name = "textkit"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = ["requests>=2.30"]
```
- `requirements.txt` = simple list. `pyproject.toml` = full project description (used by uv, poetry).

### 7.3 `.gitignore`, `.venv` vs `.env`
```
.venv/
__pycache__/
.ipynb_checkpoints/
.env
```
| File | What it is | Commit to Git? |
|---|---|---|
| `.venv/` | big, machine-specific folder, rebuildable | **No** |
| `.env` | **secrets** (API keys, passwords) | **No** |
| `requirements.txt` | package list | **Yes** |

- If a secret is ever committed, treat it as leaked and replace it.

### 7.4 Rebuild test (what servers and Docker do)
```powershell
python -m venv .venv_test
.venv_test\Scripts\Activate.ps1
pip install -r requirements.txt
python main.py                           # prove it runs
deactivate
Remove-Item -Recurse -Force .venv_test
```

---

## 8. Typical project layout
```text
my_project/
├── .venv/               (not committed)
├── .gitignore
├── .env                 (not committed)
├── requirements.txt
├── README.md
├── main.py
└── textkit/
    ├── __init__.py
    ├── clean.py
    └── split.py
```

---

## 🧠 Quick Revision
- **Module** = one `.py` file; **package** = folder (with `__init__.py`); **library** = package for others.
- Import: `import x`, `import x as y`, `from x import a`; never write `.py`; avoid `*`.
- `if __name__ == "__main__":` runs code only when the file is run directly.
- Python searches `sys.path`; never name your file like a library (`random.py`).
- Relative import (`from .clean import ...`) works only inside a package; run from the project root.
- `python -m pip install / uninstall / list / show`; import name may differ from pip name.
- **venv:** `python -m venv .venv` → `.venv\Scripts\Activate.ps1` → install → `deactivate`.
- `requirements.txt` (list, commit it), `pyproject.toml` (project description), `.gitignore` (hide `.venv`, `.env`, `__pycache__`).
- **Next:** 06 OOP: classes and objects (Python vs Java).