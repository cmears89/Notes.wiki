SSH Notes
[Handy SSH Page](https://quickref.me/ssh.html)
### Reverse
```
  ssh -R destination port:local address: local port username@ip
```
### Local
```
  ssh -L local port: local address: remote port  username@ip
```
### Jump
```
 ssh -J user@ip user@ip   

Don't forget you can jump a local/remote shell
```
### SSH Files 
```
SSH Files are located at /etc/ssh
 
Can drop user config at users home directory/.ssh  
```
### SSH User Config format
```
#--------Host1
Host Pi
   HostName 192.168.X.X
   User collin
   Port 22

#------Host2
Host Zima
   HostName 192.168.X.X
   User cmears
   Port 22
   ProxyJump Pi
```
---
### Configuring Host to allow port forwarding
```bash
sudo nano /etc/ssh/sshd_config

# Find the folowing to lines uncomment and change to yes
AllowTcpForwarding yes
GatewayPorts yes

sudo systemctl restart ssh
```
```bash
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-forward.conf
sudo sysctl -w net.ipv4.ip_forward=1
```