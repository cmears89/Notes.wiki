# Windows Remote Execution Cheat Sheet

## 1. PsExec

**PsExec** (Sysinternals) allows remote command execution over SMB.

| Action                         | Command Example                                  |
|---------------------------------|--------------------------------------------------|
| Run command remotely            | `psexec \\TARGET cmd`                            |
| Run as SYSTEM                  | `psexec -s \\TARGET cmd`                         |
| Run interactively               | `psexec -i \\TARGET cmd`                         |
| Run with alternate credentials  | `psexec \\TARGET -u USER -p PASS cmd`            |
| Run command and get output      | `psexec \\TARGET cmd /c "whoami"`                |
| Copy executable and run         | `psexec \\TARGET -c mytool.exe`                  |
| Run PowerShell remotely         | `psexec \\TARGET powershell`                     |
| Run on multiple computers       | `psexec @computers.txt cmd`                      |

**Useful Flags:**
- `-s` : Run as SYSTEM
- `-i` : Run interactively
- `-d` : Don't wait for process to finish
- `-u USER` : Specify username
- `-p PASS` : Specify password
- `-c` : Copy specified executable

---

## 2. SMB (Server Message Block)

**SMB** is used for file sharing, authentication, and remote management.

| Action                         | Command Example                                  |
|---------------------------------|--------------------------------------------------|
| List shares (Windows)           | `net view \\TARGET`                              |
| List shares (Linux)             | `smbclient -L //TARGET -U USER`                  |
| Connect to SMB share (Windows)  | `net use Z: \\TARGET\share /user:USER PASS`      |
| Connect to SMB share (Linux)    | `smbclient //TARGET/share -U USER`               |
| Mount SMB share (Linux)         | `mount -t cifs //TARGET/share /mnt/share -o username=USER,password=PASS` |
| Download file with smbclient    | `smbclient //TARGET/share -U USER -c 'get filename'` |
| Upload file with smbclient      | `smbclient //TARGET/share -U USER -c 'put file'` |
| Enumerate users (enum4linux)    | `enum4linux -U TARGET`                           |
| Enumerate shares (smbmap)       | `smbmap -H TARGET`                               |

**Troubleshooting:**
- Ensure SMB port (445) is open.
- Use `smbstatus` on Linux to see active connections.
- Use `nmap -p 445 --script=smb-enum-shares TARGET` for share enumeration.

---

## 3. DCOM (Distributed Component Object Model)

**DCOM** enables remote execution of COM objects (often used for lateral movement).

| Action                         | Command Example                                  |
|---------------------------------|--------------------------------------------------|
| List DCOM enabled services      | `wmic /node:TARGET service list brief`           |
| Execute remote WMI command      | `wmic /node:TARGET /user:USER /password:PASS process call create "cmd.exe /c whoami"` |
| Execute command via PowerShell  | `Invoke-WmiMethod -Class Win32_Process -Name Create -ArgumentList "cmd.exe /c whoami" -ComputerName TARGET -Credential (Get-Credential)` |
| List remote processes           | `wmic /node:TARGET process list`                 |
| Remote registry query           | `reg query \\TARGET\HKLM\SOFTWARE`               |
| Remote service management       | `sc \\TARGET query`                              |

**Notes:**
- DCOM typically uses ports 135 (RPC), dynamic high ports, and WMI.
- May require firewall changes and admin rights.
- PowerShell Remoting (`Enable-PSRemoting`) is also DCOM-based.

---

## Resources

- [PsExec Documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/psexec)
- [SMB Protocol](https://docs.microsoft.com/en-us/windows/win32/fileio/microsoft-smb-protocol-and-cifs-protocol-overview)
- [DCOM Reference](https://learn.microsoft.com/en-us/windows/win32/com/distributed-component-object-model-dcom)
- [WMIC Command Guide](https://learn.microsoft.com/en-us/windows/win32/wmisdk/wmic)
