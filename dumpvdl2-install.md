Simple installer for dumpvdl2 including a service that feeds acars.io


### Install
```
wget -nv -O /tmp/dumpvdl2-install.sh https://raw.githubusercontent.com/wiedehopf/adsb-scripts/master/dumpvdl2/install.sh
sudo bash /tmp/dumpvdl2-install.sh
sudo reboot
```

### Configuration
```
sudo nano /etc/default/dumpvdl2
```
Ctrl-o and enter to save, Ctrl-x to exit

To activate the settings, restart the service:
```
sudo systemctl restart dumpvdl2
```

### Check the log for errors and follow along with received messages
```
sudo journalctl -ef -u dumpvdl2

```

### Removal
```
wget -q -O /tmp/dumpvdl2-remove.sh https://raw.githubusercontent.com/wiedehopf/adsb-scripts/master/dumpvdl2/remove.sh
sudo bash /tmp/dumpvdl2-remove.sh
