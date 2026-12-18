
# Find Files in a Project Tree

**Lab:** `l1-find-files`  
**Topic:** Linux System Administration — `find`  
**Result:** 100/100 — 4/4 tests passed

## 1. Objective

Extract `projet.tar.gz` and use `find` to locate three groups of files:

1. `logs.txt` — every `*.log` path under `projet/`.
2. `gros.txt` — regular files larger than 1000 bytes.
3. `prives.txt` — regular files with permissions exactly `600`.

The archive must be extracted using `tar xpzf` to preserve its permissions.

## 2. Extract the Archive

```bash
tar xpzf projet.tar.gz
```

Options:
- `x` — extract files.
- `p` — preserve archived permissions.
- `z` — decompress gzip data.
- `f` — specify the archive file.

The extraction created the `projet/` directory.

## 3. Find Log Files

```bash
find projet/ -name '*.log' > logs.txt
```

Explanation:
- `find projet/` searches recursively under `projet/`.
- `-name '*.log'` matches filenames ending in `.log`.
- `>` redirects the results into `logs.txt`.

Results:

```text
projet/var/log/access.log
projet/var/log/error.log
projet/var/log/old/archive.log
```

## 4. Find Large Regular Files

```bash
find projet/ -type f -size +1000c > gros.txt
```

Explanation:
- `-type f` selects regular files only.
- `-size +1000c` selects files larger than 1000 bytes.
- `c` represents bytes.
- `>` saves the results into `gros.txt`.

Results:

```text
projet/var/log/access.log
projet/var/log/old/archive.log
projet/app/server.py
```

## 5. Find Files with Exact Permissions

```bash
find projet/ -type f -perm 600 > prives.txt
```

Explanation:
- `-type f` selects regular files only.
- `-perm 600` matches the exact permission mode `600`.
- `>` saves the results into `prives.txt`.

Results:

```text
projet/secrets.key
projet/app/config.conf
```

Permission `600` means:
- Owner: read and write.
- Group: no permissions.
- Others: no permissions.

## 6. Validation

```bash
dsoxlab check
```

Result:

```text
✔ test_functional.py::test_archive_extracted
✔ test_functional.py::test_logs
✔ test_functional.py::test_gros
✔ test_functional.py::test_prives

100 / 100 pts
4/4 tests passed
All tests passed.
```

## 7. Important Commands

| Command / Option | Purpose |
|---|---|
| `find projet/` | Search recursively |
| `-name '*.log'` | Match filenames |
| `-type f` | Select regular files |
| `-size +1000c` | Files larger than 1000 bytes |
| `-perm 600` | Exact permission mode |
| `>` | Redirect output into a file |
| `head file.txt` | Display the first lines |

## 8. Mistakes and Important Notes

- Quote wildcard patterns such as `'*.log'` to prevent shell expansion.
- Use `-type f` when the task asks specifically for regular files.
- `+1000c` means strictly greater than 1000 bytes.
- `-perm 600` checks the exact permission mode.
- Use `tar xpzf` when the original archive permissions must be preserved.

## 9. Final Status

The archive was extracted successfully. All three result files were generated using `find`.

The lab checker accepted all required files:

**100/100 points — 4/4 tests passed.**
