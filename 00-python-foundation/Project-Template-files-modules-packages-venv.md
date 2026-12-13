# Project Template: Files, Folders, Modules, Packages and venv (show-once version)

> **Purpose:** one small working project that shows **how files talk to each other**, **how to create / read / write / copy / move / delete files and folders**, **how paths work**, and **how to manage packages with venv**.
> This is a **preview**. Full file handling and error handling come in Topic 08. Keep it, or drop it later.
> Every code block below was **run as one project** and the outputs are the real ones.

---

## 1. The project layout

```text
file_demo/
├── .venv/                  <- private Python + libraries (not committed)
├── .gitignore
├── requirements.txt        <- list of installed libraries
├── README.md
├── config.py               <- settings (names, constants)
├── main.py                 <- the file you RUN
├── app/                    <- a PACKAGE (folder of modules)
│   ├── __init__.py         <- makes it a package + short imports
│   ├── paths.py            <- all folder paths in ONE place
│   ├── file_ops.py         <- create / read / write / copy / move / delete
│   └── text_utils.py       <- small helper functions
└── data/
    ├── input/              <- files we read
    └── output/             <- files we create
```

**Who imports whom**
```text
main.py ──► app/__init__.py ──► app/file_ops.py
   │                      └──► app/text_utils.py
   ├──► app/paths.py     (folder locations)
   └──► config.py        (settings)

Rule: main.py uses everything. The helper files never import main.py.
```

---

## 2. Paths: how a program finds a file (the "address")

### What it is
- A **path** is the address of a file or folder on your computer.
- **Absolute path:** full address from the drive: `C:\Users\Veeraj\file_demo\data\input\a.txt`.
- **Relative path:** address from where the program **is running now**: `data/input/a.txt`.
- ⚠️ A relative path **changes meaning** if you run the program from another folder, and that is the number one cause of `FileNotFoundError`.
- A **URL** (`https://site.com/a.pdf`) is an address on the internet; a **path** is an address on your computer. Different things.

### The safe way: build paths from the file's own location
> **Story.** Do not say "look in the folder I am standing in". Say "look next to **this code file**". It then works from any folder.

### Syntax (`pathlib`, the modern tool)
```
from pathlib import Path
Path("data") / "input" / "a.txt"        # join with /  (works on Windows and Mac)
Path(__file__).resolve().parent         # folder of the current code file
p.name  p.stem  p.suffix  p.parent      # parts of a path
p.exists()  p.is_file()  p.is_dir()     # checks
p.relative_to(base)                     # shorter path from a base
p.with_suffix(".csv")                   # change the extension
```

### Example
```python
from pathlib import Path

p = Path("data") / "input" / "a.txt"
print(p)                          # data/input/a.txt   (Windows shows data\input\a.txt)
print(p.name, p.stem, p.suffix)   # a.txt a .txt
print(p.parent)                   # data/input
print(p.with_suffix(".csv"))      # data/input/a.csv
print(p.is_absolute())            # False   (relative)
print(p.resolve().is_absolute())  # True    (resolve = make it absolute)
print(Path("data/../data/x.txt").resolve().name)   # x.txt   (".." means one folder up)
```
- `.` = this folder, `..` = the parent folder.
- Use `/` or `Path`, **not** hand-written `"\\"`; on Windows raw strings `r"C:\Users"` also work.
- Older style you will see in other code: `os.path.join("data", "input", "a.txt")`, `os.path.exists(...)`. Same job.

### URL vs path (one example)
```python
from urllib.parse import urlparse
from pathlib import Path

u = urlparse("https://example.com/files/report.pdf?id=5")
print(u.scheme, u.netloc)    # https example.com
print(u.path, u.query)       # /files/report.pdf id=5
print(Path(u.path).name)     # report.pdf     (the file name inside a URL)
```
- Downloading from a URL needs the `requests` library (install it with pip, section 7).

---

## 3. `app/paths.py`: all locations in one place

```python
# app/paths.py
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent.parent   # project root, wherever you run from
DATA_DIR = BASE_DIR / "data"
INPUT_DIR = DATA_DIR / "input"
OUTPUT_DIR = DATA_DIR / "output"


def ensure_folders():
    """Create the folders if they are missing (safe to call many times)."""
    INPUT_DIR.mkdir(parents=True, exist_ok=True)
    OUTPUT_DIR.mkdir(parents=True, exist_ok=True)
```
- `__file__` = this code file; `.parent.parent` = two folders up = project root.
- `mkdir(parents=True, exist_ok=True)` = create all missing folders, and **no error** if it already exists.
- **Rule:** every other file imports `INPUT_DIR` / `OUTPUT_DIR` from here. A folder name then changes in **one** place.

---

## 4. `app/file_ops.py`: create, read, write, copy, move, delete

### Syntax cheat sheet
```
path.write_text(text, encoding="utf-8")      # create or OVERWRITE a file
path.read_text(encoding="utf-8")             # read the whole file as one string

with open(path, mode, encoding="utf-8") as f:    # open, then close automatically
    f.write("text")           # write
    for line in f: ...        # read line by line (best for big files)

modes:  "r" read (default)   "w" write (erases old)   "a" append (adds at end)
        "x" create only if new      add "b" for bytes (images, pdf): "rb", "wb"

path.mkdir(parents=True, exist_ok=True)      # create folder(s)
path.glob("*.txt")                           # find files by pattern
path.unlink()                                # delete a file
shutil.copy(src, dst)    shutil.move(src, dst)    shutil.rmtree(folder)
```
- `with` = "open, do the work, **always close** the file, even if an error happens".

```python
# app/file_ops.py
import json
import shutil
from pathlib import Path


def write_text(path, text):
    path = Path(path)
    path.parent.mkdir(parents=True, exist_ok=True)     # make missing folders
    path.write_text(text, encoding="utf-8")            # create or overwrite


def read_text(path):
    return Path(path).read_text(encoding="utf-8")


def append_line(path, line):
    with open(path, "a", encoding="utf-8") as f:       # "a" = append
        f.write(line + "\n")


def read_lines(path):
    with open(path, encoding="utf-8") as f:
        return [line.strip() for line in f if line.strip()]


def save_json(path, data):
    Path(path).write_text(json.dumps(data, indent=2), encoding="utf-8")


def load_json(path):
    return json.loads(Path(path).read_text(encoding="utf-8"))


def list_files(folder, pattern="*.txt"):
    return sorted(p.name for p in Path(folder).glob(pattern))


def copy_file(src, dst):
    shutil.copy(src, dst)


def move_file(src, dst):
    shutil.move(src, dst)


def delete_file(path):
    path = Path(path)
    if path.exists():
        path.unlink()
        return True
    return False


def delete_folder(path):
    shutil.rmtree(path, ignore_errors=True)            # removes folder + everything inside
```

### What each function does (one line each)
| Function | Job | Safe note |
|---|---|---|
| `write_text` | creates a file (and missing folders); **overwrites** if it exists | old content is lost. |
| `append_line` | adds a line at the end | file is created if missing. |
| `read_lines` | returns a list of non-empty lines | reads line by line, so big files are fine. |
| `save_json` / `load_json` | save and load dicts and lists | the standard format for settings and results. |
| `list_files` | names of files matching a pattern | `"*.txt"`, `"*.csv"`, `"*"`. |
| `copy_file` / `move_file` | copy or move (move also renames) | `move` removes the original. |
| `delete_file` | deletes one file; `True` if it existed | checks `exists()` first, so no error. |
| `delete_folder` | deletes a folder **and everything inside** | ⚠️ **no recycle bin**, it is gone. |

### Remember
- Always pass `encoding="utf-8"`. Without it Windows may use another encoding and break non-English text.
- ⚠️ Mode `"w"` **erases** the file the moment it opens. Use `"a"` to add.
- ⚠️ `FileNotFoundError` = wrong path (check section 2) or the folder does not exist yet.

---

## 5. `app/text_utils.py`, `app/__init__.py`, `config.py`

```python
# app/text_utils.py
def clean_text(text):
    return " ".join(text.lower().split())
```
```python
# app/__init__.py   (re-export, so main.py can write: from app import write_text)
from .file_ops import (write_text, read_text, append_line, read_lines,
                       save_json, load_json, list_files, copy_file,
                       move_file, delete_file, delete_folder)
from .text_utils import clean_text
```
```python
# config.py   (settings live here, not scattered in the code)
APP_NAME = "File Demo"
INPUT_FILE_NAME = "messages.txt"
```
- `from .file_ops import ...` = the dot means "from this same package".
- Real secrets (API keys) never go in `config.py`; they go in `.env` (Topic 11).

---

## 6. `main.py`: the file you run

```python
# main.py
from app import (write_text, read_text, append_line, read_lines, save_json,
                 load_json, list_files, copy_file, move_file, delete_file,
                 delete_folder, clean_text)
from app.paths import INPUT_DIR, OUTPUT_DIR, BASE_DIR, ensure_folders
from config import APP_NAME, INPUT_FILE_NAME


def main():
    print(APP_NAME)
    ensure_folders()

    # 1. create
    src = INPUT_DIR / INPUT_FILE_NAME
    write_text(src, "  Hello   WORLD \nsecond   LINE\n")
    append_line(src, "third line")

    # 2. read
    print(read_lines(src))

    # 3. process and write result in another folder
    cleaned = [clean_text(line) for line in read_lines(src)]
    write_text(OUTPUT_DIR / "clean.txt", "\n".join(cleaned))
    save_json(OUTPUT_DIR / "summary.json", {"lines": len(cleaned), "first": cleaned[0]})
    print(load_json(OUTPUT_DIR / "summary.json"))

    # 4. list, copy, move
    print(list_files(OUTPUT_DIR))
    copy_file(OUTPUT_DIR / "clean.txt", OUTPUT_DIR / "backup.txt")
    move_file(OUTPUT_DIR / "backup.txt", INPUT_DIR / "backup.txt")
    print(list_files(INPUT_DIR))

    # 5. paths: useful facts
    print(src.name, src.suffix, src.stem, src.parent.name)
    print(src.relative_to(BASE_DIR))
    print(src.exists(), (INPUT_DIR / "nope.txt").exists())

    # 6. delete
    print(delete_file(INPUT_DIR / "backup.txt"))
    print(delete_file(INPUT_DIR / "backup.txt"))
    delete_folder(OUTPUT_DIR)
    print(OUTPUT_DIR.exists())


if __name__ == "__main__":
    main()
```

### Run it (from **any** folder, because paths come from `__file__`)
```powershell
python main.py
```
```text
File Demo
['Hello   WORLD', 'second   LINE', 'third line']
{'lines': 3, 'first': 'hello world'}
['clean.txt']
['backup.txt', 'messages.txt']
messages.txt .txt messages input
data/input/messages.txt
True False
True
False
False
```
**What happened (flow)**
```text
ensure_folders()  -> data/input and data/output exist
write + append    -> data/input/messages.txt  (3 lines)
read_lines        -> list of 3 lines
clean + write     -> data/output/clean.txt , data/output/summary.json
copy + move       -> backup.txt moves from output/ to input/
delete_file       -> True (existed), then False (already gone)
delete_folder     -> data/output removed completely
```
- Notice **messages.txt stays** in `data/input` and `output` folder is gone at the end.

---

## 7. More ways to look at files and folders

```python
from pathlib import Path
import os

root = Path("data")
print([str(p) for p in root.rglob("*.txt")])      # every .txt in all sub-folders
for folder, subfolders, files in os.walk(root):   # walk the whole tree
    print(folder, files)
```
- `glob("*.txt")` = this folder only. `rglob("*.txt")` = this folder **and all below**.
- `Path.cwd()` = the folder you are running from. `Path.home()` = your user folder.
- Check before you act: `if path.exists():`, `path.is_file()`, `path.is_dir()`.
- Common errors:

| Error | Meaning | Fix |
|---|---|---|
| `FileNotFoundError` | file or folder is not there | build the path from `__file__`; call `ensure_folders()` first. |
| `PermissionError` | file is open elsewhere (Excel) or is protected | close the other program. |
| `FileExistsError` | `mkdir` on an existing folder, or mode `"x"` | add `exist_ok=True`. |
| `IsADirectoryError` | you tried to open a folder as a file | check `is_file()`. |
| `UnicodeDecodeError` | wrong encoding | use `encoding="utf-8"`. |

---

## 8. Managing packages (venv) for this project

### First time setup (Windows PowerShell, inside `file_demo/`)
```powershell
python -m venv .venv                      # 1. create the private environment
.venv\Scripts\Activate.ps1                # 2. activate (prompt shows (.venv))
python -m pip install requests            # 3. install what you need
python -m pip freeze > requirements.txt   # 4. save the list
python main.py                            # 5. run
deactivate                                # 6. leave when finished
```

### Another computer, or after cloning from GitHub
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt     # rebuilds everything from the list
```

### Everyday package commands
| Job | Command |
|---|---|
| install | `python -m pip install pandas` |
| install an exact version | `python -m pip install pandas==2.2.2` |
| upgrade | `python -m pip install -U pandas` |
| remove | `python -m pip uninstall pandas` |
| see all | `python -m pip list` |
| details of one | `python -m pip show pandas` |
| save list | `python -m pip freeze > requirements.txt` |
| install list | `python -m pip install -r requirements.txt` |

### `.gitignore` (what Git must NOT upload)
```text
.venv/
__pycache__/
.ipynb_checkpoints/
.env
data/output/
```

### `README.md` (minimum)
```text
# File Demo
Small project that creates, reads and deletes files.

## Setup
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt

## Run
python main.py
```

---

## 9. Quick rules to remember
- **One job per file:** `paths.py` (locations), `file_ops.py` (file work), `text_utils.py` (text work), `main.py` (the story).
- **Build paths from `__file__`**, never from the folder you happen to run in.
- Use **`pathlib`** (`Path`, `/`), `with open(..., encoding="utf-8")`, and `mkdir(parents=True, exist_ok=True)`.
- **Create before you write, check before you delete** (`exists()`), and remember `rmtree` has no undo.
- Never name your own file like a library (`random.py`, `json.py`).
- Run files from the project root: `python main.py`.
- Every project gets its own `.venv`, a `requirements.txt`, a `.gitignore` and a `README.md`.
- **Later topics:** 08 adds `try / except` around file work and `with` in depth; 09 adds type hints; 11 adds `.env` and `logging`; 12 is a full project built on this template.