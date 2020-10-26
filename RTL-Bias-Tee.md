## Script that works for readsb and dump1090-fa


Enable bias-tee while readsb/dump1090-fa service is running:
```
curl https://raw.githubusercontent.com/wiedehopf/adsb-scripts/master/biastee-enable.sh | sudo bash
```

Disable the automatic biastee enabling done by the script above:
```
curl https://raw.githubusercontent.com/wiedehopf/adsb-scripts/master/biastee-disable.sh | sudo bash
```

## dump1090-fa

Originally in 2017 @obj (Oliver Jowett) has proposed a method to turn on bias-t by adding a command in dump1090-fa.service.

[ **https://discussions.flightaware.com/t/enable-biast-on-rtl-sdr-v3-before-dump-fa-piaware-start/20046/2** ](https://discussions.flightaware.com/t/enable-biast-on-rtl-sdr-v3-before-dump-fa-piaware-start/20046/2)

Subsequently in mid 2018 RTL-SDR Blog posted this method on their web page.

## dump1090-mutability ver 1.15~dev

The method proposed for dump1090-fa does not apply to dump1090-mutability, as dump-mutab does not have a service file, and instead is started by its init file in rc.d folder.

In mid 2018, I have proposed to add bias-t startup command in init file of dump1090-mutability ver 1.15~dev.

[ <strong>RTL-SDR V3 Dongle
Enabling Auto Switch-ON of Bias-T in dump1090-mutability v1.15~dev.</strong> ](https://forum.flightradar24.com/threads/10232-How-to-Install-dump1090-mutability_1-15-dev-on-RPi?p=104715&amp;viewfull=1#post104715)

## Flightradar24’s Pi24 image

Worst case is that of Pi24 image.
The default startup of it’s dump1090-mutability ver 1.14 at boot is ***blocked** by FR24 programmers* . It is configured to be started by fr24feed, with all the necessary config parameters supplied by fr24feed, and NOT by init file of dump1090-mut.

Due to above, in mid 2018 I have proposed to add bias-t startup command in service file of fr24feed.

[ **RTl_SDR v3 bias tee power on/off Raspberry pi** ](https://forum.flightradar24.com/threads/11826-RTl_SDR-v3-bias-tee-power-on-off?p=104294&amp;viewfull=1#post104294)

