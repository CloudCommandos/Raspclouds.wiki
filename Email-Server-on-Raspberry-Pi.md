Journey to set-up Email Server on Raspberry Pi.

# Configuring Raspberry Pi
Flash the Raspberry Pi with the latest Raspbian version. Raspbian Stretch (Release data: 2018-06-27).

## Configure the network for Ethernet and Wireless Connection.
Use `rasp-config` to set up keyboard and wifi country.

The configuration for the network can be done in the following file.

`/etc/network/interface`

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
Once the configuration for the network is done, do a reboot. Use `ifconfig` to check if a ip address is assigned to wlan0.

## Update Raspberry Pi
To update the Raspberry Pi, use `apt-get update` and thereafter `apt-get upgrade`.

If there is any error message during `apt-get update`, such as `E: Failed to fetch http://103.1.138.146... Hash Sum mismatch`. This error might be caused by the ISP, M1.
Check the repository list, `/etc/apt/sources.list.d/raspi.list`, if the link is "http://..." change to "http**s**://"..

# Setting up Postfix
Postfix is an application for sending and receiving of email using Simple Mail Transfer Protocol (SMTP).
To install Postfix, use the following command:
`apt-get install postfix`
On the first prompt, select "Internet Sites" and key in your own domain.

The configuration on postfix can be found at `/etc/postfix/main.cf`