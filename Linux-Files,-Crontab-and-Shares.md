**Connecting to CIF Share**

```bash
sudo systemctl enable smbd
sudo systemctl is-enabled smbd   
```

```bash
sudo mkdir -p <FILE PATH>
sudo mount -t cifs //<IP>/<SHARED FOLDER> <PATH ON LINUX> \
  -o username=$USER,password=$PASS,vers=3.0
ls <FILE PATH>
```

**Root cronjob**
```bash
sudo crontab -e
*/3 * * * * /usr/sbin/ip addr show eth0 >> <PATH> 2>&1
```
The above command shows to check interface every 3 min and cat it to a file