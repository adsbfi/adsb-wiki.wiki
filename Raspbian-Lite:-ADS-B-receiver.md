**Most of this guide also works on other Debian / Ubuntu systems:**
- Only the following parts work on a Debian / Ubuntu system: readsb, tar1090, adsbexchange feed, graphs1090, airspy-conf, biastee, autogain.
- the other software mentioned will only run on a Raspberry Pi (there are ways around this but it's not simple)

If you don't have the required hardware yet have a look at this shopping list: https://github.com/wiedehopf/adsb-wiki/wiki/adsb-receiver-shopping-list


## 1. Get Raspberry Pi OS Lite / Raspbian Lite and image to the sd-card

Use the Raspberry Pi Imager:
- https://www.raspberrypi.org/software/ (In the imager select Raspberry Pi OS (other) --> Raspberry Pi OS Lite)

Or download Raspberry Pi OS Lite and write it to the sd-card with your preferred application:
- https://www.raspberrypi.org/software/operating-systems/#raspberry-pi-os-32-bit

If you need extra hints, check the install / imaging guide:
- https://www.raspberrypi.org/documentation/installation/installing-images/README.md

Configuration without connectin a monitor / keyboard to the RPi:
- Remove the sd-card and connect it again to your computer
- Then configure using text files on the visible partition, for details see these 2 links:
- https://www.raspberrypi.org/documentation/configuration/wireless/headless.md
- https://www.raspberrypi.org/documentation/remote-access/ssh/ (skip to point 3. on that page)

On first boot after writing the sd-card image it can take up to 5 minutes for the Raspberry Pi to initialize.
This is usually finished once the green LED stops blinking as much. (technical detail: the main partition is enlarged which can take some time)

Now connect via SSH and log in with user pi and password raspberry. It's advisable to change the password by typing the command `passwd`.

All logs you need should be available via journalctl and are stored in memory / lost on reboot.
So to reduce disk writes to the sd-card it's advisable to remove rsyslog as it's not really needed:

 `sudo apt remove rsyslog -y`


## 2. Decoder to talk to the SDR
ONLY ONE decoder can use the SDR, choose one of the following:

- https://github.com/wiedehopf/adsb-scripts/wiki/Automatic-installation-for-readsb (recommended by the author of this page)
- https://github.com/wiedehopf/adsb-scripts/wiki/Automatic-installation-for-dump1090-fa
- somewhat manual instead of script: https://github.com/wiedehopf/adsb-wiki/wiki/Building-readsb-from-source
- For the local map and the graphs to have all functions it's important to set the location as described in whichever of the links above you choose

- ISSUES? Try a reboot and try again if it's not working. (there can be permission issue with the SDR when librtlsdr was installed the first time on the system)

#### piaware sd-card users

If you use a piaware sd-card image, don't do any of the steps above, all the stuff below should work the same.
Obviously the steps to feed FA aren't relevant any more as that's already happening.
978 will work a bit different.

#### Airspy users ONLY

After installing the decoder of your choice, run airspy-conf: https://github.com/wiedehopf/airspy-conf#airspy-conf

#### rtl-sdr v3 bias-t

If you need to enable the bias-t on the rtl-sdr v3 SDR, try this: https://github.com/wiedehopf/adsb-wiki/wiki/RTL-Bias-Tee

## 3. Tar1090, webinterface with many more features than the dump1090-fa/SkyView interface:

- requires decoder readsb or dump1090-fa
- automatically installed with the readsb install script linked above
- check out this cool feature of tar1090: https://github.com/wiedehopf/tar1090#heywhatsthatcom-range-outline

https://github.com/wiedehopf/tar1090#tar1090

## 4. Feed [adsbexchange.com](https://www.adsbexchange.com) (optional)

Install the adsbexchange feed client:
- https://github.com/adsbxchange/adsb-exchange#install-the-adsbexchange-feed-client

Should get you MLAT results on your local map if there are ModeS aircraft without ADS-B in your area and the coverage is sufficient.

Optional adsbexchange online map for your receiver (simple way to show someone else what you receive):
- https://github.com/adsbxchange/adsbexchange-stats

## 5. Automatic gain optimization (optional, highly recommended)

If you don't want to optimize gain manually, install this and it will slowly get to the right setting:
https://github.com/wiedehopf/adsb-scripts/wiki/Automatic-gain-optimization-for-readsb-and-dump1090-fa

## 6. Graphs1090: Get some proper statistics (optional)

https://github.com/wiedehopf/graphs1090#graphs1090

## 7. Other feed clients (optional)

When asked, specify a network Beast receiver IP 127.0.0.1 port 30005 (beast protocol).
Specifying DVB-T will interfere with the decoder you already installed.

In case one of the feed clients (RB24, FR24) screws with your decoder, use the Automatic install script for the decoder again, it usually fixes your configuration for you.

The planefinder feed client usually doesn't interfere, same as always: don't install an extra dump1090, you already have a decoder.

### 8. Feed Flightaware (optional)

```
wget -O /tmp/piaware-repo.deb https://flightaware.com/adsb/piaware/files/packages/pool/piaware/p/piaware-support/piaware-repository_4.0_all.deb
sudo dpkg -i /tmp/piaware-repo.deb
sudo apt update
sudo apt install piaware
```

Once you are receiving aircraft on your local map for a couple of minutes, you can link it to your account if you're into that: https://flightaware.com/adsb/piaware/claim

See also: https://flightaware.com/adsb/piaware/install

If you're keen on keeping your stats, you'll have to use the feeder-id from the stats page you want to keep and configure piaware to use that id: https://discussions.flightaware.com/t/for-beginners-how-to-get-back-existing-station-number-in-a-fresh-install/30981/

### 9. 978 / UAT (only used in the USA)
For a dual 1090 / 978 system add this stuff: https://github.com/wiedehopf/adsb-wiki/wiki/Installing-dump978-fa-and-feeding-adsbexchange-with-UAT-traffic

### 10. Feed FR24 (optional)

I'd recommend installing fr24 like this without using their debian package.
If you have issues with the most recent version, use the wget line for the slightly older version.

```
sudo apt update
sudo apt install -y perl wget
sudo apt remove -y fr24feed
sudo adduser --system --no-create-home fr24
sudo rm /tmp/fr24 -rf
mkdir /tmp/fr24
cd /tmp

# slightly older version if you have issues with the current one:
wget -O fr24.deb https://repo-feed.flightradar24.com/rpi_binaries/fr24feed_1.0.27-2_armhf.deb
# or current version:
wget -O fr24.deb https://repo-feed.flightradar24.com/rpi_binaries/fr24feed_1.0.26-9_armhf.deb


dpkg -x fr24.deb fr24
sudo cp -f fr24/usr/bin/fr24feed* /usr/bin
sudo wget -O /etc/systemd/system/fr24feed.service https://raw.githubusercontent.com/wiedehopf/adsb-scripts/master/fr24feed.service
sudo systemctl enable fr24feed

# Configure fr24feed (choose the settings as described below):

sudo fr24feed --signup; sudo systemctl restart fr24feed
```

Choose settings as follows (if not mentioned, it's up to you to decide)
```
Would you like to use autoconfig (*yes*/no)$:
no

Step 4.1 - Receiver selection:
Enter your receiver type (1-7)$:
4

Step 4.2 - Please select connection type:
Enter your connection type (1-2)$:
1

Step 4.3A - Please enter your receiver's IP address/hostname (127.0.0.1 means this computer, use 127.0.0.1, don't use the local network IP)
127.0.0.1

Step 4.3B - Please enter your receiver's data port number
30005

Step 5.1 - Would you like to enable RAW data feed on port 30334 (yes/no)$:
no

Step 5.2 - Would you like to enable Basestation data feed on port 30003 (yes/no)$:
no

Step 6 - Please select desired logfile mode:
0

```
* Reconfigure: as the initial configuration above:
```
sudo fr24feed --signup; sudo systemctl restart fr24feed
```



* Check status / logs:
```
sudo fr24feed-status
sudo journalctl -u fr24feed --no-pager
```

* Disabling / removing fr24feed:
```
sudo systemctl disable --now fr24feed
```


### Potential workaround losing network connectivity due to dhcpcd:
* [[Raspbian dropping off the network potential workaround]]

### Static IP address
[[Static IP]]


### Pihole websites not working, fix:
```
echo 'server.modules += ("mod_alias")' | sudo tee /etc/lighttpd/external.conf
sudo systemctl restart lighttpd
```