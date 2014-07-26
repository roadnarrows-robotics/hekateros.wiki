## Overview
Hekateros is designed to be networked. ROS requires some networking functions, even if the network is an internal, stand-alone network. Moreover, like all modern computing devices, software updates and new applications require Internet connection.

Hekateros comes equipped with two network-ready interfaces:
* 100Mbps Ethernet. The RJ-45 Ethernet receptacle is located at the base of the Hekateros.
* 54Mbps WiFi 802.11bg. The antenna is located on the Hekateros equipment deck.

Hekateros also has Bluetooth and USB. Both can be configured, with work, as a network interface. Pero ¿por qué?

## Configure Hekateros Networking
#### Relevant Configuration Files
<table>
<tr><td>/etc/hostname</td><td>The computer network host name.</td></tr>
<tr><td>/etc/hosts</td><td>The hosts file contains host name to address mappings. Usually these mapping preempt DNS look up.</td></tr>
<tr><td>/etc/dhclient/dhclient.conf</td><td>DHCP client configuration file</td></tr>
<tr><td>/etc/network/interfaces</td><td>This file contains network interface configuration information.</td></tr>
<tr><td>/etc/wpa...</td><td>X</td></tr>
</table>
### &#9733; Default Configuration
By default, the Hekateros is configured with:
* the WiFi interface disabled
* the Ethernet interface automatically enabled
* DHCP address assignment
* the host name of _hekateros_.

#### "Typical" Organization Network
Although networks have many, often complex, configurations, the functional components depicted in the cartoon graphic below are typically present. The Hekateros default network configuration should allow plug-n-play within this network.
![Typical Network](http://roadnarrows.com/distro/_res/images/hekateros/NetworkTypical.png)

#### Default Interfaces File
```bash
$ cat /etc/network/interfaces
auto eth0
iface eth0 inet dhcp
$
```
###  &#10687; Configure for WiFi Infrastructure
![WiFi Infrastructure](http://roadnarrows.com/distro/_res/images/hekateros/NetworkWiFiInfra.png)

### &#10687; Configure for WiFi Ad Hoc
![WiFi Ad Hoc](http://roadnarrows.com/distro/_res/images/hekateros/NetworkWiFiAdHoc.png)

### Configure WiFi security

### &#10687; Configure for Ethernet Point to Point
![Ethernet P2P](http://roadnarrows.com/distro/_res/images/hekateros/NetworkEthernetP2P.png)

### &#10687; Configure for Standalone
![Standalone](http://roadnarrows.com/distro/_res/images/hekateros/NetworkStandalone.png)

### &#10687; Change Host Name
![Hekateros Red and Blue](http://roadnarrows.com/distro/_res/images/hekateros/hek_red_and_blue.png)

Host names must be unique on a network. Assume you have two Hekateros (Hekaterii?), one red, the other blue.
There are two files per Hekateros that require editing.

#### Red Hekateros
##### 1. hostname
```bash
$ cat /etc/hostname
hekateros
$ sudo echo "hek-red" >/etc/hostname
$ cat /etc/hostname
hek-red
$
```
##### 2. dhclient.conf
```bash
$ sudo vi /etc/dhclient/dhclient.conf
<contents of file>
# find entry host-name
send host-name "hekateros";
# change to
send host-name "hek-red";
# save quit
$
```
##### 3. Reboot
```bash
$ reboot
```
#### Blue Hekateros
Repeat steps as listed for Red Hekateros, replacing 'hekateros' with 'hek-blue'.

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
#### iwconfig
#### iwscan
#### nslookup
#### ping
Ping is a network utility that sends Internet Control Message Protocol (ICMP) echo request packets to the target host and waits for an ICMP response. Ping is very useful to validate network connectivity.
#### route
#### ssh
Secure Shell is used for terminal sessions between Hekateros and client hosts.

