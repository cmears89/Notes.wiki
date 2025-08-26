# 🐧 Linux Permissions Cheat Sheet

## 1. File Types
Regular file
d Directory
l Symbolic link
c Character device
b Block device
s Socket
p Named pipe

yaml
Copy
Edit

---

## 2. Permission Basics

| Permission | Symbol | Value | Effect on Files | Effect on Directories |
|------------|--------|-------|-----------------|------------------------|
| Read       | `r`    | 4     | View file contents | List directory contents |
| Write      | `w`    | 2     | Modify file | Create/Delete files inside |
| Execute    | `x`    | 1     | Run file as program/script | Enter (`cd`) into directory |

---

## 3. Permission Groups

| Group  | Description |
|--------|-------------|
| **u**  | User (owner) |
| **g**  | Group |
| **o**  | Others |
| **a**  | All (u+g+o) |

---

## 4. Viewing Permissions
ls -l

lua
Copy
Edit

Example output:
-rwxr-xr-- 1 user group 1234 Aug 26 10:00 script.sh

yaml
Copy
Edit

- `-` → Regular file  
- `rwx` → User has read/write/execute  
- `r-x` → Group has read/execute  
- `r--` → Others have read  

---

## 5. Changing Permissions (chmod)

### Symbolic Mode
chmod u+x file # Add execute for user
chmod g-w file # Remove write from group
chmod o=r file # Set read-only for others
chmod a+rw file # Add read/write for all

yaml
Copy
Edit

### Numeric (Octal) Mode
Each group = sum of values (r=4, w=2, x=1).

| Mode | User | Group | Other | Example Command |
|------|------|-------|-------|-----------------|
| 777  | rwx  | rwx   | rwx   | `chmod 777 file` |
| 755  | rwx  | r-x   | r-x   | `chmod 755 file` |
| 644  | rw-  | r--   | r--   | `chmod 644 file` |
| 600  | rw-  | ---   | ---   | `chmod 600 file` |

---

## 6. Changing Ownership (chown, chgrp)
chown user file # Change owner
chown user:group file # Change owner and group
chgrp group file # Change only group

yaml
Copy
Edit

---

## 7. Special Permissions

| Special Bit | Symbol | Octal | Description |
|-------------|--------|-------|-------------|
| **Setuid**  | `s` on user | 4000 | Run file with owner’s permissions |
| **Setgid**  | `s` on group | 2000 | Run file with group’s permissions; new files in dir inherit group |
| **Sticky**  | `t` on others | 1000 | Files in dir only removable by owner/root |

### Examples:
chmod 4755 file # Setuid + rwxr-xr-x
chmod 2755 dir # Setgid + rwxr-sr-x
chmod 1777 /tmp # Sticky + rwxrwxrwt

yaml
Copy
Edit

---

## 8. Quick Reference

- `rwx------` → 700 → Only owner can read/write/execute  
- `rwxr-xr-x` → 755 → Owner full, others read/execute  
- `rw-r--r--` → 644 → Owner read/write, others read only  
- `rw-------` → 600 → Private file  

---

⚡ **Tip:** Combine with `umask` to set default permissions for new files and directories.