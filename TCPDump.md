# tcpdump Cheat Sheet with Examples

`tcpdump` is a powerful command-line packet analyzer for network troubleshooting and security.

---

## Basic Syntax

```bash
tcpdump [options] [filter]
```

---

## 1. **Capture All Traffic**

```bash
sudo tcpdump
```
Captures all packets on the default network interface.

---

## 2. **Capture on a Specific Interface**

```bash
sudo tcpdump -i eth0
```
Lists all interfaces:
```bash
tcpdump -D
```

---

## 3. **Save Output to File**

```bash
sudo tcpdump -i eth0 -w capture.pcap
```
Read from file:
```bash
tcpdump -r capture.pcap
```

---

## 4. **Filter by Host**

Capture all traffic to or from 192.168.1.5:
```bash
sudo tcpdump host 192.168.1.5
```
Only traffic from that host:
```bash
sudo tcpdump src host 192.168.1.5
```
Only traffic to that host:
```bash
sudo tcpdump dst host 192.168.1.5
```

---

## 5. **Filter by Port**

Capture all traffic on port 80:
```bash
sudo tcpdump port 80
```
Only TCP traffic on port 443:
```bash
sudo tcpdump tcp port 443
```

---

## 6. **Filter by Protocol**

Capture only TCP traffic:
```bash
sudo tcpdump tcp
```
Capture only UDP traffic:
```bash
sudo tcpdump udp
```
Capture only ICMP traffic:
```bash
sudo tcpdump icmp
```

---

## 7. **Limit Number of Packets**

Capture only 10 packets:
```bash
sudo tcpdump -c 10
```

---

## 8. **Verbose Output**

Show more packet details:
```bash
sudo tcpdump -vv
```
Show even more:
```bash
sudo tcpdump -vvv
```

---

## 9. **Display Hex and ASCII**

Show packet contents in hex and ASCII:
```bash
sudo tcpdump -X
```
Show link-level headers:
```bash
sudo tcpdump -XX
```

---

## 10. **Common Filters**

- **Source IP:**  
  ```bash
  sudo tcpdump src 10.0.0.1
  ```
- **Destination IP:**  
  ```bash
  sudo tcpdump dst 8.8.8.8
  ```
- **Subnet/Network:**  
  ```bash
  sudo tcpdump net 192.168.1.0/24
  ```

---

## 11. **Monitor Traffic Between Two Hosts**

```bash
sudo tcpdump host 10.0.0.1 and host 10.0.0.2
```

---

## 12. **Exclude Traffic**

Exclude traffic from an IP:
```bash
sudo tcpdump not host 192.168.1.10
```

---

## 13. **Capture HTTP Traffic**

```bash
sudo tcpdump -i eth0 tcp port 80 -A
```
(`-A` prints packet contents in ASCII)

---

## References

- [tcpdump Man Page](https://linux.die.net/man/8/tcpdump)
- [Wireshark tcpdump Tutorial](https://wiki.wireshark.org/CaptureSetup/TcpDump)
