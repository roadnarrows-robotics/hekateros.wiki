# Overview
Hekateros is designed to be networked. ROS requires some networking functions, even if the network is an internal, stand-alone network. Moreover, like all modern computing devices, software updates and new applications require Internet connection.

Hekateros comes equipped with two network-ready interfaces:
* 100Mbps Ethernet. The RJ-45 Ethernet receptacle is located at the base of the Hekateros.
* 54Mbps WiFi 802.11bg. The antenna is located on the Hekateros equipment deck.

Hekateros also has Bluetooth and USB. Both can be configured, with work, as a network interface. Pero ¿por qué?

## Contents
* [**Background**](https://github.com/roadnarrows-robotics/hekateros/wiki/Network#-background)
* [**Default Configuration**](https://github.com/roadnarrows-robotics/hekateros/wiki/Network#-default-configuration)
* [**WiFi Managed**](https://github.com/roadnarrows-robotics/hekateros/wiki/Network#-configure-for-wifi-managed)
* [**WiFi Ad Hoc**](https://github.com/roadnarrows-robotics/hekateros/wiki/Network#-configure-for-wifi-ad-hoc)
* [**Ethernet P2P**](https://github.com/roadnarrows-robotics/hekateros/wiki/Network#-configure-for-ethernet-point-to-point)
* [**Standalone**](https://github.com/roadnarrows-robotics/hekateros/wiki/Network#-configure-for-standalone)
* [**Change Host Name**](https://github.com/roadnarrows-robotics/hekateros/wiki/Network#-change-host-name)

## Background
#### "Typical" Organization Network
Although networks have many, often complex, configurations, the functional components depicted in the cartoon graphic below are typically present. The Hekateros default network configuration should allow plug-n-play within this network.
![Typical Network](https://github.com/roadnarrows-robotics/hekateros/wiki/images/NetworkTypical.png)
#### Relevant Configuration Files
<table>
<tr><td>/etc/hostname</td><td>The computer network host name.</td></tr>
<tr><td>/etc/hosts</td><td>The hosts file contains host name to address mappings. Usually these mapping preempt DNS look up.</td></tr>
<tr><td>/etc/dhcp/dhclient.conf</td><td>DHCP client configuration file.</td></tr>
<tr><td>/etc/network/interfaces</td><td>This file contains network interface configuration information.</td></tr>
<tr><td>/etc/wpa_supplicant.conf</td><td>Configuration file for <em>wpa_supplicant</em> - the WiFi Protected Access security client.</td></tr>
</table>

#### Notation Conventions
All commands in the following sections will either be executed on the Hekateros embedded target COM
or on the Hekateros networked host client.
```bash
robot@hekateros:~$       # target via ssh
root@hekateros:~#        # target via console port
user@host:~$             # host
```

**&#8658; Note:**
The shell prompt strings are used to indicate which node the commands are to be executed. The actual prompts may differ.
 
**&#8658; Note:**
Users should have a basic understanding of Linux, _bash_ shell, and a text editor (e.g. _vi_) before proceeding.

***
## &#9733; Default Configuration
![Ethernet DHCP](https://github.com/roadnarrows-robotics/hekateros/wiki/images/HekaterosWiredConnection.png)
By default, the Hekateros is configured with:
* the WiFi interface disabled
* the Ethernet interface automatically enabled
* DHCP address assignment
* the host name of _hekateros_.

#### Default Interfaces File
```bash
robot@hekateros:~$ cat /etc/network/interfaces
# interfaces(5) file used by ifup(8) and ifdown(8)
#allow-hotplug wlan0

auto eth0
iface eth0 inet dhcp

#auto wlan0
#iface wlan0 inet dhcp
#      pre-up wpa_supplicant -Dwext -iwlan0 -c/etc/wpa_supplicant.conf -B
#      down killall wpa_supplicant
robot@hekateros:~$
```

***
## &#10687; Configure for WiFi Managed
![WiFi Managed](https://github.com/roadnarrows-robotics/hekateros/wiki/images/HekaterosWiFiConnection.png)
### &#9654; 1. Save a backup of wpa_supplicant.conf file
```bash
root@hekateros:~# cp /etc/wpa_supplicant.conf /etc/wpa_supplicant.conf.sav
```
### &#9654; 2. Write a configuration file for WPA security
```bash
root@hekateros:~# wpa_passphrase MYNETWORK PASSPHRASE  > /etc/wpa_supplicant.conf
root@hekateros:~# sed -i 's/#//g' /etc/wpa_supplicant.conf
```
Where MYNETWORK is the SSID of your network and PASSPHRASE is the corresponding password.
### &#9654; 3. Modify the interfaces file
```bash
root@hekateros:~# vi /etc/network/interfaces
# <contents of file>
# uncomment/create the wlan0 stanza
auto wlan0
iface wlan0 inet dhcp
      pre-up wpa_supplicant -Dwext -iwlan0 -c/etc/wpa_supplicant.conf -B
      down killall wpa_supplicant
# comment out the eth0 stanza
# save quit
root@hekateros:~#
```
### &#9654; 4. Reboot
```bash
root@hekateros:~# reboot
```
### &#9654; 5 Verify
```bash
user@host$ ping hek-red
PING hekateros (w.x.y.z) 56(84) bytes of data.
64 bytes from hekateros (w.x.y.z): icmp_req=1 ttl=64 time=0.050 ms
...
<CTRL-C>
user@host$
```

***
## &#10687; Configure for WiFi Ad Hoc
![WiFi Ad Hoc](https://github.com/roadnarrows-robotics/hekateros/wiki/images/HekaterosWiFiAdHocConnection.png)

In the following example, the Hekateros and host client wireless LAN nodes will be configured as a ad-hoc network with static IP addressing.

**&#8658; Note:**
Target software updates are not possible unless the host provides DNS and gateway services.

**&#8658; Note:**
WiFi security is not possible in ad-hoc mode.

**&#8658; Note:**
DHCP is possible if the Hekateros host supports a DHCP server such as _dnsmasq_.

### &#9654; 1. Save a backup of interfaces file
##### Target:
```bash
root@hekateros:~# cp /etc/network/interfaces /etc/network/interfaces.sav
```
##### Host:
```bash
user@host:~$ sudo cp /etc/network/interfaces /etc/network/interfaces.sav
```
### &#9654; 2. Modify interfaces file
##### Target:
```bash
root@hekateros:~# vi /etc/network/interfaces
# <contents of file>
# comment out the existing eth0 and wlan0 stanzas
# add the following stanza
auto wlan0
iface wlan0 inet static
    address 192.168.1.2
    netmask 255.255.255.0
    wireless-channel 1
    wireless-essid MYNETWORK
    wireless-mode ad-hoc
# save quit
root@hekateros:~#
```
##### Host:
```bash
user@host:~$ sudo vi /etc/network/interfaces
# <contents of file>
# comment out the existing eth0 and wlan0 stanzas
# add the following stanza
auto wlan0
iface wlan0 inet static
    address 192.168.1.1
    netmask 255.255.255.0
    wireless-channel 1
    wireless-essid MYNETWORK
    wireless-mode ad-hoc
# save quit
user@host:~$
```
Where MYNETWORK is the SSID of the Ad-Hoc WiFi network and 1 is the channel number.
### &#9654; 3. Modify hosts file
##### Target: 
```bash
root@hekateros:~# vi /etc/hosts
# <contents of file>
# append/modify line
192.168.1.1    host
# save quit
root@hekateros:~#
```
##### Host: 
```bash
user@host:~# sudo vi /etc/hosts
# <contents of file>
# append/modify line
192.168.1.2    hekateros
# save quit
user@root:~$
```
### &#9654; 4. Raise the WiFi interface
##### Target:
```bash
root@hekateros:~# ifdown wlan0
root@hekateros:~# ifup wlan0
```
##### Host:
```bash
user@host:~$ sudo ifdown wlan0
user@host:~$ sudo ifup wlan0
```
### &#9654; 5. Verify
##### Target:
```bash
root@hekateros:~$ ping host
PING host (192.168.1.1) 56(84) bytes of data.
64 bytes from host (192.168.1.1): icmp_req=1 ttl=64 time=0.050 ms
...
<CTRL-C>
root@hekateros:~#
```
##### Host:
```bash
user@host:~$ ping hekateros
PING hekateros (192.168.1.2) 56(84) bytes of data.
64 bytes from hekateros (192.168.1.2): icmp_req=1 ttl=64 time=0.050 ms
...
<CTRL-C>
user@host:~$
```

***
## &#10687; Configure for Ethernet Point to Point
![Ethernet P2P](https://github.com/roadnarrows-robotics/hekateros/wiki/images/HekaterosWiredP2PConnection.png)

**&#8658; Note:**
Target software updates are not possible unless the host provides DNS and gateway services.

### &#9654; 1. Save a backup of interfaces file
##### Target:
```bash
root@hekateros:~# cp /etc/network/interfaces /etc/network/interfaces.sav
```
##### Host:
```bash
user@host:~$ sudo cp /etc/network/interfaces /etc/network/interfaces.sav
```
### &#9654; 2. Modify interfaces file
##### Target:
```bash
root@hekateros:~# vi /etc/network/interfaces
# <contents of file>
# comment out the existing eth0 and wlan0 stanzas
# add the following stanza
auto eth0
iface eth0 inet static
    address 192.168.1.2
    netmask 255.255.255.0
# save quit
root@hekateros:~#
```
##### Host:
```bash
user@host:~$ sudo vi /etc/network/interfaces
# <contents of file>
# comment out the existing eth0 and wlan0 stanzas
# add the following stanza
auto eth0
iface eth0 inet static
    address 192.168.1.1
    netmask 255.255.255.0
# save quit
user@host:~$
```
### &#9654; 3. Modify hosts file
##### Target:
```bash
root@hekateros:~# vi /etc/hosts
# <contents of file>
# append/modify lines
192.168.1.1    host
192.168.1.2    hekateros
# save quit
root@hekateros:~#
```
##### Host:
```bash
user@host:~# sudo vi /etc/hosts
# <contents of file>
# append/modify lines
192.168.1.1    host
192.168.1.2    hekateros
# save quit
user@root:~$
```
### &#9654; 4. Reset the WiFi interface
##### Target:
```bash
root@hekateros:~# reboot
```
##### Host:
```bash
user@host:~$ sudo ifdown wlan0
user@host:~$ sudo ifup wlan0
```
### &#9654; 5. Verify
##### Target:
```bash
root@hekateros:~$ ping host
PING host (192.168.1.1) 56(84) bytes of data.
64 bytes from host (192.168.1.1): icmp_req=1 ttl=64 time=0.050 ms
...
<CTRL-C>
root@hekateros:~#
```
##### Host:
```bash
user@host:~$ ping hekateros
PING hekateros (192.168.1.2) 56(84) bytes of data.
64 bytes from hekateros (192.168.1.2): icmp_req=1 ttl=64 time=0.050 ms
...
<CTRL-C>
user@host:~$
```

***
## &#10687; Configure for Standalone
![Standalone](https://github.com/roadnarrows-robotics/hekateros/wiki/images/HekaterosPos2.png)

**&#8658; Note:**
Only console access is possible in standalone mode.

**&#8658; Note:**
Target software updates are not possible unless the host provides DNS and gateway services.

### &#9654; 1. Save a backup of interfaces file
```bash
root@hekateros:~# cp /etc/network/interfaces /etc/network/interfaces.sav
```
### &#9654; 2. Modify interfaces file
```bash
root@hekateros:~# vi /etc/network/interfaces
# <contents of file>
# comment out the existing eth0 and wlan0 stanzas
# add the following stanza
auto eth0
iface eth0 inet static
    address 192.168.1.1
    netmask 255.255.255.0
# save quit
root@hekateros:~#
```
### &#9654; 3. Modify hosts file
##### Target:
```bash
root@hekateros:~# vi /etc/hosts
# <contents of file>
# append/modify line
192.168.1.2    hekateros
# save quit
root@hekateros:~#
```
### &#9654; 4. Reboot
##### Target:
```bash
root@hekateros:~# reboot
```
### &#9654; 5. Verify
```bash
root@hekateros:~$ ping hekateros
PING host (127.0.1.1) 56(84) bytes of data.
64 bytes from host (127.0.1.1): icmp_req=1 ttl=64 time=0.122 ms
...
<CTRL-C>
root@hekateros:~#
```

***
## &#10687; Change Host Name
![Hekateros Red and Blue](https://github.com/roadnarrows-robotics/hekateros/wiki/images/HekaterosRedAndBlue.png)

Host names must be unique on a network. Assume you have two Hekateros (Hekaterii?) you wish to connect on the same (sub)network. One is red, the other blue in color, and you wish to change their host names to _hek-red_ and _hek-blue_, respectively.
There are two files per Hekateros that require editing.

### Red Hekateros
### &#9654; 1. Modify hostname file
```bash
robot@hekateros:~$ cat /etc/hostname
hekateros
robot@hekateros:~$ sudo echo "hek-red" >/etc/hostname
robot@hekateros:~$ cat /etc/hostname
hek-red
robot@hekateros:~$
```
### &#9654; 2. Modify hosts file
```bash
robot@hekateros:~$ sudo vi /etc/hosts
<contents of file>
# find entry 127.0.1.1
127.0.1.1 hekateros
# change to
127.0.1.1 hek-red
# save quit
robot@hekateros:~$
```
### &#9654; 3. Save a backup of dhclient.conf file
```bash
robot@hekateros:~$ sudo cp /etc/dhcp/dhclient.conf /etc/dhclient/dhclient.conf.sav
```
### &#9654; 4. Modify dhclient.conf file
```bash
robot@hekateros:~$ sudo vi /etc/dhcp/dhclient.conf
<contents of file>
# find entry host-name
send host-name "hekateros";
# change to
send host-name "hek-red";
# save quit
robot@hekateros:~$
```
### &#9654; 5. Reboot
```bash
robot@hekateros:~$ sudo reboot
```
### &#9654; 6. Verify
```bash
user@host$ ping hek-red
PING hek-red (w.x.y.z) 56(84) bytes of data.
64 bytes from hek-red (w.x.y.z): icmp_req=1 ttl=64 time=0.050 ms
...
<CTRL-C>
user@host$
```
### Blue Hekateros
Repeat steps as listed for Red Hekateros, replacing the string "hek-red" with "hek-blue".

***
## Networking 101
_Become that sysadmin you always wanted to be._
#### IP
Internet Protocol. IP is the primary protocol at the Internet Layer. Hekateros supports both IPv4 and IPv6.
#### TCP
Transmission Control Protocol is a Transport Layer protocol that provides reliable connected streams between applications.
#### UDB
User Datagram Protocol is a Transport Layer protocol that provides connectionless datagrams between applications with minimal error checking.
#### DHCP
Dynamic Host Configuration Protocol is used to dynamically assign IP addresses to connected interfaces. DHCP services require a DHCP server function accessible somewhere on the network.
#### DNS
Domain Name System is used to map domain network names to IP addresses. DNS services require a DNS server function accessible somewhere on the network.
#### HTTP
Hypertext Transfer Protocol is an Application Layer protocol to deliver hypermedia (the Web). Future Hekateros software updates will include a web server plus ROS Bridge functions.
### IP Ports
Common port numbers opened on Hekateros:
<table>
<tr><td>22</td><td>TCP</td><td>ssh</td></tr>
<tr><td>53</td><td>UDP,TCP</td><td>DNS requests/responses</td></tr>
<tr><td>67</td><td>UDP</td><td>to DHCP server</td></tr>
<tr><td>68</td><td>UDP</td><td>from DHCP server</td></tr>
<tr><td>80</td><td>TCP</td><td>HTTP session</td></tr>
<tr><td>11311</td><td>TCP</td><td>ROS Master</td></tr>
</table>

### Network Utilities
#### ifconfig
The _ifconfig_ utility is used to display and change general parameters of network interfaces including setting up network IP addresses, netmasks, and enabling/disabling interfaces.
#### iwconfig
The _iwconfig_ utility is used to display and change the parameters of the network interface which are specific to the wireless operation.
#### iwlist
The _iwlist_ utility retrieves more detailed wireless information from a wireless interface including scanning for available wireless networks.
#### nslookup
The _nslookup_ utility is used to query the DNS to obtain domain name or IP address mappings.
#### ping
_ping_ is a network utility that sends Internet Control Message Protocol (ICMP) echo request packets to the target host and waits for an ICMP response. _ping_ is very useful to validate network connectivity.
#### route
Show/manipulate the IP routing table.
#### scp
Secure Copy of files over a network. The client program _scp_ uses Secure Shell _ssh_.
#### sftp
Secure File Transfer Protocol/Program. The client program _sftp_ is used to access and transfer files over a network. It uses Secure Shell _ssh_.
#### ssh
Secure Shell is used for terminal sessions between Hekateros and client hosts.
#### tracepath
Traces path to a network host.
