# Lab 01 — Discover the Linux Map

**Topic:** Linux fundamentals · **Level:** Beginner · **Status:** Completed

## Objective

Collect four real facts about a Linux machine before configuring it:

1. Running kernel version.
2. Distribution identifier.
3. One file that exists in `/etc`.
4. One file that exists in `/var/log`.

The validator compares the answers with the actual system. Copied example values are not accepted.

## Environment

- VM hostname: `24041-vm-base`
- Distribution: Ubuntu
- VM user: `abass`
- Lab ID: `l1-discover-linux-map`
- Runtime: shell

## Commands used

```bash
uname -r
grep '^ID=' /etc/os-release
ls /etc/
ls /var/log/
```

## Findings

| Field | Actual value | Evidence |
|---|---|---|
| `KERNEL` | `7.0.0-44-generic` | `uname -r` |
| `DISTRO_ID` | `ubuntu` | `/etc/os-release` |
| `ETC_FILE` | `pam.conf` | Listed in `/etc/` |
| `LOG_FILE` | `auth.log` | Listed in `/var/log/` |

See [`notions.md`](notions.md) for the completed answer file.

## Validation

```bash
dsoxlab check l1-discover-linux-map
```

Result: **100/100 points — 5/5 tests passed.**

- `test_no_placeholder` — PASS
- `test_kernel_matches_real` — PASS
- `test_distro_id_matches_real` — PASS
- `test_etc_file_really_exists` — PASS
- `test_log_file_really_exists` — PASS

The score was saved locally. The tool output indicated that `dsoxlab submit` is a separate action to record the final attempt and end the session. Uploading the result to the learning site also requires the separate `dsoxlab push` action.

## DSOXLab setup notes

```bash
pipx install dsoxlab
pipx ensurepath
source ~/.bashrc
dsoxlab --version
```

Then add the training catalogue and launch the lab:

```bash
dsoxlab catalog add https://github.com/stephrobert/linux-dsoxlab-training
dsoxlab run l1-discover-linux-map
```

After `pipx ensurepath`, the current shell initially did not find `dsoxlab`. Reloading the shell configuration with `source ~/.bashrc` made the command available.

## What I learned

- `uname -r` shows the kernel currently running.
- `/etc` stores system-wide configuration files.
- `/var/log` stores system and service logs.
- Verify that a file exists in the requested directory before recording it.
- `dsoxlab check` validates the work; `dsoxlab submit` is a separate finalization step.

## References

- [Companion guide](https://www.stephane-robert.info/en/docs/linux/fundamentals/discover-linux/linux-basics/)
- [Original DSOXLab training catalogue](https://github.com/stephrobert/linux-dsoxlab-training)
