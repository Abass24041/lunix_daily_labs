# Linux System Administration — Managing Files and Directories

## 1. Core Commands

### `mkdir` — Create directories

Creates directories.

```bash
mkdir project
```

Create multiple nested directories:

```bash
mkdir -p projet/src projet/tests projet/docs projet/config
```

- `-p`: Creates parent directories when needed and does not report an error if they already exist.

### `touch` — Create empty files

Creates an empty file if it does not exist.

```bash
touch projet/src/app.py
```

Create multiple files:

```bash
touch projet/src/app.py projet/src/utils.py
```

### `cp` — Copy files and directories

Copies files or directories without removing the original.

```bash
cp source.txt destination.txt
```

Important options:

| Option | Purpose |
|---|---|
| `-r` | Copy directories recursively |
| `-p` | Preserve permissions, timestamps and owner when permitted |
| `-a` | Archive copy; preserves more attributes |
| `-i` | Ask before overwriting |
| `-v` | Show copied files |

Example:

```bash
cp -a /etc/nginx/ /tmp/nginx-backup/
```

Use `cp -a` when you need a faithful backup of a directory.

### `mv` — Move or rename files and directories

Moves a file or directory to another location, or renames it.

Move:

```bash
mv file.txt /tmp/
```

Rename:

```bash
mv old-name.txt new-name.txt
```

Move a directory:

```bash
mv project/ /tmp/
```

Important options:

| Option | Purpose |
|---|---|
| `-i` | Ask before overwriting |
| `-n` | Do not overwrite an existing destination |
| `-v` | Show the operation |

**Important:** `mv` does not need `-r` to move directories. It handles directories and their contents directly.

## 2. Important Differences

| Command | Purpose | Original remains? |
|---|---|---|
| `mkdir` | Create directories | Not applicable |
| `touch` | Create empty files or update timestamps | Existing file remains |
| `cp` | Copy files/directories | Yes |
| `mv` | Move or rename files/directories | No, when moved to another location |

## 3. Directory Structure

A project should have a clear directory structure.

Example:

```text
projet/
├── src/
│   ├── app.py
│   └── utils.py
├── tests/
│   └── test_app.py
├── docs/
│   └── README.txt
└── config/
    └── settings.conf
```

Typical organization:

- `src/`: Application source code.
- `tests/`: Tests.
- `docs/`: Documentation.
- `config/`: Configuration files.

## 4. Verification Commands

Always verify your work after creating or moving files.

```bash
pwd
```
Shows the current working directory.

```bash
ls -la
```
Lists files, including hidden files, with details.

```bash
ls -R
```
Displays the directory tree recursively.

```bash
find projet/ -type f
```
Lists files inside the project directory.

## 5. Practical Lab — l1-navigate-filesystem

### Mission

Build the required project directory structure using shell commands:

- `mkdir`
- `touch`
- `cp`
- `mv`

### Problem encountered

I initially created:

```text
project/
```

But the lab required:

```text
projet/
```

The validator could not find the required paths because the directory name was incorrect.

### Solution

```bash
mv project/ projet/
```

Then I checked the result:

```bash
ls
dsoxlab check
```

Result: **100/100 — 10/10 tests passed.**

### Mistakes and lessons learned

1. **Exact paths matter:** A file with the correct name in the wrong directory does not satisfy the requirement.
2. **Names matter:** `project` and `projet` are different directory names.
3. **`mv` does not need `-r`:** My attempt with `mv -r` failed because `-r` is not a valid option for this operation.
4. **Check your working directory:** Use `pwd` before creating files to avoid creating them in the wrong location.
5. **Verify before validation:** Use `ls -R` to inspect the complete directory structure.

## 6. Knowledge to Remember

**Memorize:**
- `mkdir -p`: Create nested directories.
- `touch`: Create empty files.
- `cp -r`: Copy directories recursively.
- `cp -a`: Create an archive-style copy.
- `mv`: Move or rename files and directories.
- `mv -i`: Ask before overwriting.
- `mv -n`: Prevent overwriting.

**Understand:**
- The difference between copying and moving.
- Why directory names and exact paths matter.
- Why `mv` does not require recursive mode.
- Why checking the current directory prevents mistakes.

**Look up when needed:** Less common options and detailed metadata-preservation behavior.

---

**Professional administration habit:** Before modifying important configuration files, create a backup with `cp -a` when appropriate. Before moving or replacing files, verify the source and destination paths.
