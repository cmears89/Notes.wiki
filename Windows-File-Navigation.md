# Windows Files & Directories Cheat Sheet (Command Prompt & PowerShell)

Quick reference for navigating directories and managing files in Windows using **Command Prompt (CMD)** and **PowerShell**.

---

## Navigation

| Action                  | CMD Command                     | PowerShell Command                   |
|-------------------------|---------------------------------|--------------------------------------|
| List files/folders      | `dir`                           | `Get-ChildItem` or `ls`              |
| Change directory        | `cd C:\Path`                    | `Set-Location C:\Path` or `cd`       |
| Show current directory  | `cd`                            | `Get-Location` or `pwd`              |
| Go up one directory     | `cd ..`                         | `cd ..`                              |
| List hidden/system      | `dir /a`                        | `Get-ChildItem -Force`               |

---

## File Operations

| Action                  | CMD Command                                    | PowerShell Command                          |
|-------------------------|------------------------------------------------|---------------------------------------------|
| Copy file               | `copy file.txt D:\Backup\file.txt`             | `Copy-Item file.txt D:\Backup\file.txt`     |
| Copy folder             | `xcopy C:\Source D:\Backup\Source /E /I`       | `Copy-Item C:\Source D:\Backup\Source -Recurse` |
| Move file               | `move file.txt D:\Archive\file.txt`            | `Move-Item file.txt D:\Archive\file.txt`    |
| Move folder             | `move C:\Source D:\Archive\Source`             | `Move-Item C:\Source D:\Archive\Source`     |
| Rename file             | `ren file.txt newfile.txt`                     | `Rename-Item file.txt newfile.txt`          |
| Rename folder           | `ren C:\OldName C:\NewName`                    | `Rename-Item C:\OldName C:\NewName`         |
| Delete file             | `del file.txt`                                 | `Remove-Item file.txt`                      |
| Delete folder           | `rmdir /S /Q C:\Folder`                        | `Remove-Item C:\Folder -Recurse`            |
| Create file             | `echo. > file.txt`                             | `New-Item file.txt -ItemType File`          |
| Create folder           | `mkdir NewFolder`                              | `New-Item NewFolder -ItemType Directory`    |

---

## Viewing & Searching

| Action                  | CMD Command                                    | PowerShell Command                          |
|-------------------------|------------------------------------------------|---------------------------------------------|
| View file contents      | `type file.txt`                                | `Get-Content file.txt`                      |
| Search text in files    | `find "search" file.txt`                       | `Select-String "search" *.txt`              |
| Search recursively      | N/A (use PowerShell)                           | `Select-String -Path C:\Folder\*.txt -Pattern "search" -Recurse` |

---

## File/Folder Properties

| Action                  | CMD Command                                    | PowerShell Command                          |
|-------------------------|------------------------------------------------|---------------------------------------------|
| Get file details        | `dir file.txt`                                 | `Get-Item file.txt`                         |
| Get folder details      | `dir C:\Folder`                                | `Get-Item C:\Folder`                        |
| List attributes         | `attrib file.txt`                              | `Get-ChildItem | Format-List Name, Attributes`|
| Check existence         | N/A (use PowerShell)                           | `Test-Path file.txt`                        |

---

## Useful Shortcuts & Tips

- Wildcards: `*.txt` (both CMD and PowerShell)
- Recursive operations: `/S` (CMD), `-Recurse` (PowerShell)
- Tab completion works for paths and commands in PowerShell

---

## Examples

**CMD:**
```bat
dir /a
copy *.log D:\Backup\
del *.tmp
rmdir /S /Q C:\OldFolder
type file.txt
```

**PowerShell:**
```powershell
Get-ChildItem C:\Users\Bob\Documents
Copy-Item *.log D:\Backup\
Select-String -Path C:\Users\Bob\*.txt -Pattern "password" -Recurse
Remove-Item C:\Temp\* -Force
```
** Touching a file in Windows **
```cmd
echo Your Message> <FILE PATH>
type <FILE PATH>
```
---

## References

- [Microsoft Docs: CMD Commands](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands)
- [PowerShell File Cmdlets](https://learn.microsoft.com/en-us/powershell/scripting/samples/working-with-files-and-folders)