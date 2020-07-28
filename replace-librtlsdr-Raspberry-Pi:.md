### replace lib Raspberry Pi:
```
wget -O /tmp/librtlsdr.so.0.6git https://github.com/wiedehopf/adsb-scripts/raw/master/librtlsdr.so.0.6git
sudo mv /tmp/librtlsdr.so.0.6git /usr/lib/arm-linux-gnueabihf
sudo chmod a+x /usr/lib/arm-linux-gnueabihf/librtlsdr.so.0.6git
sudo ln -nsf /usr/lib/arm-linux-gnueabihf/librtlsdr.so.0.6git /usr/lib/arm-linux-gnueabihf/librtlsdr.so.0
```


### restore old lib:
```
sudo ln -nsf /usr/lib/arm-linux-gnueabihf/librtlsdr.so.0.6.0 /usr/lib/arm-linux-gnueabihf/librtlsdr.so.0
```