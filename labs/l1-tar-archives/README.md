
# Lab 1 – Tar Archives

## 1. Lab Information

| Field | Details |
|---|---|
| **Category** | Linux System Administration |
| **Topic** | File Archiving and Compression |
| **Level** | Beginner |
| **Environment** | Ubuntu 26.04.1 LTS |
| **Hostname** | 24041-vm-base |
| **Tool** | GNU tar |
| **Status** | Completed |
| **Final Score** | 100/100 |

## 2. Objective

The objective of this lab was to practice creating, inspecting, and extracting archives using `tar`.

The required tasks were:

- Create a gzip-compressed archive named `docs.tar.gz`.
- Generate `liste.txt` containing only the filenames stored in the archive.
- Extract only `rapport.txt` into the `extrait/` directory.
- Create a bzip2-compressed archive named `docs.tar.bz2`.

## 3. Requirements

The working directory contained three files:

```text
config.yaml
notes.txt
rapport.txt
```

The lab required using `tar` for archive operations and `mkdir` to create the extraction directory.

## 4. Tasks and Execution

### Task 1 – Inspect the working directory

**Command:**

```bash
ls
```

**Result:**

```text
config.yaml  notes.txt  rapport.txt
```

The directory contained the three required source files.

### Task 2 – Create a gzip archive

**Command:**

```bash
tar -czvf docs.tar.gz config.yaml notes.txt rapport.txt
```

**Explanation:**

- `-c`: Create a new archive.
- `-z`: Compress using gzip.
- `-v`: Display processed filenames.
- `-f`: Specify the archive filename.

**Result:**

```text
config.yaml
notes.txt
rapport.txt
```

The archive `docs.tar.gz` was created successfully.

### Task 3 – Inspect the archive

**Initial attempt:**

```bash
tar -t docs.tar.gz
```

**Error:**

```text
Refusing to read archive contents from terminal (missing -f option?)
```

**Cause:**

The `-f` option was missing. It tells `tar` which archive file to read.

**Correct command:**

```bash
tar -tvf docs.tar.gz
```

**Result:**

```text
-rw-rw-r-- abass/abass 36 2026-11-27 18:35 config.yaml
-rw-rw-r-- abass/abass 83 2026-11-27 18:35 notes.txt
-rw-rw-r-- abass/abass 72 2026-11-27 18:35 rapport.txt
```

The verbose listing displayed file permissions, ownership, sizes, timestamps, and filenames.

### Task 4 – Generate the archive filename list

**Initial attempt:**

```bash
tar -tvf docs.tar.gz > liste.txt
```

This produced a verbose listing containing metadata, but the lab expected filenames only.

The first validation returned:

```text
75 / 100 pts
3/4 tests passed
```

**Investigation:**

The `awk` command was used to identify the field containing each filename.

```bash
tar -tvf docs.tar.gz | awk '{print $5}'
```

This returned the time field rather than the filename.

The next command identified the correct field:

```bash
tar -tvf docs.tar.gz | awk '{print $6}'
```

**Result:**

```text
config.yaml
notes.txt
rapport.txt
```

**Correct command:**

```bash
tar -tvf docs.tar.gz | awk '{print $6}' > liste.txt
```

**Verification:**

```bash
cat liste.txt
```

**Result:**

```text
config.yaml
notes.txt
rapport.txt
```

The file now contained only the archive filenames.

### Task 5 – Extract one file into a specific directory

First, create the destination directory:

```bash
mkdir extrait
```

**Initial attempt:**

```bash
tar -xzvf docs.tar.gz extrait/rapport.txt
```

**Error:**

```text
extrait/rapport.txt: Not found in archive
```

**Cause:**

The archive contains `rapport.txt`, not `extrait/rapport.txt`. The destination directory is not part of the archived filename.

**Second attempt:**

```bash
tar -xzvf docs.tar.gz -C extrait/rapport.txt
```

**Error:**

```text
Cannot open: No such file or directory
```

**Cause:**

The `-C` option expects an existing directory, not a file path.

**Third attempt:**

```bash
tar -xzvf docs.tar.gz rapport.txt -C extrait/
```

The command extracted `rapport.txt`, but it was not placed inside `extrait/`.

**Cause:**

The `-C` option is positional. It changes the working directory for archive members processed after it.

**Correct command:**

```bash
tar -xzvf docs.tar.gz -C extrait/ rapport.txt
```

**Verification:**

```bash
ls extrait/
```

**Result:**

```text
rapport.txt
```

Only the requested file was extracted into the destination directory.

### Task 6 – Create a bzip2 archive

**Command:**

```bash
tar -cavf docs.tar.bz2 config.yaml notes.txt rapport.txt
```

**Explanation:**

- `-c`: Create an archive.
- `-a`: Select the compression method based on the archive filename suffix.
- `-v`: Display processed filenames.
- `-f`: Specify the archive filename.

Because the filename ends with `.tar.bz2`, `tar` selected bzip2 compression.

**Result:**

```text
config.yaml
notes.txt
rapport.txt
```

The archive `docs.tar.bz2` was created.

### Task 7 – Inspect the bzip2 archive

**Initial attempt:**

```bash
tar -tvf docs.tar.bz2 c
```

**Error:**

```text
c: Not found in archive
```

**Cause:**

The `c` argument was interpreted as an archive member name. It was not needed.

**Correct command:**

```bash
tar -tvf docs.tar.bz2
```

The archive listing confirmed the presence of the three files.

## 5. Verification

The final validation command was:

```bash
dsoxlab check
```

**Final result:**

```text
✔ test_targz_created_and_gzip
✔ test_liste_matches_archive
✔ test_selective_extract
✔ test_bzip2_created

100 / 100 pts
4/4 tests passed
All tests passed.
```

**Final status:** All four lab tests passed.

Note: The checker displayed a message requesting `dsoxlab submit`, but the execution transcript does not show that command being run.

## 6. Troubleshooting

| Problem | Cause | Solution |
|---|---|---|
| `tar -t` failed | Missing `-f` option | Use `tar -tvf archive.tar` |
| `liste.txt` contained metadata | Verbose listing was redirected | Extract the filename field using `awk` |
| Archive member not found | Used the destination path instead of the archived filename | Specify `rapport.txt` |
| Extraction destination error | `-C` received a file path | Give `-C` an existing directory |
| File extracted into the wrong directory | `-C` appeared after the archive member | Place `-C` before the member name |
| Member `c` not found | Extra argument interpreted as a filename | Remove the unnecessary argument |

## 7. Key Takeaways

### Important commands

| Command | Purpose |
|---|---|
| `tar -czvf archive.tar.gz files` | Create a gzip archive |
| `tar -tvf archive.tar.gz` | Display archive contents and metadata |
| `tar -xzf archive.tar.gz` | Extract a gzip archive |
| `tar -xzf archive.tar.gz -C DIR FILE` | Extract a specific file into a directory |
| `tar -cavf archive.tar.bz2 files` | Create an archive with compression selected from its suffix |
| `mkdir DIR` | Create a directory |

### Important concepts

1. Always use `-f` when specifying an archive filename.
2. Use `-t` to list archive contents without extracting them.
3. Use `-v` when you need detailed archive information.
4. The archived member name is independent of the extraction destination.
5. The `-C` option changes the directory used for subsequent archive members.
6. The `-a` option selects compression based on the archive filename suffix.
7. Redirecting command output with `>` creates or overwrites the destination file.

### Practical note

The command below worked for this archive:

```bash
tar -tvf docs.tar.gz | awk '{print $6}'
```

However, extracting filenames by a fixed `awk` field is fragile when filenames contain spaces. For a simple filename-only archive listing, `tar -tf docs.tar.gz` is a more direct alternative.

## 8. References

- GNU tar manual: https://www.gnu.org/software/tar/manual/
- Lab environment: `l1-tar-archives`
