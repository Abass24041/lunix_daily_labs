# Lab 04 — Read a Command

**Topic:** Linux command anatomy and file operations · **Level:** Beginner · **Status:** Completed

## Objective

Understand how Linux commands are structured and practise using commands to copy, archive, and number files.

The lab required producing three files from `source.txt`:

- `copie.txt` — an exact copy.
- `archive.tar.gz` — a gzip-compressed archive.
- `numerote.txt` — a version with numbered lines.

## Environment

- VM hostname: `24041-vm-base`
- Distribution: Ubuntu 26.04.1 LTS
- Lab ID: `l1-read-a-command`
- Runtime: shell
- Working directory: `challenge/work/`
- Source file: `source.txt`

## Commands used

### 1. Read a file

```bash
cat source.txt
```

Displays the contents of a file.

### 2. Copy a file

```bash
cp source.txt copie.txt
```

Creates an exact copy of `source.txt` named `copie.txt`.

### 3. Create a compressed archive

```bash
tar -czvf archive.tar.gz source.txt
```

Important options:

| Option | Meaning |
|---|---|
| `-c` | Create a new archive |
| `-z` | Compress using gzip |
| `-v` | Display processed files |
| `-f` | Specify the archive filename |

The archive contains `source.txt`.

### 4. Number file lines

```bash
cat copie.txt -n
```

Displays the file with line numbers.

To save the numbered output:

```bash
cat copie.txt -n > numerote.txt
```

The `>` operator redirects standard output into a file. It creates the file or overwrites it if it already exists.

## Findings

| File | Purpose |
|---|---|
| `source.txt` | Original source file |
| `copie.txt` | Exact copy of the source |
| `archive.tar.gz` | Gzip-compressed tar archive |
| `numerote.txt` | Source content with line numbers |

## Validation

```bash
dsoxlab check
```

Final result: **100/100 points — 3/3 tests passed.**

- `test_copie_is_exact_copy` — PASS
- `test_archive_contains_source` — PASS
- `test_numerote_has_line_numbers` — PASS

All validation tests passed successfully.

## Mistakes and Troubleshooting

### 1. Incorrect command name

Entered:

```bash
dsxolab check
```

Error:

```text
command not found
```

Solution:

```bash
dsoxlab check
```

The command name was misspelled.

### 2. Missing archive filename

Entered:

```bash
tar -cf
```

Error: `option requires an argument -- 'f'`

Explanation: The `-f` option requires an archive filename.

Correct usage:

```bash
tar -cf archive.tar source.txt
```

### 3. Understanding tar options

Initially, `tar --help` and `curl cheat.sh/tar` were used to understand archive creation and compression.

The correct command was:

```bash
tar -czvf archive.tar.gz source.txt
```

## What I Learned

- Linux commands generally follow `command [options] [arguments]`.
- Short options can be combined, such as `-czvf`.
- Long options use names such as `--create` and `--gzip`.
- The `-f` option in `tar` requires an archive filename.
- `cp` copies files.
- `tar` creates and manages archives.
- `cat -n` displays numbered lines.
- `>` redirects command output to a file.
- `dsoxlab check` validates the actual output files.

## Important Points for Professional Environments

- Verify the contents of files before processing them.
- Understand the difference between copying and archiving.
- Use compressed archives to reduce storage requirements and simplify file transfers.
- Be careful with `>` because it overwrites an existing destination file.
- Read command help when you do not understand an option.
- Check the command's exit status when troubleshooting failures.

## Conclusion

Successfully created a file copy, a compressed archive, and a numbered text file using Linux commands.

**Status: All tests passed — 100/100 points.**

Note: The lab output recommends running `dsoxlab submit` to record the final attempt and end the session. The provided terminal history confirms successful validation but does not show the final submission.
