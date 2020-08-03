### compiling the library yourself:
```
cd /tmp
sudo rm /tmp/rtl-sdr -rf
git clone https://github.com/osmocom/rtl-sdr.git
cd rtl-sdr
mkdir build
cd build
CFLAGS="-march=native" cmake .. -DDETACH_KERNEL_DRIVER=ON
make -j2
sudo cp src/librtlsdr.so.0.6git /usr/lib/arm-linux-gnueabihf
sudo ln -nsf /usr/lib/arm-linux-gnueabihf/librtlsdr.so.0.6git /usr/lib/arm-linux-gnueabihf/librtlsdr.so.0
```

### using precompiled version:
```
wget -O /tmp/librtlsdr.so.0.6git https://github.com/wiedehopf/adsb-scripts/raw/master/librtlsdr.so.0.6git
sudo mv /tmp/librtlsdr.so.0.6git /usr/lib/arm-linux-gnueabihf
sudo chmod a+x /usr/lib/arm-linux-gnueabihf/librtlsdr.so.0.6git
sudo ln -nsf /usr/lib/arm-linux-gnueabihf/librtlsdr.so.0.6git /usr/lib/arm-linux-gnueabihf/librtlsdr.so.0
```

### restore normal library:
```
sudo ln -nsf /usr/lib/arm-linux-gnueabihf/librtlsdr.so.0.6.0 /usr/lib/arm-linux-gnueabihf/librtlsdr.so.0
```