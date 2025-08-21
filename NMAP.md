# Nmap Cheat Sheet

A quick reference for common Nmap commands and options, focused on network discovery, service/version detection, vulnerability scans, and stealth techniques.

---

## Basic Scanning

| Action                    | Command                              | Description                                   |
|---------------------------|--------------------------------------|-----------------------------------------------|
| Scan single host          | `nmap <target>`                      | Basic scan of a target IP or hostname.        |
| Scan multiple hosts       | `nmap <target1> <target2>`           | Scan several hosts.                           |
| Scan subnet               | `nmap <network>/24`                  | Scan an entire subnet.                        |
| Scan from file            | `nmap -iL <list.txt>`                | Scan hosts listed in a file.                  |

---

## Port Scanning

| Action                    | Command                              | Description                                   |
|---------------------------|--------------------------------------|-----------------------------------------------|
| Scan specific port        | `nmap -p 80 <target>`                | Scan only port 80.                            |
| Scan port range           | `nmap -p 1-1000 <target>`            | Scan ports 1 through 1000.                    |
| Scan all ports            | `nmap -p- <target>`                  | Scan all 65535 ports.                         |
| Fast scan                 | `nmap -F <target>`                   | Scan top 100 ports quickly.                   |

---

## Service and Version Detection

| Action                    | Command                              | Description                                   |
|---------------------------|--------------------------------------|-----------------------------------------------|
| Service detection         | `nmap -sV <target>`                  | Detect service versions.                      |
| Aggressive scan           | `nmap -A <target>`                   | OS detect, version detect, script scan, traceroute. |
| OS detection              | `nmap -O <target>`                   | Detect target OS.                             |
| Script scan               | `nmap -sC <target>`                  | Run default scripts.                          |

---

## Host Discovery

| Action                    | Command                              | Description                                   |
|---------------------------|--------------------------------------|-----------------------------------------------|
| Ping scan                 | `nmap -sn <target>`                  | Discover live hosts only (no port scan).      |
| ARP scan (local network)  | `nmap -PR <target>`                  | ARP host discovery on LAN.                    |
| Disable ping              | `nmap -Pn <target>`                  | Treat hosts as online; skip host discovery.   |

---

## Stealth & Evasion

| Action                    | Command                              | Description                                   |
|---------------------------|--------------------------------------|-----------------------------------------------|
| SYN scan (stealth)        | `nmap -sS <target>`                  | Stealthy TCP SYN scan.                        |
| UDP scan                  | `nmap -sU <target>`                  | Scan UDP ports.                               |
| Fragment packets          | `nmap -f <target>`                   | Fragment packets for IDS evasion.             |
| Spoof source IP           | `nmap -S <spoofIP> <target>`         | Spoof source IP address.                      |
| Set scan timing           | `nmap -T4 <target>`                  | Set scan speed (T0-slowest, T5-fastest).      |
| Randomize scan order      | `nmap --randomize-hosts <target>`    | Randomize host scan order.                    |

---

## Output & Reporting

| Action                    | Command                              | Description                                   |
|---------------------------|--------------------------------------|-----------------------------------------------|
| Save normal output        | `nmap -oN output.txt <target>`        | Save results as normal text.                  |
| Save XML output           | `nmap -oX output.xml <target>`        | Save results as XML.                          |
| Save grepable output      | `nmap -oG output.grep <target>`       | Save results in grepable format.              |
| Verbose output            | `nmap -v <target>`                    | Increase verbosity.                           |

---

## Vulnerability & NSE Scripts

| Action                    | Command                              | Description                                   |
|---------------------------|--------------------------------------|-----------------------------------------------|
| Run default scripts       | `nmap -sC <target>`                  | Run default NSE scripts.                      |
| Run specific script       | `nmap --script=<script> <target>`    | Run a specific script (e.g., `smb-vuln*`).    |
| Script category           | `nmap --script vuln <target>`        | Run all vulnerability scripts.                |
| List scripts              | `ls /usr/share/nmap/scripts/`        | Show installed NSE scripts.                   |

---

## Examples

```bash
nmap --script smb-enum-shares,smb-enum-users -p 445 <target> #Checks Null SMB Login
nmap -A -T4 10.10.10.1           # Aggressive scan with OS and version detection
nmap -p 80,443,445 192.168.1.1   # Scan common web and SMB ports
nmap --script smb-vuln* 10.0.0.5 # Run all SMB vulnerability scripts
nmap -sn 192.168.1.0/24          # List live hosts in subnet
nmap -sU -p 53,161 10.0.0.10     # Scan DNS and SNMP UDP ports
```

---

## Useful Options

| Option         | Description                  |
|----------------|-----------------------------|
| `-sS`          | TCP SYN (stealth) scan      |
| `-sT`          | TCP connect scan            |
| `-sU`          | UDP scan                    |
| `-sV`          | Service version detection   |
| `-O`           | OS detection                |
| `-A`           | Aggressive scan             |
| `-Pn`          | No ping                     |
| `-T0..5`       | Timing (0-paranoid, 5-insane)|
| `-v`, `-vv`    | Verbose output              |
| `-oN`, `-oX`, `-oG` | Output formats         |

---

## References

- [Nmap Documentation](https://nmap.org/docs.html)
- [NSE Script Library](https://nmap.org/nsedoc/)
- [Nmap Book](https://nmap.org/book/)
