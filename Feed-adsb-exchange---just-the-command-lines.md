### ADS-B / beast data with reduced bandwidth

This replaces the socat in the first paragraph, using less bandwidth.


```
git clone https://github.com/adsbxchange/readsb.git
```

Some hints if you have trouble building: https://github.com/wiedehopf/adsb-wiki/wiki/Building-readsb-from-source

```readsb --net --net-only --quiet --net-beast-reduce-interval 0.5 --net-connector feed.adsbexchange.com,30005,beast_reduce_out --net-heartbeat 60 --net-ro-size 1280 --net-ro-interval 0.2 --net-ro-port 0 --net-sbs-port 0 --net-bi-port 0 --net-bo-port 0 --net-ri-port 0 --net-connector 127.0.0.1,30005,beast_in
```

You can also install the package and add this to your command line arguments in the configuration file:
```
--net-beast-reduce-interval 0.5 --net-connector feed.adsbexchange.com,30005,beast_reduce_out 
```

### MLAT

https://github.com/adsbxchange/mlat-client
```
git clone https://github.com/adsbxchange/mlat-client.git
```

```
/usr/bin/mlat-client --input-type dump1090 --no-udp --input-connect localhost:30005 --server feed.adsbexchange.com:31090 --user your_user_123_unique --lat 50.12345 --lon 10.12345 --alt 255m --results beast,connect,localhost:30104 --results basestation,listen,31003
```

Username must be unique, coordinates need to precise to 5 m / 15 ft.
Synchronisation can be checked here: http://adsbx.org/sync

### UUID

adsbexchange would appreciate if you would generate an UUID for the above clients to use, but it's not required at least for now:
```
sudo uuidgen > /boot/adsbx-uuid
```
File location is hard-coded for the moment in mlat-client, for readsb there is the option --uuid-file /usr/local/share/whatever.uuid



### ADS-B / beast data from port 30005 (default port for dump1090)

Uses more bandwidth than using readsb and is NOT recommended.
```
/usr/bin/socat -u TCP:localhost:30005 TCP:feed.adsbexchange.com:30005
```
