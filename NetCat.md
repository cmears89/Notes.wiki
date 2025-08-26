# Netcat (nc) Cheat Sheet

Netcat (`nc`) is a versatile networking utility for reading, writing, and creating TCP/UDP connections.

---

## Basic Usage

```bash
nc [options] [host] [port]
```

---

## 1. **Simple TCP Connection (Client Mode)**

Connect to a server on port 80:
```bash
nc example.com 80
```

---

## 2. **Listen for Incoming Connections (Server Mode)**

Listen on port 1234:
```bash
nc -l 1234
```
*On some systems (like BSD/macOS), use:*
```bash
nc -l -p 1234
```

---

## 3. **Send a File**

Send `file.txt` to a listening host:
**Sender:**
```bash
nc -l 1234 > received.txt
```
**Receiver:**
```bash
nc host_ip 1234 < file.txt
```

---

## 4. **Receive a File**

**Receiver:**
```bash
nc -l 1234 > received.txt
```
**Sender:**
```bash
nc host_ip 1234 < file.txt
```

---

## 5. **Chat Between Two Computers**

**Computer A:**
```bash
nc -l 1234
```
**Computer B:**
```bash
nc computerA_ip 1234
```
Type messages on both terminals.

---

## 6. **Port Scanning**

Scan ports 20-80 on a target host:
```bash
nc -zv example.com 20-80
```
- `-z`: Zero-I/O (scanning only)
- `-v`: Verbose output

---

## 7. **Banner Grabbing**

Check for a service banner (e.g., FTP server):
```bash
nc example.com 21
```
Type any command (like `HELP`) and see the response.

---

## 8. **Transfer Data Over UDP**

Listen on UDP port 1234:
```bash
nc -u -l 1234
```
Send data:
```bash
nc -u host_ip 1234
```

---

## 9. **Create a Simple Web Server**

Serve a file over HTTP:
```bash
while true; do nc -l 8080 < index.html; done
```

---

## 10. **Remote Shell (Security Risk!)**

**Server (with -e option):**
```bash
nc -l -p 4444 -e /bin/bash
```
**Client:**
```bash
nc server_ip 4444
```
> ⚠️ Use with caution! This is a security risk.

### **If your version of netcat does _not_ support `-e` (e.g., Debian/OpenBSD `netcat-openbsd`):**

You can achieve a remote shell using a pipe:
```bash
mkfifo /tmp/f; cat /tmp/f | /bin/bash -i 2>&1 | nc -l -p 4444 > /tmp/f
```
Or, using the recommended alternative:
```bash
nc -l -p 4444 -c "/bin/bash"
```
> On some platforms, `-c` executes the given command, similar to `-e`. If neither is available, use the `mkfifo` workaround above.

Or, sudo apt install ncat
---

## 11. **Timeouts**

Set a timeout for connection:
```bash
nc -w 3 example.com 80
```
(`-w` sets timeout in seconds.)

---

## 12. **Hex Dump Mode**

Show incoming data in hex:
```bash
nc -l 1234 | hexdump -C
```

---

## 13. **Send a Message and Close**

Send a message to a server, then close:
```bash
echo "Hello" | nc example.com 1234
```

---

## References

- [Netcat Man Page](https://linux.die.net/man/1/nc)
- [Netcat Cheat Sheet (PenTestMonkey)](http://pentestmonkey.net/cheat-sheet/netcat-cheat-sheet)
