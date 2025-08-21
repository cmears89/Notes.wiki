# Windows RegEdit Cheat Sheet

Quick reference for using the Windows Registry Editor (`regedit`) and common Registry operations.

---

## Launching RegEdit

| Method             | Command / Steps                | Description                      |
|--------------------|-------------------------------|----------------------------------|
| Run dialog         | `Win + R` → type `regedit`    | Open Registry Editor.            |
| Command prompt     | `regedit`                     | Launch from CMD.                 |
| PowerShell         | `Start-Process regedit`       | Launch from PowerShell.          |

---

## Navigating Registry Structure

- **HKEY_CLASSES_ROOT (HKCR):** File associations and COM objects.
- **HKEY_CURRENT_USER (HKCU):** User-specific settings.
- **HKEY_LOCAL_MACHINE (HKLM):** Machine-wide settings.
- **HKEY_USERS (HKU):** All user profiles.
- **HKEY_CURRENT_CONFIG (HKCC):** Hardware profile info.

---

## Common Registry File Operations

| Action                    | Command / Steps                                                   | Description                                 |
|---------------------------|-------------------------------------------------------------------|---------------------------------------------|
| Export a key              | Right-click key → Export / `reg export <key> <file.reg>`          | Backup registry key to file.                |
| Import a key              | File → Import / `reg import <file.reg>`                           | Restore registry key from file.             |
| Create new key            | Right-click → New → Key                                           | Add a new subkey.                           |
| Create new value          | Right-click → New → (String, DWORD, etc.)                         | Add a new value under key.                  |
| Edit value                | Double-click value → Edit                                          | Modify value data.                          |
| Delete key or value       | Right-click → Delete                                              | Remove a key or value.                      |

---

## Registry Data Types

| Type         | Description                                 |
|--------------|---------------------------------------------|
| String (REG_SZ)        | Plain text value.                  |
| Binary (REG_BINARY)    | Raw binary data.                   |
| DWORD (REG_DWORD)      | 32-bit integer.                    |
| QWORD (REG_QWORD)      | 64-bit integer.                    |
| Multi-String (REG_MULTI_SZ) | List of strings.             |
| Expandable String (REG_EXPAND_SZ) | String with variables. |

---

## Command Line Registry Editing (`reg.exe`)

| Action                | Command Example                                                                 | Description                        |
|-----------------------|---------------------------------------------------------------------------------|------------------------------------|
| Query value           | `reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion`                      | Display values under key.          |
| Add value             | `reg add HKCU\Software\Test /v MyValue /t REG_SZ /d "TestData"`                 | Create new value.                  |
| Delete value          | `reg delete HKCU\Software\Test /v MyValue /f`                                   | Remove value.                      |
| Delete key            | `reg delete HKCU\Software\Test /f`                                              | Remove key.                        |
| Export key            | `reg export HKCU\Software\Test C:\Test.reg`                                     | Save key to file.                  |
| Import key            | `reg import C:\Test.reg`                                                        | Restore key from file.             |

---

## Useful Registry Paths

| Purpose                    | Key                                                            |
|----------------------------|----------------------------------------------------------------|
| Startup Programs           | `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run`           |
| User Startup               | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`           |
| UAC Settings               | `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`|
| Windows Version Info       | `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion`            |
| Default Programs           | `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\App Paths`     |
| Installed Software         | `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall`     |

---

## Best Practices

- **Backup before changes:** Export affected keys or entire registry.
- **Be precise:** Mistakes can cause system instability.
- **Use caution:** Some changes may require a reboot.
- **Run as Administrator:** Needed for system-wide edits.

---

## References

- [Microsoft Docs: reg.exe](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/reg)
- [Windows Registry Fundamentals](https://docs.microsoft.com/en-us/windows/win32/sysinfo/registry)