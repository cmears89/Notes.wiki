# Quick Reference: Common Linux Log Files

Here’s a brief overview of some essential Linux log files and commands:

---

## `dmesg`
- **What:** Kernel ring buffer messages (boot, hardware, drivers).
- **Command:**  
  `dmesg | less` — View kernel messages.
- **Location:** Not a file; output from the kernel (can be logged in `/var/log/dmesg` on some systems).

---

## `syslog`
- **What:** General system log; covers system-wide messages/services.
- **Location:**  
  `/var/log/syslog` (Debian/Ubuntu)  
  `/var/log/messages` (RedHat/CentOS)
- **Command:**  
  `tail -f /var/log/syslog`

---

## `wtmp`
- **What:** Binary log of all logins, logouts, system boots/shutdowns.
- **Location:**  
  `/var/log/wtmp`
- **View with:**  
  `last` — Shows login history.

---

## `btmp`
- **What:** Binary log of failed login attempts.
- **Location:**  
  `/var/log/btmp`
- **View with:**  
  `lastb` — Shows failed logins.

---

## `auth.log`
- **What:** Authentication-related events (logins, sudo, ssh, etc.).
- **Location:**  
  `/var/log/auth.log` (Debian/Ubuntu)  
  May appear in `/var/log/secure` on RedHat/CentOS.
- **Command:**  
  `tail -f /var/log/auth.log`

---

## Summary Table

| Log File        | Purpose                      | Location                | View Command         |
|-----------------|-----------------------------|-------------------------|----------------------|
| dmesg           | Kernel messages              | `dmesg` or `/var/log/dmesg` | `dmesg | less`        |
| syslog/messages | System events                | `/var/log/syslog` or `/var/log/messages` | `tail -f /var/log/syslog` |
| wtmp            | Login/logout history         | `/var/log/wtmp`         | `last`               |
| btmp            | Failed login attempts        | `/var/log/btmp`         | `lastb`              |
| auth.log/secure | Authentication events        | `/var/log/auth.log` or `/var/log/secure` | `tail -f /var/log/auth.log` |
