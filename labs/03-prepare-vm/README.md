# Lab 03 — Prepare a Linux VM

**Topic:** Linux hardware inventory · **Level:** Beginner · **Status:** Completed

## Objective

Identify the hardware resources available on a Linux machine and record four real values in `vm-info.txt`.

A Linux administrator must understand the machine's resources before installing software, deploying services, or troubleshooting performance problems.

## Environment

- VM hostname: `24041-vm-base`
- Distribution: Ubuntu Server
- Lab ID: `l1-prepare-vm`
- Runtime: shell
- Working answer file: `vm-info.txt`

## Commands used

```bash
nproc
uname -m
grep MemTotal /proc/meminfo
lsblk -dno NAME
```

## Findings

| Field | Recorded value | Meaning |
|---|---|---|
| `CPU_COUNT` | `2` | Number of available processors |
| `ARCH` | `x86_64` | CPU architecture |
| `MEM_TOTAL_KB` | See `vm-info.txt` | Total system memory in KB |
| `BLOCK_DEVICE` | See `vm-info.txt` | Name of an existing disk |

## Important command explanations

- `nproc` — displays the number of available processing units.
- `uname -m` — displays the machine hardware architecture.
- `grep MemTotal /proc/meminfo` — extracts the total memory value from the kernel's memory information.
- `lsblk -dno NAME` — displays disk device names without partitions or extra headers.

## Validation

```bash
dsoxlab check
```

Final result: **100/100 points — 5/5 tests passed.**

- `test_no_placeholder` — PASS
- `test_cpu_count_matches_real` — PASS
- `test_arch_matches_real` — PASS
- `test_mem_total_matches_real` — PASS
- `test_block_device_really_exists` — PASS

All validation tests passed successfully.

## What I learned

- `nproc` helps identify the processing capacity available to applications.
- `uname -m` identifies the architecture, such as `x86_64`.
- `/proc/meminfo` exposes memory information provided by the Linux kernel.
- `lsblk` helps identify storage devices and their partitions.
- A disk device and a partition are different things.
- System inventory is an important first step when managing a new Linux server.

## Mistakes and troubleshooting

- The command `qq` was entered accidentally and returned `command not found`.
- This did not affect the lab or its validation.

## Important points for professional environments

Before deploying applications or investigating performance issues, check:

- CPU resources
- System architecture
- Available memory
- Storage devices

These resources influence what workloads a server can support.

## Conclusion

The machine inventory was completed successfully.

**Status: All tests passed — 100/100 points.**

Note: The validation output recommends running `dsoxlab submit` to record the final attempt and end the session. The provided terminal history confirms the successful check but does not show the final submission.
