Useful programs to install on thin client:
* xserver-xorg-core
* lxde-core - minimal desktop envioronment
* acpid - to enable shutdown by power button
* freerdp - connect to Windows terminal servers
* dropbear - enable ssh access to thinclient
* x11vnc - share user session with support, may be used with dropbear to share it securely

Script to include IP and MAC address info into wallpaper with imagemagick:
```
#!/bin/sh

wp=test.jpg
iface=eth0

ip="IP: $(ip a s $iface | grep 'inet ' | tr -s ' ' | cut -d' ' -f3)"
mac="MAC: $(ip a s $iface | grep 'ether' | tr -s ' ' | cut -d' ' -f3 | tr 'a-z' 'A-Z')"

convert -size 640x480 xc:black -fill green -gravity Center -pointsize 25 -font DejaVu-Sans-Mono-Book -annotate 0 "${ip}\n\n${mac}" /home/user/wallpaper.jpg
```
