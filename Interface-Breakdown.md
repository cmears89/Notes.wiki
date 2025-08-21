### Interface Header
```
ens33: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
```
- **ens33**: Interface name.
- **Flags**:  
  - `BROADCAST`: Can send/receive broadcast messages.
  - `MULTICAST`: Supports multicast.
  - `UP`: Interface is enabled.
  - `LOWER_UP`: Physical link is active.
- **mtu 1500**: Maximum Transmission Unit (max packet size).
- **qdisc fq_codel**: Queueing discipline (traffic management algorithm).
- **state UP**: Interface status (UP means operational).
- **group default**: Interface group.
- **qlen 1000**: Queue length (max packets in transmit queue).

---

### Link Layer (MAC address)
```
link/ether 00:0c:29:9a:2d:94 brd ff:ff:ff:ff:ff:ff
```
- **link/ether**: Ethernet interface.
- **00:0c:29:9a:2d:94**: MAC address of the network card.
- **brd ff:ff:ff:ff:ff:ff**: Broadcast MAC address.

---

### IPv4 Address
```
inet 192.168.3.68/24 brd 192.168.3.255 scope global dynamic noprefixroute ens33
   valid_lft 84062sec preferred_lft 84062sec
```
- **inet 192.168.3.68/24**: IPv4 address with subnet mask (/24 = 255.255.255.0).
- **brd 192.168.3.255**: Broadcast address for the subnet.
- **scope global**: Address is globally routable (not local-only).
- **dynamic**: Assigned via DHCP.
- **noprefixroute**: No automatic prefix route added.
- **ens33**: Interface name.
- **valid_lft 84062sec**: Time (seconds) until the address expires.
- **preferred_lft 84062sec**: Preferred time (seconds) until renewal is needed.

```