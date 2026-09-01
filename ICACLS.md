# Windows icacls Cheat Sheet

`icacls` is the modern Windows tool for viewing and modifying file/directory permissions (NTFS ACLs).

---

## 1. Viewing Permissions
icacls <file_or_directory>

makefile
Copy
Edit
Example:
icacls C:\example\file.txt

Output might look like:
C:\example\file.txt BUILTIN\Administrators:(F)
NT AUTHORITY\SYSTEM:(F)
DOMAIN\User:(R,W)

---

## 2. Common Permission Codes

| Code | Meaning              |
|------|----------------------|
| F    | Full control         |
| M    | Modify               |
| RX   | Read & execute       |
| R    | Read                 |
| W    | Write                |
| D    | Delete               |

---

## 3. Basic Usage

### Grant Permissions
icacls <file> /grant User:(permission)

makefile
Copy
Edit
Examples:
icacls file.txt /grant John:F # Full control for John
icacls file.txt /grant Jane:M # Modify for Jane
icacls file.txt /grant Everyone:R # Read-only for Everyone

### Remove Permissions
icacls <file> /remove User

makefile
Copy
Edit
Example:
icacls file.txt /remove John

shell
Copy
Edit

### Deny Permissions
icacls <file> /deny User:(permission)

makefile
Copy
Edit
Example:
icacls file.txt /deny Guest:W

yaml
Copy
Edit

---

## 4. Advanced Options

| Switch              | Description |
|---------------------|-------------|
| `/grant:r`          | Replace existing permissions instead of adding |
| `/inheritance:e`    | Enable inheritance (default) |
| `/inheritance:d`    | Disable inheritance, copy existing inherited ACEs as explicit |
| `/inheritance:r`    | Remove inherited permissions |
| `/setowner User`    | Change file owner |
| `/T`                | Apply recursively to all files/subfolders |
| `/C`                | Continue on errors |
| `/Q`                | Quiet mode (suppress success messages) |

---

## 5. Examples

Grant full control to `Admin` recursively:
icacls "C:\Data" /grant Admin:(F) /T

Replace permissions so only `User1` has read/write:
icacls "C:\Data\file.txt" /grant:r User1:(R,W)


Remove `Guest` from a file:
icacls "C:\Data\file.txt" /remove Guest



Change owner of a folder:
icacls "C:\Data" /setowner Administrator /T


---

## 6. Resetting Permissions

Reset file or folder to inherit from parent:
icacls "C:\Data" /reset /T

yaml
Copy
Edit

---

## 7. Quick Reference

- `F` → Full Control  
- `M` → Modify  
- `RX` → Read & Execute  
- `R` → Read  
- `W` → Write  
- `D` → Delete  

---
**Example**
```bash
icacls C:\Windows\Temp\Candidate /grant candidate:(OI)(CI)F
```
⚡ **Tip:** Always test with `/C` and `/T` carefully — recursive changes can modify thousands of files at once