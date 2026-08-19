# Linux Networking Cheat Sheet

## Interface Management

| Action                       | Command                                |
|------------------------------|----------------------------------------|
| List all interfaces          | `ip addr` or `ifconfig`                |
| Bring up interface           | `sudo ip link set <iface> up`          |
| Bring down interface         | `sudo ip link set <iface> down`        |
| Add IP to interface          | `sudo ip addr add <ip>/<mask> dev <iface>` |
| Remove IP from interface     | `sudo ip addr del <ip>/<mask> dev <iface>` |
| Add a Gateway                | `sudo ip route add default via 192.168.1.254 dev eth0`|
| Show routes                  | `ip route` or `route -n`               |
| Create the Interface         | `sudo ip link add eth2 type dummy`     |

*Example:*
```bash
sudo ip link set eth1 up
sudo ip addr add 192.168.10.5/24 dev eth1
```
For NMCLI

```bash 
sudo nmcli connection add type ethernet ifname ENS_A ipv4.method manual ipv4.addresses IP
sudo nmcli device reapply ENS_A

or
sudo nmcli connection {connection name} up 
```

---

## Displaying Network Connections

### netstat 
| Action                    | Command                                   |
|---------------------------|-------------------------------------------|
| Show all connections      | `netstat -an`                             |
| Show listening ports      | `netstat -tuln`                           |
| Show routing table        | `netstat -r`                              |
| Show PID/program info     | `netstat -tulnp`                          |

### ss (modern replacement for netstat)
| Action                    | Command                                   |
|---------------------------|-------------------------------------------|
| Show all TCP/UDP sockets  | `ss -tuln`                                |
| Show process using port   | `ss -tulnp | grep <port>`                 |
| Show established TCP      | `ss -tn state established`                |
| Show all connections      | `ss -a`                                   |

*Examples:*
```bash
netstat -tulnp | grep 80
ss -tulnp | grep 443
```

---

## Grepping for Ports

| Action                    | Command                                   |
|---------------------------|-------------------------------------------|
| Find process on port 22   | `ss -tulnp | grep :22`                    |
| Find listening UDP ports  | `ss -uln`                                 |
| Find all HTTP/HTTPS       | `netstat -tulnp | grep -E '(:80|:443)'`   |
| Find established SSH      | `ss -tnp | grep :22`                      |

---

## Other Useful Commands

| Action                    | Command                                   |
|---------------------------|-------------------------------------------|
| Show ARP table            | `arp -a`                                  |
| Show active connections   | `lsof -i`                                 |
| Show DNS config           | `cat /etc/resolv.conf`                    |
| Ping a host               | `ping <host>`                             |
| Traceroute to host        | `traceroute <host>`                       |
| Test connectivity         | `nc -zv <host> <port>`                    |
| Show interface stats      | `ip -s link`                              |
| IPv4 Forward              | `sudo sysctl -w net.ipv4.ip_forward=1`    |

---

## Cheat Sheet: Flags & Options

### netstat
| Flag   | Meaning           |
|--------|-------------------|
| -t     | TCP               |
| -u     | UDP               |
| -l     | Listening         |
| -n     | Numeric addresses |
| -p     | Show process info |
| -a     | All sockets       |
| -r     | Routing table     |

### ss
| Flag   | Meaning           |
|--------|-------------------|
| -t     | TCP               |
| -u     | UDP               |
| -l     | Listening         |
| -n     | Numeric addresses |
| -p     | Show process info |
| -a     | All sockets       |
| -s     | Summary           |

---
```
ip route add 192.168.3.0/24 via 192.168.1.254
```
## Resources

- [ip man page](https://man7.org/linux/man-pages/man8/ip.8.html)
- [ss man page](https://man7.org/linux/man-pages/man8/ss.8.html)
- [netstat man page](https://man7.org/linux/man-pages/man8/netstat.8.html)