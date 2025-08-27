# `ps` Command Cheat Sheet

The `ps` (process status) command is a powerful tool for viewing the processes running on your system. Its behavior can vary slightly between different UNIX-like systems (e.g., Linux vs. macOS), but the core concepts are the same.

---

## Basic Usage

- `ps`
    - Shows processes for the current user in the current terminal.

---

## Common Options for Listing Processes

The most frequent use of `ps` is to get a broad overview of what's running.

- `ps aux` (BSD Style)
    - One of the most common and useful combinations.
    - `a`: Show processes for all users.
    - `u`: Display user-oriented format (shows user, CPU usage, memory usage, etc.).
    - `x`: Show processes not attached to a terminal.

    ```bash
    # Example: List all processes on the system
    ps aux
    ```

- `ps -ef` (System V Style)
    - Another very common combination that provides a full listing.
    - `-e`: Select all processes.
    - `-f`: Full-format listing (shows UID, PID, PPID, C, STIME, TTY, TIME, CMD).

    ```bash
    # Example: List all processes in full format
    ps -ef
    ```

- `ps -eF`
    - Like `ps -ef`, but with extra full format details (e.g., `PSR` for the processor it's running on).

---

## Filtering and Searching

Often, you need to find a specific process. The most common way to do this is by piping the output of `ps` to `grep`.

- **Find a process by name:**
    ```bash
    # Find all processes with "nginx" in their name or command
    ps aux | grep nginx
    ```
    *You'll often see `grep -v grep` added to exclude the `grep` process itself from the results.*
    ```bash
    ps aux | grep 'nginx' | grep -v grep
    ```

- **Find processes by user:**
    ```bash
    # Show all processes owned by the user 'www-data'
    ps -u www-data
    ```

---

## Customizing Output Format

You can specify exactly which columns you want to see using the `-o` flag.

- `ps -o <format>`
    - `-o`: User-defined format.
    - Provide a comma-separated list of format specifiers.

| Specifier | Description                                     |
| :-------- | :---------------------------------------------- |
| `pid`     | Process ID                                      |
| `ppid`    | Parent Process ID                               |
| `user`    | User name                                       |
| `uid`     | User ID                                         |
| `%cpu`    | CPU utilization                                 |
| `%mem`    | Memory utilization (resident set size)          |
| `comm`    | Command name only (e.g., "bash")                |
| `cmd`     | Full command with arguments                     |
| `etime`   | Elapsed time since the process started (DD-HH:MM:SS) |
| `lstart`  | The exact time the process started              |

```bash
# Example: Show PID, User, CPU%, Mem%, and Command for all processes
ps -eo pid,user,%cpu,%mem,cmd
```

---

## Sorting Output

You can sort the process list based on a specific column using the `--sort` flag.

- `--sort`
    - Use `--sort` followed by a format specifier.
    - Prefix with `-` for descending order (highest first).
    - Prefix with `+` or nothing for ascending order (lowest first).

```bash
# Example: Sort processes by memory usage (highest first)
ps aux --sort=-%mem

# Example: Sort by CPU usage (highest first) and show top 5
ps aux --sort=-%cpu | head -n 6
```

---

## Displaying Process Trees

Sometimes it's useful to see the parent-child relationships between processes.

- `ps axjf` (BSD Style) or `ps -ejH` (System V Style)
    - Shows processes in a tree format.

    ```bash
    ps axjf
    ```

- `pstree`
    - A dedicated command that often produces a more readable tree.

    ```bash
    # Show a tree of all processes
    pstree
    ```

---