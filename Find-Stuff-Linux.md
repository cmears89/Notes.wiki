# Cheat Sheet: Linux Commands to Locate a File

## 1. **find**
Search for files by name or pattern:

```bash
find /path/to/search -name "filename.txt"
find /home -iname "*.jpg"    # Case-insensitive search for JPGs
```

## 2. **locate**
Searches a prebuilt database (very fast):

```bash
locate filename.txt
locate "*.conf"
```
> Run `sudo updatedb` to update the database if needed.

## 3. **which**
Find the location of executables in PATH:

```bash
which python
which gcc
```

## 4. **whereis**
Locate binary, source, and man pages:

```bash
whereis ls
whereis apache2
```

## 5. **type**
Show how a command is interpreted (alias, binary, etc):

```bash
type ls
type nano
```

## 6. **find with exec (to perform actions on found files)**
Delete all `.tmp` files in a folder:

```bash
find /path/to/search -name "*.tmp" -exec rm {} \;
```

## 7. **grep**
Find files containing a string:

```bash
grep -r "search_text" /path/to/search/
```
---
## 8. Locate Process Sources

| OS      | Command/Method                                               | Output                |
|---------|-------------------------------------------------------------|-----------------------|
| Windows | `Get-Process -Id 1234 | Select-Object Path`                 | Path to executable    |
| Windows | `wmic process where processid=1234 get ExecutablePath`       | Path to executable    |
| Linux   | `readlink -f /proc/1234/exe`                                | Path to executable    |
| Linux   | ` ls -l /proc/1234/exe`                                     | Path to executable    | 
| Linux   |  ps -p <PID>                                                | Proceess info.        |
---
## Finding Users

## 1. List all user accounts (from `/etc/passwd`)
```bash
cat /etc/passwd
```

## 2. Show currently logged-in users
```bash
who
```

## 3. List all currently logged-in users (unique)
```bash
users
```

## 4. See last logged-in users
```bash
last
```

## 5. Print usernames only (from `/etc/passwd`)
```bash
cut -d: -f1 /etc/passwd
```

## 6. Check which users have sudo privileges
```bash
grep '^sudo' /etc/group
```

## 7. Show user info (home, shell, etc.) for a specific user
```bash
getent passwd <username>
```
---
## Tips

- Use `-iname` for case-insensitive searches with `find`.
- Wildcards (`*`) can be used with most commands.
- If you get too many results with `locate`, try `locate | grep keyword`.
- The `find` command is best for real-time, deep searches; `locate` is fastest for common files.
