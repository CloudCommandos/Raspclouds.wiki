Journey to set-up Email Server on Raspberry Pi.

# Configuring Raspberry Pi
Flash the Raspberry Pi with the latest Raspbian version. Raspbian Stretch (Release data: 2018-06-27).
Configure the network for Ethernet and Wireless Connection.
The configuration for the network can be done in the following file.

`/etc/network/interface'

Inside the file, interface, add the following lines.
```
auto eth0
iface eth0 inet static
      address 192.168.1.50
      netmask 255.255.255.0

auto wlan0
allow-hotplug wlan0
iface wlan0 inet dhcp
      wpa-ssid "yourSSID"
      wpa-psk "yourWIFIpassword"
```
