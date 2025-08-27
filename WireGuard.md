# WireGuard Peer-to-Peer Setup: 2 Clients

###NOTE THE BELOW STEPS FOR KEY GENERATION IS BOOTY CHEEKS USE WG QUICK SETUP OR THIS VIDEO####
---
https://github.com/user-attachments/assets/96ed2734-0d07-4019-9bd0-b30a02698e20
---
## Commands Step by step from Wireguard Quick start video
```
###PEER A###
wg genkey > private
wg pubkey < private
ip link add wg0 type wireguard
ip addr add 10.0.0.1/24 dev wg0
wg set wg0 private-key ./private
ip link set wg0 up
ip addr

wg
interface: wg0
  public key: <Key>
  private key: <Key>
  listening port: 51820

wg set wg0 peer <Peers Public Key> allowed-ips 10.0.0.2/32 endpoint 192.168.1.2:51820
wg set wg0 listen-port 51820


###PEER B###
wg genkey > private
wg pubkey < private
ip link add wg0 type wireguard
ip addr add 10.0.0.2/24 dev wg0
wg set wg0 private-key ./private
ip link set wg0 up
wg
interface: wg0
  public key: <Key>
  private key: <Key>
  listening port: 51820

wg set wg0 peer <Peers Public Key> allowed-ips 10.0.0.1/32 endpoint 192.168.1.1:51820
wg set wg0 listen-port 51820

Ping both from either side and verify that the link is up

```




## BOOTY CHEEKS BELOW BE WARNED I HAVE NOT FULLY TROUBLESHOT WHY THIS DOES NOT WORK

## 1. Key Generation

On **Device 1**:
```bash
wg genkey | tee privatekey | wg pubkey > publickey
```
- Save the contents of `privatekey` and `publickey`.

On **Device 2**:
```bash
wg genkey | tee privatekey | wg pubkey > publickey
```
- Save the contents of `privatekey` and `publickey`.

---

## 2. Configuration Files

### Device 1 (`/etc/wireguard/wg0.conf`)
```ini
[Interface]
PrivateKey = <Device1_PrivateKey>
Address = 10.0.0.1/24
ListenPort = 51820

[Peer]
PublicKey = <Device2_PublicKey>
AllowedIPs = 10.0.0.2/32
Endpoint = <Device2_PublicIP>:51820
PersistentKeepalive = 25
```

### Device 2 (`/etc/wireguard/wg0.conf`)
```ini
[Interface]
PrivateKey = <Device2_PrivateKey>
Address = 10.0.0.2/24
ListenPort = 51820

[Peer]
PublicKey = <Device1_PublicKey>
AllowedIPs = 10.0.0.1/32
Endpoint = <Device1_PublicIP>:51820
PersistentKeepalive = 25
```

> **Replace**  
> - `<Device1_PrivateKey>`, `<Device2_PrivateKey>` with each device’s private key  
> - `<Device1_PublicKey>`, `<Device2_PublicKey>` with each device’s public key  
> - `<Device1_PublicIP>`, `<Device2_PublicIP>` with the public IP address (or DNS) of each device

---

## 3. Start WireGuard

On **both devices** (as root or with sudo):
```bash
sudo wg-quick up wg0
```
- This will bring up the WireGuard interface and establish the connection.

---

## 4. Test the Connection

- Ping the other device’s VPN IP:
  - From Device 1: `ping 10.0.0.2`
  - From Device 2: `ping 10.0.0.1`

---

## 5. Stop the Connection

On both devices (as root or with sudo):
```bash
sudo wg-quick down wg0
```

---

## Troubleshooting Tips
- Ensure UDP port 51820 is open/forwarded on firewalls or routers.
- Check configuration file permissions: `/etc/wireguard/wg0.conf` should be readable only by root.
- Use `sudo wg show` to inspect connection and peer status.

---

## References

- [WireGuard Quickstart](https://www.wireguard.com/quickstart/)
- [WireGuard Documentation](https://www.wireguard.com/)