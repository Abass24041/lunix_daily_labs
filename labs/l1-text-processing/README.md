# Linux Lab Report — Text Processing

## 1. Lab Information

- **Lab:** `l1-text-processing`
- **Category:** Linux System Administration — Text Processing
- **Environment:** Linux VM (`24041-vm-base`)
- **Tools:** `cut`, `sort`, `uniq`, `awk`, `tr`, shell pipelines and redirection
- **Status:** Completed
- **Validation:** 100/100 — 4/4 tests passed

## 2. Objective

Process the semicolon-separated file `ventes.csv` and produce four output files using Linux text-processing tools.

The input format is:

```text
date;region;product;amount
```

The required files are:

| File | Purpose |
|---|---|
| `regions.txt` | List distinct regions in sorted order |
| `nb-par-region.txt` | Count sales for each region |
| `total.txt` | Calculate the sum of the amount column |
| `en-csv.txt` | Replace semicolons with commas |

**Working directory:**

```text
~/.local/share/dsoxlab/catalogs/linux-dsoxlab-training/labs/linux/l1/l1-text-processing/challenge/work
```

## 3. Input Data

The source file contained eight records:

```text
2026-01-05;nord;clavier;45
2026-01-05;sud;souris;25
2026-01-06;nord;ecran;180
2026-01-06;est;clavier;45
2026-01-07;sud;ecran;180
2026-01-07;nord;souris;25
2026-01-08;est;clavier;45
2026-01-08;sud;clavier;45
```

The fields are separated by semicolons. The region is the second field, and the amount is the fourth field.

## 4. Tasks and Commands

### Task 1 — Extract distinct regions

```bash
cut -d ";" -f2 ventes.csv | sort | uniq | sort > regions.txt
```

- `cut -d ";" -f2` extracts the second field.
- `sort` groups identical values together by sorting them.
- `uniq` removes adjacent duplicate lines.
- The final `sort` ensures sorted output.
- `>` saves the result into `regions.txt`.

**Result:**

```text
est
nord
sud
```

### Task 2 — Count sales per region

```bash
cut -d ";" -f2 ventes.csv | sort | uniq -c > nb-par-region.txt
```

- `cut` extracts the region field.
- `sort` places identical region names together.
- `uniq -c` counts consecutive identical lines.
- `>` saves the counts into `nb-par-region.txt`.

**Result:**

```text
      2 est
      3 nord
      3 sud
```

### Task 3 — Calculate the total amount

```bash
cat ventes.csv | awk -F ";" '{total += $4 } END {print total }' > total.txt
```

- `awk -F ";"` defines the semicolon as the field separator.
- `$4` accesses the fourth field, which contains the amount.
- `total += $4` adds each amount to the variable `total`.
- `END` executes the final instruction after all records have been processed.
- `print total` displays the accumulated sum.
- `>` saves the result into `total.txt`.

**Result:**

```text
590
```

### Task 4 — Convert semicolons into commas

```bash
cat ventes.csv | tr ";" "," > en-csv.txt
```

- `cat` sends the file content to standard output.
- `tr ";" ","` replaces each semicolon with a comma.
- `>` saves the converted content into `en-csv.txt`.

**Result:**

```text
2026-01-05,nord,clavier,45
2026-01-05,sud,souris,25
2026-01-06,nord,ecran,180
2026-01-06,est,clavier,45
2026-01-07,sud,ecran,180
2026-01-07,nord,souris,25
2026-01-08,est,clavier,45
2026-01-08,sud,clavier,45
```

**Note:** The challenge mentioned `sed`, but I used `tr` for this transformation. The validation accepted the resulting file.

## 5. Mistakes and Troubleshooting

### 5.1 Command and syntax mistakes

During the initial attempts, I encountered several command errors:

- `car` instead of `cat`.
- `unique` instead of `uniq`.
- `awl` and `awq` instead of `awk`.
- Missing `-` before the `sort` option `-k2,2`.
- Incorrect quoting of the semicolon separator in `awk` and `cut`.

The shell treats an unquoted semicolon as a command separator. Therefore, the delimiter must be quoted:

```bash
cut -d ";" -f2 ventes.csv
awk -F ";" '{print $2}' ventes.csv
```

### 5.2 Incorrect AWK variable reference

My first total calculation used:

```bash
awk -F ";" '{$total += $4 } END {print $total }' ventes.csv
```

This was incorrect because `$total` is interpreted as a field reference, not as the variable named `total`.

The correct variable reference does not use `$`:

```awk
total += $4
```

The correct final instruction is:

```awk
END {print total}
```

The final working command was:

```bash
cat ventes.csv | awk -F ";" '{total += $4 } END {print total }' > total.txt
```

### 5.3 Verification caught the incorrect total

The first validation reported that `total.txt` contained `2071` instead of the expected sum.

After correcting the AWK variable reference, the file contained `590`, and the validation passed.

## 6. Final Verification

I executed:

```bash
dsoxlab check
```

**Final output:**

```text
✔ test_functional.py::test_regions_distinctes
✔ test_functional.py::test_nb_par_region
✔ test_functional.py::test_total_montant
✔ test_functional.py::test_en_csv

100 / 100 pts
4/4 tests passed
✔ All tests passed.
```

All four required output files passed validation.

## 7. Key Takeaways

- `cut` extracts selected fields from structured text.
- `sort` arranges lines and groups identical values together.
- `uniq` removes adjacent duplicates; `uniq -c` counts them.
- `awk -F` defines the field separator.
- In AWK, `$4` means the fourth field, while `total` is a variable.
- `END` runs after AWK finishes processing the input.
- `tr` can replace characters in a text stream.
- Shell metacharacters such as `;`, `|`, and `>` must be understood and quoted when necessary.
- A successful command is not enough: the resulting files must also be verified.

