# iptables Configuration Guide

## 1. Set Default Policy to DROP
```bash
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT DROP
```
> This ensures only traffic you allow will be let through.

---

## 2. Allow Key Services: SSH (22), HTTP (80), HTTPS (443), and ICMP (Ping)

```bash
# Allow incoming SSH
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# Allow incoming HTTP
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT

# Allow incoming HTTPS
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# Allow ICMP (ping)
sudo iptables -A INPUT -p icmp -j ACCEPT

# Allow established and related connections
sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A OUTPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
```

---

## 3. Enable Masquerading (NAT) for Outbound Traffic

(Replace `eth0` with your external interface name)
```bash
sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
```

## Enable IP Forwarding and NAT

```bash
sudo sysctl -w net.ipv4.ip_forward=1
sudo iptables -t nat -A POSTROUTING -s 192.168.3.0/24 -o eth1 -j MASQUERADE
sudo iptables -A FORWARD -i eth0 -o eth1 -j ACCEPT
sudo iptables -A FORWARD -i eth1 -o eth0 -j ACCEPT

Example
sudo iptables -t nat -A POSTROUTING -s 192.168.3.0/24 -d 192.168.1.100 -p icmp -j SNAT --to-source 192.168.1.50
```

---

Step 2: Capture Traffic with tcpdump

A. On VLAN 10 (eth0) – Before NAT

This will show packets leaving your VLAN 10 device with the source IP `192.168.3.X`.

```bash
sudo tcpdump -i eth0 -n host 192.168.3.X
```
Replace `192.168.3.X` with your actual host IP.

B. On NAT Interface (eth1) – After NAT

This will show packets as they leave via `eth1`, now with the source IP as `192.168.1.X`.

```bash
sudo tcpdump -i eth1 -n
```
To filter for specific traffic (e.g., ICMP):
```bash
sudo tcpdump -i eth1 icmp
```
---

## 4. Make iptables Rules Persistent

### Ubuntu/Debian
```bash
sudo apt install iptables-persistent
sudo netfilter-persistent save
```
Or save manually:
```bash
sudo iptables-save > /etc/iptables/rules.v4
```

### CentOS/RHEL
```bash
sudo yum install iptables-services
sudo service iptables save
```

---

## 5. Wipe (Flush) a Table

### Flush all rules in the default table:
```bash
sudo iptables -F
```

### Flush all rules in a specific table (example: nat):
```bash
sudo iptables -t nat -F
```

### Delete all user-defined chains:
```bash
sudo iptables -X
```

---

## 6. iptables Flag Cheat Sheet

| Flag/Option          | Purpose                              | Example                          |
|----------------------|--------------------------------------|----------------------------------|
| `-A`                 | Append rule                          | `-A INPUT ...`                   |
| `-I`                 | Insert rule                          | `-I INPUT 1 ...`                 |
| `-D`                 | Delete rule                          | `-D INPUT ...`                   |
| `-P`                 | Set chain policy                     | `-P INPUT DROP`                  |
| `-L`                 | List rules                           | `-L`                             |
| `-F`                 | Flush (remove) all rules             | `-F`                             |
| `-t`                 | Specify table (`filter`, `nat`, etc) | `-t nat ...`                     |
| `-X`                 | Delete user-defined chains           | `-X`                             |
| `-p`                 | Protocol                             | `-p tcp`, `-p udp`, `-p icmp`    |
| `--dport`            | Destination port                     | `--dport 80`                     |
| `--sport`            | Source port                          | `--sport 22`                     |
| `-s`                 | Source IP                            | `-s 192.168.1.1`                 |
| `-d`                 | Destination IP                       | `-d 8.8.8.8`                     |
| `-j`                 | Jump to target (ACCEPT, DROP, etc)   | `-j ACCEPT`                      |
| `-m state`           | Match connection state               | `-m state --state RELATED,ESTABLISHED` |
| `-o`                 | Outgoing interface                   | `-o eth0`                        |
| `-i`                 | Incoming interface                   | `-i ens33`                       |

---

## References
- [iptables man page](https://man7.org/linux/man-pages/man8/iptables.8.html)
- [Ubuntu Community Help: iptables](https://help.ubuntu.com/community/IptablesHowTo)
- [MASQUERADE](https://www.geeksforgeeks.org/linux-unix/using-masquerading-with-iptables-for-network-address-translation-nat/)