#### List interfaces
```
tcpdump -D
```

#### See entire packet payload
```
sudo tcpdump -nvvvX -i eth0 host 192.168.1.2 port 8080
```

#### Man page
https://www.tcpdump.org/manpages/tcpdump.1.html


#### install inside Debian Stretch based docker image
```
wget http://ftp.de.debian.org/debian/pool/main/libp/libpcap/libpcap0.8_1.8.1-3_amd64.deb
wget http://ftp.de.debian.org/debian/pool/main/t/tcpdump/tcpdump_4.9.2-1~deb9u1_amd64.deb
dpkg -i libpcap0.8_1.8.1-3_amd64.deb  tcpdump_4.9.2-1_deb9u1_amd64.deb
```

