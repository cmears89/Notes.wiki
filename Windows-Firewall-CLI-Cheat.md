# Windows Firewall Command-Line Cheat Sheet

Windows Firewall can be managed using **netsh** or **PowerShell**.

---

## 1. Check Firewall Status

### netsh
netsh advfirewall show allprofiles

### PowerShell
Get-NetFirewallProfile

---

## 2. Enable/Disable Firewall

### netsh
netsh advfirewall set allprofiles state on
netsh advfirewall set allprofiles state off

### PowerShell
Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled True
Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled False

---

## 3. Allow Program or Port

### Allow a Program
netsh advfirewall firewall add rule name="MyApp" dir=in action=allow program="C:\Path\app.exe" enable=yes

### Allow a Port
netsh advfirewall firewall add rule name="Allow80" protocol=TCP dir=in localport=80 action=allow

### PowerShell (equivalent)
New-NetFirewallRule -DisplayName "Allow80" -Direction Inbound -Protocol TCP -LocalPort 80 -Action Allow

---

## 4. Block Program or Port

### Block a Program
netsh advfirewall firewall add rule name="BlockApp" dir=out action=block program="C:\Path\badapp.exe" enable=yes

### Block a Port
netsh advfirewall firewall add rule name="Block21" protocol=TCP dir=in localport=21 action=block

### PowerShell
New-NetFirewallRule -DisplayName "Block21" -Direction Inbound -Protocol TCP -LocalPort 21 -Action Block

---

## 5. Delete Rules

### netsh
netsh advfirewall firewall delete rule name="Allow80"

### PowerShell
Remove-NetFirewallRule -DisplayName "Allow80"

---

## 6. Show Current Rules

### netsh
netsh advfirewall firewall show rule name=all

### PowerShell
Get-NetFirewallRule

---

## 7. Reset Firewall

### netsh
netsh advfirewall reset

---

## 8. Profiles Quick Reference

| Profile   | Description |
|-----------|-------------|
| **Domain** | When joined to a domain |
| **Private** | Trusted networks (e.g., home) |
| **Public** | Untrusted networks (e.g., coffee shop Wi-Fi) |

---

## 9. Examples

Allow inbound SSH (port 22):
netsh advfirewall firewall add rule name="SSH" dir=in action=allow protocol=TCP localport=22

Block outbound FTP (port 21):
netsh advfirewall firewall add rule name="BlockFTP" dir=out action=block protocol=TCP localport=21

Allow ICMP (ping):
netsh advfirewall firewall add rule name="Allow Ping" protocol=icmpv4:8,any dir=in action=allow

---

 **Tips:**
- Use `/?` after any `netsh` or PowerShell cmdlet for detailed help.  
- PowerShell is preferred in modern Windows (Win8+).  
