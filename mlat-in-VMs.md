MLAT in virtual machines often doesn't work correctly due to the USB having too much latency.
Possible solutions will be listed here:


### proxmox
General portmapping, doesn't always fix the issue:
- https://pve.proxmox.com/wiki/USB_physical_port_mapping


### ESXI

Issue the following command ESXi host to switch back to the legacy USB driver which can sometimes solve the issue:

```
esxcli system module set -m=vmkusb -e=FALSE
```
