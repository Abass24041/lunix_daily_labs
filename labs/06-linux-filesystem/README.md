# Lab 04 --- Linux Filesystem Hierarchy (FHS)

## 1. Objective

The objective of this lab was to identify important locations in the
Linux filesystem and record their absolute paths in `fhs.txt`.

The Filesystem Hierarchy Standard (FHS) defines common locations for
files and directories in Linux systems. Knowing these locations helps
administrators find commands, user account information, logs, and home
directories.

## 2. Environment

-   **Machine:** `24041-vm-base`
-   **Lab:** `l1-linux-filesystem`
-   **Tool:** DSOXLab
-   **Working directory:** `challenge/work/`

## 3. Important Commands

  -----------------------------------------------------------------------
  Command                             Purpose
  ----------------------------------- -----------------------------------
  `which ls`                          Displays the path of the `ls`
                                      executable found through `PATH`.

  `ls -l /etc/passwd`                 Displays details about the local
                                      user account database file.

  `cat /etc/passwd`                   Displays local account entries.

  `ls -d /var/log`                    Displays the log directory path
                                      without listing its contents.

  `ls -d /home`                       Displays the parent directory used
                                      for regular users' home directories
                                      on this machine.
  -----------------------------------------------------------------------

## 4. Results

The four required paths were identified and recorded in `fhs.txt`.

  -----------------------------------------------------------------------
  Field                   Verified path           Meaning
  ----------------------- ----------------------- -----------------------
  `LS_PATH`               `/usr/bin/ls`           Location of the `ls`
                                                  executable

  `USER_DB`               `/etc/passwd`           Local user account
                                                  database

  `LOG_DIR`               `/var/log`              System log directory

  `HOME_PARENT`           `/home`                 Parent directory for
                                                  regular users' home
                                                  directories
  -----------------------------------------------------------------------

## 5. Procedure

1.  Started the lab with `dsoxlab run l1-linux-filesystem`.
2.  Read the mission with `dsoxlab challenge`.
3.  Used `which ls` to locate the `ls` executable.
4.  Inspected `/etc/passwd` with `ls -l` and `cat`.
5.  Checked the log directory with `ls -d /var/log`.
6.  Checked the home parent directory with `ls -d /home`.
7.  Edited `fhs.txt` using `nano`.
8.  Ran `dsoxlab check` to validate the recorded paths.

## 6. Validation Results

**Score: 100/100 --- 5/5 tests passed.**

  Validation test                                   Result
  ------------------------------------------------- --------
  No placeholders remain                            PASS
  `LS_PATH` is a real executable path               PASS
  `USER_DB` is the real user database file          PASS
  `LOG_DIR` is the real log directory               PASS
  `HOME_PARENT` is the real home parent directory   PASS

All validation tests passed successfully.

## 7. Mistakes and Troubleshooting

-   The command `wich ls` was entered by mistake. The correct command is
    `which ls`.
-   Running `which` without a command name does not identify an
    executable. Provide the command name, for example `which ls`.
-   `ls -d /var/log` displays the directory itself. Without `-d`, `ls`
    displays the directory contents.

## 8. Important Concepts

-   **Absolute path:** A path that starts from the root directory `/`.
-   **`/usr/bin`:** A common location for executable programs.
-   **`/etc/passwd`:** Stores local account records, including
    usernames, user IDs, group IDs, home directories, and login shells.
    Password hashes are normally stored separately in `/etc/shadow`.
-   **`/var/log`:** Stores system and service log files.
-   **`/home`:** Common parent directory for regular users' home
    directories. The root user's home directory is normally `/root`.
-   **FHS:** The Filesystem Hierarchy Standard provides a common layout
    for directories in Linux.

## 9. Professional Administration Notes

-   Use absolute paths in scripts and troubleshooting notes when an
    exact location matters.
-   Check that a path exists before relying on it.
-   Do not assume every Linux distribution has an identical filesystem
    layout; use the FHS as a convention and verify the target system.
-   Treat `/etc/passwd` as account metadata, not as the file containing
    users' password hashes.
-   Inspect logs under `/var/log` when investigating system or service
    problems.

## 10. Conclusion

The required filesystem locations were identified and recorded
correctly. DSOXLab confirmed that all four paths matched the real
system.

**Status: Validation completed --- 100/100.**

The terminal history shows `dsoxlab check` passed. It does not show a
subsequent `dsoxlab submit`, which DSOXLab recommends to record the
final submission and end the session.
