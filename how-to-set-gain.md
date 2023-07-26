# How to set gain for ADS-B

## Automatic install scripts for readsb / dump1090-fa, see the respective pages for those scripts:
- https://github.com/wiedehopf/adsb-scripts/wiki/Automatic-installation-for-readsb
- https://github.com/wiedehopf/adsb-scripts/wiki/Automatic-installation-for-dump1090-fa

## readsb install

- Edit `sudo nano /etc/default/readsb`
- restart readsb service: `sudo systemctl restart readsb`


## dump1090-fa add-on install


- Edit `sudo nano /etc/default/dump1090-fa`
- restart readsb service: `sudo systemctl restart dump1090-fa`


## piaware image

```
sudo piaware-config rtlsdr-gain 43.9
sudo systemctl restart dump1090-fa
```