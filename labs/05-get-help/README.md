# Lab 05 — Find the Command You Need

## 1. Objective

The objective of this lab was to learn how to find Linux commands using the system documentation tools:

- `apropos`
- `man`
- `--help`

I used these tools to identify commands and options, then processed a log file named `donnees.txt`.

The mission required creating three files:

- `fin.txt`: the last three lines.
- `compte.txt`: the number of lines.
- `erreurs.txt`: only the lines containing `ERROR`.

## 2. Environment

- **Machine:** `24041-vm-base`
- **Operating System:** Ubuntu Server
- **Lab:** `l1-get-help`
- **Working directory:** `challenge/work/`
- **Source file:** `donnees.txt`

## 3. Finding the Right Commands

### A. Find the last three lines

I used `apropos` to search for a command related to the word `last`.

```bash
apropos "last"
```

The result showed `tail`, which is used to display the end of a file.

I consulted its manual:

```bash
man tail
```

I also checked its examples with:

```bash
tldr tail
```

The command used to extract the last three lines was:

```bash
tail -n 3 donnees.txt > fin.txt
```

**Explanation:**

- `tail`: displays the end of a file.
- `-n 3`: displays the last three lines.
- `>`: redirects the output into a file.
- `fin.txt`: destination file.

### B. Count the lines

I consulted the manual for `wc`:

```bash
man wc
```

The `wc` command counts lines, words, and bytes.

I used:

```bash
wc -l donnees.txt > compte.txt
```

**Explanation:**

- `wc`: counts text information.
- `-l`: counts lines.
- `donnees.txt`: input file.
- `>`: saves the result in `compte.txt`.

The result was:

```text
5 donnees.txt
```

The source file contains five lines.

### C. Extract lines containing ERROR

I consulted the manual:

```bash
man grep
```

I also used:

```bash
tldr grep
```

The `grep` command searches for lines matching a pattern.

I used:

```bash
grep --fixed-strings "ERROR" donnees.txt > erreurs.txt
```

**Explanation:**

- `grep`: searches for matching lines.
- `--fixed-strings`: treats the search pattern as a literal string.
- `"ERROR"`: the text to search for.
- `donnees.txt`: input file.
- `>`: saves matching lines in `erreurs.txt`.

## 4. Final Results

The source file contained:

```text
2026-01-01 INFO service demarre
2026-01-01 ERROR disque plein
2026-01-01 INFO nouvel essai
2026-01-01 ERROR delai depasse
2026-01-01 INFO termine
```

The generated files contained:

**fin.txt**

```text
2026-01-01 INFO nouvel essai
2026-01-01 ERROR delai depasse
2026-01-01 INFO termine
```

**compte.txt**

```text
5 donnees.txt
```

**erreurs.txt**

```text
2026-01-01 ERROR disque plein
2026-01-01 ERROR delai depasse
```

## 5. Errors and Troubleshooting

During the lab, I encountered some command errors.

| Attempt | Problem | Correction |
|---|---|---|
| `dsxolab challenge` | Incorrect command spelling | `dsoxlab challenge` |
| `tail man` | Tried to read a file named `man` | Used `man tail` to read documentation |
| `tail -lines 3 donnees.txt` | Invalid option syntax | Used `tail --lines 3 donnees.txt` |
| `apropos "line counter"` | No matching result | Searched with a simpler keyword |
| `grep -f ERROR donnees.txt` | `-f` expects a file containing patterns | Used `grep --fixed-strings "ERROR" donnees.txt` |
| `dsxolab check` | Incorrect command spelling | `dsoxlab check` |

These errors helped me understand that command options have specific meanings and that documentation should be checked before using an unfamiliar option.

## 6. Validation

I executed:

```bash
dsoxlab check
```

All tests passed:

```text
test_fin_is_last_three_lines       ✔
test_compte_is_line_count          ✔
test_erreurs_are_error_lines       ✔

Result: 100 / 100 pts
Tests: 3 / 3
All tests passed.
```

The score was saved to the DSOXLab history.

## 7. Important Commands Learned

| Command | Purpose |
|---|---|
| `apropos "keyword"` | Search for commands using a keyword |
| `man command` | Read the manual of a command |
| `command --help` | Display command usage and options |
| `tail -n 3 file` | Display the last three lines |
| `wc -l file` | Count the lines |
| `grep "pattern" file` | Find lines matching a pattern |
| `grep --fixed-strings "text" file` | Search for literal text |
| `>` | Redirect output to a file |

## 8. Lessons Learned

- Linux provides local documentation tools; an internet connection is not always necessary.
- `apropos` helps discover commands when their names are unknown.
- `man` explains command usage and available options.
- `--help` provides a quick overview of command options.
- `tail` extracts lines from the end of a file.
- `wc -l` counts lines.
- `grep` filters lines according to a search pattern.
- The same option letter can have different meanings in different commands. For example, `-f` in `grep` means reading patterns from a file, not searching for fixed strings.

## 9. Conclusion

This lab taught me how to find commands using Linux's built-in documentation instead of memorizing every command.

I successfully used `tail`, `wc`, and `grep` to process a log file and create the three required output files.

The validation finished successfully with **100/100 points**.
