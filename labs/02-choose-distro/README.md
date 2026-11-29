# Lab 02 — Choose a Linux Distribution

**Topic:** Linux distributions and package management · **Level:** Beginner · **Status:** Completed

## Objective

Identify the Linux distribution family, the package manager available on the machine, and the command used to install a package with that manager.

The lab validates the answers against the machine's actual `/etc/os-release` data and installed package manager.

## Environment

- VM hostname: `24041-vm-base`
- Distribution: Ubuntu 26.04.1 LTS
- Kernel: `7.0.0-44-generic`
- Lab ID: `l1-choose-distro`
- Runtime: shell
- Working answer file: `choix-distro.txt`

## Commands used

```bash
grep -E '^ID=|^ID_LIKE=' /etc/os-release
which apt ; which dnf ; which zypper ; which pacman ; which apk
```

## Findings

| Field | Recorded value | Meaning |
|---|---|---|
| `FAMILY` | `debian` | Distribution family expected by the lab |
| `PACKAGE_MANAGER` | `apt` | Package manager present on this machine |
| `INSTALL_CMD` | `apt install <package>` | Install-command syntax for the selected manager |

Ubuntu reports `ID=ubuntu` and `ID_LIKE=debian`. The distribution itself is Ubuntu; the family requested by this lab is Debian. Do not enter the distribution ID as the family.

See [`choix-distro.txt`](choix-distro.txt) for the recorded answer.

## Validation

```bash
dsoxlab check
```

Final result: **100/100 points — 4/4 tests passed.**

- `test_no_placeholder` — PASS
- `test_family_matches_real` — PASS
- `test_package_manager_is_real` — PASS
- `test_install_cmd_uses_real_manager` — PASS

The family check initially failed when `FAMILY` was entered as `ubuntu`, then when it was misspelled as `debain`. Correcting it to `debian` made all tests pass.

The lab output indicated that `dsoxlab submit` records the final attempt and ends the session. The session was then exited.

## What I learned

- `ID` identifies the installed distribution; `ID_LIKE` describes related distribution families.
- A distribution's name and its family are not always the same.
- Check which package manager is actually present before using installation instructions.
- Package-management commands differ across distribution families.
- Small spelling errors can fail automated validation even when the concept is understood.

## References

- [Companion guide](https://www.stephane-robert.info/en/docs/linux/fundamentals/discover-linux/server-distributions/)
- [Original DSOXLab training catalogue](https://github.com/stephrobert/linux-dsoxlab-training)
