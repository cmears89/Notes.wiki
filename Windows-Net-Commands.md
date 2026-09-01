# Windows `net` Commands Cheat Sheet

The `net` command is a suite of Windows command-line tools for managing users, network resources, services, and more.

---

## User & Account Management

| Action                          | Command                                         |
|----------------------------------|-------------------------------------------------|
| List users                       | `net user`                                      |
| Add user                         | `net user <username> <password> /add`           |
| Delete user                      | `net user <username> /delete`                   |
| Change password                  | `net user <username> <newpassword>`             |
| View user details                | `net user <username>`                           |
| Add user to group                | `net localgroup <groupname> <username> /add`    |
| Remove user from group           | `net localgroup <groupname> <username> /delete` |

---

## Group Management

| Action                          | Command                                         |
|----------------------------------|-------------------------------------------------|
| List local groups                | `net localgroup`                                |
| Create group                     | `net localgroup <groupname> /add`               |
| Delete group                     | `net localgroup <groupname> /delete`            |
| List users in group              | `net localgroup <groupname>`                    |

---

## Service Management

| Action                          | Command                                         |
|----------------------------------|-------------------------------------------------|
| List services                    | `net start`                                     |
| Start a service                  | `net start <servicename>`                       |
| Stop a service                   | `net stop <servicename>`                        |

---

## Share Management

| Action                          | Command                                         |
|----------------------------------|-------------------------------------------------|
| List shares                      | `net share`                                     |
| Create new share                 | `net share <sharename>=<path>`                  |
| Delete share                     | `net share <sharename> /delete`                 |
| View share details               | `net share <sharename>`                         |

---

## Network Connections

| Action                          | Command                                         |
|----------------------------------|-------------------------------------------------|
| View mapped drives               | `net use`                                       |
| Map network drive                | `net use <driveletter>: \\server\share`         |
| Map drive with credentials       | `net use <driveletter>: \\server\share /user:<username> <password>` |
| Disconnect network drive         | `net use <driveletter>: /delete`                |
| Disconnect all drives            | `net use * /delete`                             |

---

## Computer & Domain Info

| Action                          | Command                                         |
|----------------------------------|-------------------------------------------------|
| View computer info               | `net config workstation`                        |
| View domain info                 | `net config server`                             |
| View domain controller           | `net accounts /domain`                          |

---

## Messaging & Sessions

| Action                          | Command                                         |
|----------------------------------|-------------------------------------------------|
| Send message                     | `net send <username> <message>`                 |
| List sessions                    | `net session`                                   |
| Disconnect session               | `net session <computername> /delete`            |

---

## Time Synchronization

| Action                          | Command                                         |
|----------------------------------|-------------------------------------------------|
| View time service status         | `net time`                                      |
| Sync time with server            | `net time \\<servername> /set`                  |

---

## Miscellaneous

| Action                          | Command                                         |
|----------------------------------|-------------------------------------------------|
| View Open Files                  | `net file`                                      |
| Close an open file               | `net file <id> /close`                          |
| View print jobs                  | `net print <sharename>`                         |

---

## Useful Flags

| Flag/Option   | Description                            |
|---------------|----------------------------------------|
| `/add`        | Add user/group/share                   |
| `/delete`     | Delete user/group/share/connection     |
| `/domain`     | Apply command to domain                |
| `/user:<user>`| Specify username for `net use`         |
| `/set`        | Set/synchronize (time, accounts, etc.) |

---
** Examples **
```bash
net user <USER> <PASS> /add
net localgroup Administrators <USER> /add
net share <SHARE>=<PATH> /grant:<USER>,FULL
```
## Resources

- [Microsoft Docs: Net Command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/net)
- [Net User Syntax](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/net-user)
