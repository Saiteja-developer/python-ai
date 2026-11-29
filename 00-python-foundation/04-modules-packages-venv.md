# 04 — Modules, Packages, pip and Virtual Environments

> Phase 0 · Python foundation. Every real project is **many files plus many installed libraries**. This file shows how they fit together.
> Running example: a small package, `textkit`, that **cleans and cuts text**. Commands are for **Windows PowerShell**.
> `🎯 Interview:` = remember for interviews. `⚠️ Common confusion:` = where beginners get stuck.

---

## 1. Module

### 1.1 Definition
A **module** is **one `.py` file** holding functions, variables and classes that other files can reuse. A **package** is a **folder of modules** (section 4). A **library** is a package written for others to use.

### 1.2 Important points and syntax
- **File name:** `helpers.py`. **Module name** (in an import): `helpers`. **Never write `.py` in an import.**
- Three kinds: **standard library** (`os`, `json`, `collections`), **third-party** (installed with pip: `requests`, `pandas`), **your own** files.
- PEP 8: **imports at the top**, in three groups (standard library, third-party, your own), a blank line between groups.
```
import module_name                       # use: module_name.item
import module_name as alias              # use: alias.item
from module_name import name1, name2     # use: name1
from module_name import name as alias
from package.module import name          # a dot means "inside"
from module_name import *                # avoid: you cannot see where names came from
```
```python
import math                  # math.sqrt(16)  ->  4.0
import math as m             # m.sqrt(16)     ->  4.0
from math import sqrt, pi    # sqrt(16) -> 4.0 ;  round(pi, 2) -> 3.14
from os import path as p     # a name inside a package, renamed
p.join("a", "b")             # 'a/b'  (Windows: 'a\\b')
p.basename("/a/b/c.txt")     # 'c.txt'
p.splitext("c.txt")          # ('c', '.txt')
```

### 1.3 Example
```python
# helpers.py
print("helpers is loading")
PI = 3.14159

def hello(name):
    return f"Hello {name}"
```
```python
# notebook, same folder
import helpers
print(helpers.hello("Ann"), helpers.PI)
# helpers is loading
# Hello Ann 3.14159
```

### 1.4 What happens on `import`
1. Python **finds** the file (section 3).
2. It **runs the whole file once**, top to bottom (that is why "helpers is loading" printed).
3. It saves the module in a cache (`sys.modules`).
4. Later imports **reuse the cache**; the file does not run again.
```python
import sys
import helpers
"helpers" in sys.modules              # True     cached
import helpers                        # prints nothing: cached module reused
```
**Notebook consequence:** if you edit `helpers.py` and import again in the same kernel, you get the **old cached version**. Fix: restart the kernel, or:
```python
import importlib
importlib.reload(helpers)
%load_ext autoreload      # notebook "magic": auto-reload before every cell
%autoreload 2
```
**Importing runs code**, so import only modules you trust. Import heavy libraries (Pandas, PyTorch) once at the top, not inside loops.

### 1.5 ⚠️ Common confusion: `import helpers.py`
```python
import helpers.py as helper
# ModuleNotFoundError: No module named 'helpers.py'; 'helpers' is not a package
```
**A dot in an import means "inside a package".** Python read it as "module `py` inside package `helpers`". It **did find** `helpers` (a single file), saw it is not a package, and gave up. **Fix:** `import helpers as helper`.

### 1.6 ⚠️ Common confusion: `print` vs `return` in a module function
If `hello` does `print("My name:", name)` instead of `return`, then `print(helper.hello("Ann"), helper.PI)` shows `My name: Ann` then `None 3.14159`. The function printed, then returned `None`. (Topic 03, section 1.2.)

---

## 2. `if __name__ == "__main__":`

### 2.1 Definition and syntax
Every module has a built-in variable `__name__`.

| How the file is used | `__name__` is | Does the guarded block run? |
|---|---|---|
| Run directly: `python helpers.py` | `"__main__"` | Yes |
| Imported: `import helpers` | `"helpers"` | No |
```
if __name__ == "__main__":
    ...code that runs only when this file is run directly...
```

### 2.2 Example
```python
# helpers.py
def hello(name):
    return f"Hello {name}"

print("__name__ is", __name__)

if __name__ == "__main__":
    print(hello("test"))
```
`python helpers.py` → `__name__ is __main__` then `Hello test`. `import helpers` → only `__name__ is helpers`.

**Important points**
- One file works as **both** a script and a module, so demo code or a server start does not run by accident on import.
- If `import main` **prints nothing**, the guard did its job.
- Almost every runnable script and FastAPI entry file has this guard.

🎯 **Interview:** it runs the block only when the file is run directly, not when imported.

---

## 3. How Python finds a module: `sys.path`

### 3.1 Definition and syntax
`sys.path` is the **list of folders** Python searches, in order:
1. The folder of the script you ran (for a notebook: the notebook's folder).
2. `PYTHONPATH` folders (rarely used).
3. The standard library.
4. `site-packages`: where `pip install` puts libraries (inside `.venv`).

Nothing matches → **`ModuleNotFoundError`**.
```
import sys
sys.path                        # folders searched
sys.path.append(r"C:\folder")   # add one for this session
sys.modules                     # modules already imported
```
```python
import sys, os
print(sys.executable)      # the Python that is running
print(sys.path)            # folders searched
print(os.getcwd())         # the folder the notebook runs in
print(os.listdir())        # files in that folder
```
Example output (yours differs): `C:\Users\you\track-2\practice\.venv\Scripts\python.exe`, then a list like `['...\\00-python-foundation', '...\\Lib', '...\\.venv\\Lib\\site-packages']`.

### 3.2 ⚠️ Common confusion: `ModuleNotFoundError` for your own file
Usually the file is **not in the folder the notebook runs in**. Python does **not** look in the parent folder. Check `os.getcwd()` and `os.listdir()`. Fixes, best first:
1. Put the module in the **same folder** as the notebook or script.
2. Make it part of a **package** inside that folder.
3. Quick workaround: `sys.path.append(r"C:\path\to\folder")` (that session only).

Two messages, two meanings: `No module named 'helpers'` → **not found**. `No module named 'helpers.py'; 'helpers' is not a package` → **found**, but your import has `.py` in it.

### 3.3 Shadowing: never name a file after a library
Your own folder is searched **first**. A file named `random.py`, `math.py` or `pandas.py` is imported **instead of the real library** (`AttributeError: module 'random' has no attribute 'randint'`). It is about search order, not reserved words.

🎯 **Interview:** why not name your file `random.py`? It shadows the standard library because the script's folder is searched first.

---

## 4. Package

### 4.1 Definition
A **package** is a **folder of modules**, normally with an **`__init__.py`**. A module is **one file**; a package is **a folder of modules**. A dot means "inside": `textkit.clean` is module `clean` inside package `textkit`.
```
textkit\
├── __init__.py       <- marks the folder as a package; runs when the package is imported
├── clean.py
└── split.py
```
```python
import textkit.clean                       # module, as a path
textkit.clean.clean_text("  A  B ")        # 'a b'
from textkit import clean                  # module, by name
from textkit.split import chunk_text       # one function from one module
chunk_text("abcdef", 4)                    # ['abcd', 'ef']
```

### 4.2 Example: the `textkit` package
```
# inside __init__.py (re-export):     from .module_a import function_a
# in another file:                    from package_name import function_a
```
```python
# textkit/clean.py
def clean_text(text):
    """Lowercase the text and collapse extra spaces."""
    return " ".join(text.lower().split())
```
```python
# textkit/split.py
def split_words(text):
    return text.split()

def chunk_text(text, size):
    """Cut text into pieces of at most `size` characters."""
    return [text[i:i + size] for i in range(0, len(text), size)]
```
```python
# textkit/__init__.py
from .clean import clean_text
from .split import split_words, chunk_text
```
```python
# main.py  (next to the textkit folder)
from textkit import clean_text, split_words, chunk_text

def main():
    cleaned = clean_text("  Apple   PIE   is   very   GOOD  ")
    print(split_words(cleaned))              # ['apple', 'pie', 'is', 'very', 'good']
    for chunk in chunk_text(cleaned, 10):
        print(repr(chunk))                   # 'apple pie ' / 'is very go' / 'od'

if __name__ == "__main__":
    main()
```
Run `python main.py`. The cutter splits "good" in the middle (`go` / `od`): the weakness of **fixed-size cutting**. Later, AI text splitters cut on sentences and add **overlap**.

### 4.3 ⚠️ Common confusion: `module 'textkit' has no attribute 'clean_text'`
**`import textkit` runs only `__init__.py`.** It does **not** import the other files automatically. **Fix:** re-export names in `__init__.py`, or `from textkit.clean import clean_text`.

### 4.4 Absolute vs relative imports
```
from package.module import name        # absolute (recommended)
from .module import name               # relative: same package (one dot)
from ..module import name              # relative: parent package (two dots)
python -m package.module               # run a module inside a package (terminal)
```
```
app\
├── __init__.py
├── main.py
├── utils\
│   ├── __init__.py
│   └── text.py       # inside: "from . import x" = app.utils ; "from .. import other" = app
└── other.py
```

### 4.5 ⚠️ Common confusion: `attempted relative import with no known parent package`
Appears when you **run** a package file directly. A relative import means "from the package this file belongs to", but a file **run directly** is a loose script (`__name__ == "__main__"`) with **no parent package**. When **imported**, Python knows its package.

**Rule:** run **entry scripts** (`main.py`). Package files are only **imported**. If you must run one: `python -m textkit.clean` from the parent folder.

**Circular imports:** A imports B and B imports A → failure or a half-loaded module. Fix: move shared code into a third module, or import inside a function.

🎯 **Interview:** module vs package; absolute vs relative imports; what `__init__.py` does (marks the package, runs on import, can re-export names).

---

## 5. pip: the package installer

### 5.1 Definition and syntax
**PyPI** is the online index of Python libraries. **pip** downloads from it and installs into the **current environment**.
```
python -m pip install <package>
python -m pip install <package>==<version>        # exact (a "pin")
python -m pip install "<package>>=<version>"      # at least
python -m pip install -U <package>                # upgrade
python -m pip install -r <file>                   # from a requirements file
python -m pip uninstall <package>
python -m pip list  |  show <package>  |  freeze
python -m pip freeze > requirements.txt           # save to a file
pip install --only-binary :all: <package>         # ready-made binaries only; never compile
```
```powershell
python -m pip install requests      # Successfully installed certifi-... idna-... requests-2.34.2 urllib3-...
pip show requests                   # Name, Version: 2.34.2, Requires: certifi, charset-normalizer, idna, urllib3
pip list                            # Package / Version table of everything installed
pip freeze                          # requests==2.34.2   ipykernel==7.4.0
pip install "requests>=2.30"        # at least this version
pip uninstall requests              # asks y/n, then removes it
```
```python
import requests
requests.__version__               # '2.34.2'
```

### 5.2 Important points
- **Use `python -m pip ...`**, so pip belongs to the Python you are running.
- A library needs other libraries, called **dependencies**; pip installs them for you.
- Versions: `==2.34.2` exact (**pin**), `>=2.30` at least, `~=2.30` compatible (2.30 or newer, below 3.0).
- **Security:** **installing a package runs code.** Install trusted packages, check spelling (look-alikes such as `reqeusts` exist), and pin versions.

---

## 6. Virtual environment (venv)

### 6.1 Definition and syntax
A **virtual environment** is a **private copy of Python with its own libraries, one per project**. Project A can use Pandas 1.5 while B uses 2.2. (A separate kitchen for each project.)
```powershell
python -m venv .venv                  # create it
.venv\Scripts\Activate.ps1            # activate; the prompt shows (.venv)
deactivate                            # leave it
where.exe python                      # first line should be ...\.venv\Scripts\python.exe
python -m pip --version               # should say it is from ...\.venv\Lib\site-packages
```
While active, `python` and `pip` are the ones **inside `.venv`**. Two venvs are separate: `pip install requests` in `.venv_a`, then in `.venv_b` `pip list` shows only pip itself.

### 6.2 Notebook kernel
In VS Code the notebook must use the `.venv` kernel (top right shows `.venv (3.x)`), otherwise terminal installs are invisible to it. Notebooks need only **`ipykernel`**, not the full `jupyter`.

### 6.3 ⚠️ Common confusion: "is my notebook really inside the venv?"
`sys.path` may show `...\AppData\Local\Programs\Python\...`. That is **normal**: a venv shares the base Python's **standard library**. Reliable check:
```python
import sys
print(sys.prefix != sys.base_prefix)    # True means you ARE inside a venv
print(sys.prefix)                       # contains ...\.venv
```

### 6.4 Windows problems seen, and fixes
| Problem | Cause and fix |
|---|---|
| `Activate.ps1` is blocked. | PowerShell's execution policy. Run once: `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`. |
| A library tries to **compile from source** and fails (e.g. PyYAML). | There is no ready-made binary (**wheel**) for your Python version (common with very new versions like 3.15). Use `pip install --only-binary :all: <pkg>`, or a second venv with Python 3.12 or 3.13. |
| `An Application Control policy has blocked this file`. | Windows (Smart App Control) blocked an unsigned file made during compiling. Use wheels, and install only what you need (`ipykernel`, not `jupyter`). |

---

## 7. Recording what the project needs

### 7.1 requirements.txt
A plain list of packages so anyone can rebuild your environment (one per line):
```
package                 # any version
package==1.2.3          # exactly this
package>=1.2            # at least this
package~=1.2            # compatible (1.2 or newer, below 2.0)
```
```powershell
pip freeze > requirements.txt          # save what is installed now
pip install -r requirements.txt        # rebuild it elsewhere
```
**⚠️ Common confusion:** `pip freeze` lists **everything, including dependencies of dependencies** (`certifi`, `idna`, `tornado`...). Fine for exact reproduction. In real projects list **only direct dependencies** (`requests`, `pandas`, `fastapi`). Notebook tools like `ipykernel` often go in `requirements-dev.txt`.

### 7.2 pyproject.toml
The modern project file (TOML = a simple settings format): name, Python version, dependencies. Tools like **uv** and **poetry** use it.
```toml
[project]
name = "textkit"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = ["requests>=2.30"]

[project.optional-dependencies]
dev = ["pytest", "ipykernel"]
```
For now: `requirements.txt` = simple list, `pyproject.toml` = full project description.

### 7.3 .gitignore, `.venv` vs `.env`
```
.venv/
__pycache__/
.ipynb_checkpoints/
.env
```
- **Never commit `.venv`.** Not confidential, but a huge PC-specific folder, **rebuildable** from `requirements.txt`. Commit that instead.
- **Never commit `.env`.** It holds **secrets** (API keys, passwords). A different thing from `.venv`: a common mix-up. If a secret is committed, treat it as leaked and replace it.
- `__pycache__` holds compiled copies Python makes to start faster. Never edit it.

🎯 **Interview:** why not commit `.venv`? Large, machine-specific, rebuildable. `requirements.txt` vs `pyproject.toml`? Simple list vs full description. `pip freeze`? Everything installed with exact versions, including indirect ones.

### 7.4 Rebuild an environment from a file (practice for servers and Docker)
```powershell
python -m venv .venv_test
.venv_test\Scripts\Activate.ps1
pip install -r requirements.txt
python main.py                           # prove it runs
deactivate
Remove-Item -Recurse -Force .venv_test   # delete the test environment
```

---

## 8. A typical project layout
```
my-project\
├── .venv\                 (never committed)
├── .env                   (secrets; never committed)
├── .gitignore
├── requirements.txt       (or pyproject.toml)
├── README.md
├── src\app\               (__init__.py, main.py, utils.py)
└── tests\                 (test_utils.py)
```
- FastAPI projects are packages like this (`app/main.py`, `app/routers/`, `app/models/`).
- AI projects later split work into modules (`cleaning.py`, `embeddings.py`, `search.py`) so **each part can be tested and replaced**.
- With a `src\` layout, run `pip install -e .` once ("editable": links your package into the environment so `import app` works anywhere and edits apply at once).

---

## 9. Patterns to remember

**Pattern 1: start a new project.**
```powershell
mkdir my-project; cd my-project
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install <what you need>
pip freeze > requirements.txt
```
Then add `.gitignore` (`.venv/`, `.env`, `__pycache__/`), `README.md`, and a first package folder with `__init__.py`.

**Pattern 2: package skeleton.** `__init__.py` re-exports public names, **one job per module file**, and `main.py` is the entry point with `if __name__ == "__main__": main()`.

**Pattern 3: debug an import error.**
| Error message | Check this first |
|---|---|
| `No module named 'x'` (a library) | Is the right venv active? `python -m pip show x`. Install it. |
| `No module named 'x'` (your file) | Is `x.py` where the code runs? Check `os.getcwd()` and `os.listdir()`. |
| `No module named 'x.py'; 'x' is not a package` | Remove `.py` from the import. |
| `module 'x' has no attribute 'f'` | Empty `__init__.py`? File shadows a library (`random.py`)? Old cached import: restart or reload. |
| `relative import with no known parent package` | You ran a package file directly. Run `main.py` or `python -m package.module`. |
| Nothing prints after `import main` | The `__name__` guard did its job. |
| Works in terminal, fails in notebook | Wrong kernel. Select the `.venv` kernel. |

**Pattern 4: share a project.** `pip freeze > requirements.txt` on one machine; new venv plus `pip install -r requirements.txt` on the other.

---

## 10. Use this when building (project guide)
A small **student report** program can use:
```
student-report\
├── .venv\  .env  .gitignore  requirements.txt  README.md
├── src\report\   (__init__.py, cleaning.py, stats.py, output.py)
├── tests\
└── main.py       # runs everything, guarded by __name__
```
- **One file = one job.** Run `pip install -e .` (needs `pyproject.toml`) so `import report` works anywhere.
- Install only what you use, pin versions, commit `requirements.txt`. The same layout works for FastAPI (add `routers\`, `models\`).

**Checklist:** venv created and active, kernel selected, `.gitignore` written (with `.env`), dependencies recorded, one module per job, entry file with the `__name__` guard.

---

## 🧠 Quick Revision
- **Module** = one `.py` file. **Package** = folder of modules with `__init__.py`. **Never write `.py` in an import.**
- **Import runs the file once** and caches it. After editing, reload or restart the kernel.
- **`__name__` is `"__main__"` only when run directly**; the guard keeps demo code from running on import.
- `sys.path` order: script folder → PYTHONPATH → standard library → site-packages. **Your folder comes first, so a file named like a library shadows it.**
- **`import pkg` runs only `__init__.py`**: re-export with `from .module import name`. **Relative imports only work when imported**: run `main.py`, or `python -m pkg.module`.
- pip: `python -m pip install / list / show / freeze`; `-r requirements.txt` rebuilds.
- venv: `python -m venv .venv`, `.venv\Scripts\Activate.ps1`, `deactivate`. **One per project.** Check `sys.prefix != sys.base_prefix`.
- Very new Python may lack wheels: `--only-binary :all:` or Python 3.12/3.13. Install `ipykernel`, not `jupyter`.
- Commit `requirements.txt` / `pyproject.toml` and `.gitignore`. **Never commit `.venv`** (huge, rebuildable) **or `.env`** (secrets).
- Importing and installing both run code: **trust sources, pin versions.**