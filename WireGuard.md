# WireGuard Peer-to-Peer Setup: 2 Clients

###NOTE THE BELOW STEPS FOR KEY GENERATION IS BOOTY CHEEKS USE WG QUICK SETUP OR THIS VIDEO####
---
https://github.com/user-attachments/assets/96ed2734-0d07-4019-9bd0-b30a02698e20
---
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