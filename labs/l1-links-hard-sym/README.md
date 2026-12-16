# Linux Lab Report — Hard Links and Symbolic Links

## 1. Lab objective

Create and verify three types of links:

- `copie-dure.txt`: a **hard link** to `original.txt`.
- `raccourci.txt`: a **symbolic link** to `original.txt`.
- `lien-data`: a **symbolic link** to the `data/` directory.

Working directory:

```text
~/.local/share/dsoxlab/catalogs/linux-dsoxlab-training/labs/linux/l1/l1-links-hard-sym/challenge/work
```

## 2. Commands used

### Inspect the starting directory

```bash
ls
```

Shows the files in the current directory. The starting directory contained `original.txt`.

### Create a hard link

```bash
ln original.txt copie-dure.txt
```

Creates another directory entry for the same file. Both names share the same inode and data.

### Create a symbolic link to a file

```bash
ln -s original.txt raccourci.txt
```

Creates a link that stores the target path `original.txt`.

### Read the original file

```bash
cat original.txt
```

Displays the file content:

```text
Document maitre
Version de reference
```

### Create a directory and a symbolic link to it

```bash
mkdir data
ln -s data lien-data
```

`mkdir` creates the directory. `ln -s` creates a symbolic link pointing to it.

### Check the symbolic-link target

```bash
readlink lien-data
readlink -f lien-data
```

- `readlink` displays the stored target: `data`.
- `readlink -f` displays the resolved absolute path.

### Inspect file types and link details

```bash
ls -lha
ls -liha
```

- `ls -lha` displays hidden entries, permissions, ownership, sizes, and link targets.
- `ls -liha` also displays inode numbers.

The hard link and `original.txt` had the same inode (`400797`) and a link count of `2`.
The symbolic links were shown with `l` at the start of their permissions and `->` pointing to their targets.

### Find names sharing an inode

```bash
find . -inum 400797
```

Lists entries in the current directory tree that have inode `400797`. The final result showed:

```text
./original.txt
./copie-dure.txt
```

## 3. Mistake encountered and correction

The first hard-link command used the wrong filename:

```bash
ln original.txt copie-dure.tx
```

The required filename was `copie-dure.txt`, so the validator could not find the expected file.

The incorrect file was removed and the correct hard link was created:

```bash
rm -r copie-dure.tx
ln original.txt copie-dure.txt
```

Note: `rm -r` was used in the recorded session. For a single regular file, `rm copie-dure.tx` is sufficient.

Another command was entered incorrectly:

```bash
ls -s data lien-data
```

This ran `ls`; it did **not** create a link. The correct command was:

```bash
ln -s data lien-data
```

## 4. Validation

```bash
dsoxlab check
```

Initial result: **75/100 — 3 of 4 tests passed**. The hard-link test failed because the expected filename was missing.

After correcting the filename, the final result was:

```text
100 / 100 pts
4/4 tests
All tests passed.
```

## 5. Key points to remember

| Type | Command | What it points to |
|---|---|---|
| Hard link | `ln TARGET LINK_NAME` | The same inode and file data |
| Symbolic link | `ln -s TARGET LINK_NAME` | A stored path to the target |
| Inspect inode | `ls -i` | Shows inode numbers |
| Resolve symlink | `readlink -f LINK` | Shows the resolved path |

- A hard link shares the target's inode. Removing one name does not remove the data while another hard link remains.
- A symbolic link has its own inode and stores a path. It can become dangling if its target is moved or deleted.
- Use `ln` for a hard link and `ln -s` for a symbolic link.
- Always check exact filenames: `copie-dure.tx` and `copie-dure.txt` are different names.

## 6. Final lab status

**Completed successfully — 100/100, all 4 validation tests passed.**
