# OpenVPN Tunnel Cheat Sheet

This cheat sheet covers the essential steps to set up an OpenVPN tunnel between two Linux machines: a **server** and a **client**.

---

## 1. **Install OpenVPN**

**Both Server & Client:**
```bash
sudo apt update
sudo apt install openvpn easy-rsa
```

---

## 2. **Set Up the CA and Certificates**

### On the **Server**:

#### Initialize Easy-RSA
```bash
make-cadir ~/openvpn-ca
cd ~/openvpn-ca
```

#### Build the CA
```bash
./easyrsa init-pki
./easyrsa build-ca
```

#### Create Server & Client Certificates
```bash
./easyrsa gen-req server nopass
./easyrsa gen-req client1 nopass
```

#### Sign Certificates
```bash
./easyrsa sign-req server server
./easyrsa sign-req client client1
```

#### Generate Diffie-Hellman Parameters & TLS Key
```bash
./easyrsa gen-dh
openvpn --genkey --secret ta.key
```

#### Directory Summary
- `pki/ca.crt` (CA Certificate)
- `pki/issued/server.crt` & `pki/private/server.key`
- `pki/issued/client1.crt` & `pki/private/client1.key`
- `pki/dh.pem`, `ta.key`

---

## 3. **Configure the OpenVPN Server**

Create `/etc/openvpn/server.conf`:

```conf
port 1194
proto udp
dev tun
ca ca.crt
cert server.crt
key server.key
dh dh.pem
tls-auth ta.key 0
server 10.8.0.0 255.255.255.0
ifconfig-pool-persist ipp.txt
push "redirect-gateway def1 bypass-dhcp"
push "dhcp-option DNS 8.8.8.8"
keepalive 10 120
cipher AES-256-CBC
persist-key
persist-tun
status openvpn-status.log
verb 3
```

---

## 4. **Transfer Certificates & Keys to the Client**

**From Server to Client:**
- `ca.crt`
- `client1.crt`
- `client1.key`
- `ta.key`

Transfer securely, e.g., via scp:
```bash
scp ca.crt client1.crt client1.key ta.key user@client:/etc/openvpn/
```

---

## 5. **Configure the OpenVPN Client**

Create `/etc/openvpn/client.conf`:

```conf
client
dev tun
proto udp
remote SERVER_PUBLIC_IP 1194
resolv-retry infinite
nobind
persist-key
persist-tun
ca ca.crt
cert client1.crt
key client1.key
tls-auth ta.key 1
cipher AES-256-CBC
verb 3
```

Replace `SERVER_PUBLIC_IP` with your server's actual public IP address.

---

## 6. **Enable IP Forwarding and Firewall Rules (Server)**

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```
Add to `/etc/sysctl.conf` to make persistent:
```
net.ipv4.ip_forward=1
```
Set firewall rules (adjust interface names as needed):
```bash
sudo iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o eth0 -j MASQUERADE
```
Save the rules.

---

## 7. **Start OpenVPN Services**

**Server:**
```bash
sudo systemctl start openvpn@server
sudo systemctl enable openvpn@server
```

**Client:**
```bash
sudo systemctl start openvpn@client
sudo systemctl enable openvpn@client
```

---

## 8. **Verify Tunnel**

- Check IP address: `ip a`
- Ping across tunnel: `ping 10.8.0.1` (server) or `ping 10.8.0.x` (client)

---

## 9. **Troubleshooting**

- Check logs: `sudo journalctl -u openvpn@server` and `sudo journalctl -u openvpn@client`
- Verify firewall and routing.
- Ensure certificates and keys match on both sides.

---

**References**:
- [OpenVPN Official Documentation](https://openvpn.net/community-resources/how-to/)
- [Ubuntu OpenVPN Guide](https://help.ubuntu.com/community/OpenVPN)
