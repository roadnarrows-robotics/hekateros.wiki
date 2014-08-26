<!-- ![Hekateros](http://www.roadnarrows.com/r-and-d/Hekateros/img/hek_git.png) -->

# &#9785; This Page Is Incomplete
***
![Hekateros Graphic Right](http://www.roadnarrows.com/distro/_res/images/hekateros/quickstart/HekaterosRight.png)
<br>
<br>
<br>
# Hekateros
## Quick User Guide v1.3.0
### R O A D N A R R O W S &nbsp;&nbsp;&nbsp;&nbsp; R O B O T I C S
<br>
<br>
<br>
![Hekateros Graphic Left](http://www.roadnarrows.com/distro/_res/images/hekateros/quickstart/HekaterosLeft.png)
<br>
<br>
![RNLogo](http://www.roadnarrows.com/distro/_res/images/hekateros/RNLogo48.png)
&copy;2014 RoadNarrows LLC

***
## Legal
### Authors
Robin Knight, Maurice Woods & Daniel Packard
<br>RoadNarrows LLC
<br>1151 Eagle Drive, #140
<br>Loveland, Colorado USA 80537
### Editors
Kim Wheeler, Daniel Packard, & Collin Horvat
<br>RoadNarrows LLC
### Trademark Acknowledgements
Hekateros is a trademark of RoadNarrows LLC.
### Legal Notice
The authors of this document have used their best efforts in preparing and validating the accuracy contained within. The authors and RoadNarrows Intelligent Systems make no warranty of any kind, expressed or implied, with regard to this documents accuracy. The authors and RoadNarrows LLC are not liable nor take any responsibility for any errors found in the document.
RoadNarrows LLC reserves the right to make changes to this document at any time and without notice.

***
## Warnings and Disclaimers
BEFORE YOU BEGIN: Working with robotics and machinery involves powered, moving parts that can present hazards to users and observers of the robot. RoadNarrows LLC is not responsible for any injury or damages caused by the Hekateros Robotic Manipulator Arm nor by any component thereof.
![Hekateros Warnings](http://www.roadnarrows.com/distro/_res/images/hekateros/quickstart/HekaterosWarningLabelsAndIcons.png)

***
## Contents
* [Legal](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Quick-Start-Guide#legal)
* [Warnings and Disclaimers](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Quick-Start-Guide#warnings-and-disclaimers)
* [Introduction](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Quick-Start-Guide#introduction)
* [Inventory](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Quick-Start-Guide#inventory)
* [Out of the Box](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Quick-Start-Guide#out-of-the-box)
* [Installation](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Quick-Start-Guide#installation)
  * [Mounting](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Quick-Start-Guide#mounting)
  * [Workspace Requirements](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Quick-Start-Guide#workspace-requirements)
  * [Power](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Quick-Start-Guide#power)
* [Operational Checkout](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Quick-Start-Guide#operational-checkout)
  * [Ethernet](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Quick-Start-Guide#ethernet)
  * [Powering On](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Quick-Start-Guide#powering-on)
  * [Console](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Quick-Start-Guide#console)
  * [WiFi](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Quick-Start-Guide#wifi)
  * [Confirm Connectivity](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Quick-Start-Guide#confirm-connectivity)
  * [Using Hekateros ROS](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Quick-Start-Guide#using-hekateros-ros)
    * [Hekateros Panel Graphical Interface](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Quick-Start-Guide#hekateros-panel-graphical-interface)
    * [Hekateros Teleoperation](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Quick-Start-Guide#hekateros-teleoperation)
  * [Calibration](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Quick-Start-Guide#calibration)
  * [Canned Motions](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Quick-Start-Guide#canned-motions)
  * [Powering Down](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Quick-Start-Guide#powering-down)
* [Troubleshooting](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Quick-Start-Guide#troubleshooting)
* [Support Links](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Quick-Start-Guide#support-links)

***
## Introduction
Congratulations! Let RoadNarrows be the first to thank you for purchasing a Hekateros Robotic Manipulator! This Quick User Guide will cover all that you need to get your new manipulator up and running. This guide includes a brief assembly overview, followed by instructions on how to setup an operating environment that we will use to introduce you to the Hekateros software and ROS development environment. Do not attempt to operate your Hekateros without understanding the material presented in this guide. 

More detailed documentation is available online at:

* https://github.com/roadnarrows-robotics/hekateros
 * Hekateros github home page
* https://github.com/roadnarrows-robotics/hekateros/wiki
 * Hekateros github wiki page**
* http://www.roadnarrows-store.com/manufacturers/roadnarrows/hekateros-arm.html
 * RoadNarrows Store page
* http://www.roadnarrows.com/Hekateros
 * RoadNarrows R&amp;D page

### What is a “Hekateros”?
![Hekateros Logo](http://www.roadnarrows.com/distro/_res/images/hekateros/icon_hek_logo.png) Hekateros is a family of robotic manipulators designed for research and light-industrial applications.  Named after the Greek word “hekateris” - a dance of swiftly moving hands - Hekateros is a reliable and extensible robot made to meet your lab’s research needs.

Your Hekateros manipulator has arrived in either a 4DOF (articulated planar arm) or 5DOF (articulated planar arm + rotating base) configuration and may have “long”, “short”, or custom-sized linkage lengths. Hekateros platforms are ideal for applications and research in robotic control systems, visual-servoing, machine intelligence, artistic installments, and light-manufacturing.

The following manual will discuss how to set up your Hekateros in an appropriate workspace configuration, how to get started with controlling and programming your Hekateros, and how to find support documentation from the RoadNarrows website.

***
## Inventory
Your new Hekateros will arrive packaged and pre-assembled, arranged in the following manner:
![Hekateros Inventory](http://www.roadnarrows.com/distro/_res/images/hekateros/quickstart/HekaterosLayoutInPackaging.png)

1. Hekateros Arm
2. Extra Manipulators (optional)
3. Gamepad Controller
4. Documents (Quick User Guide)
5. Cables (cables, wireless dongle, and USB Adapter)
6. 12VDC 7Amp Power Adapter (120VAC NEMA wall plug)

***
## Out of the Box
Standard Hekateros models are available in 4DOF and 5DOF configurations. The figure below highlights the key hardware components and features of Hekateros:
![Hekateros Out Of The Box](http://www.roadnarrows.com/distro/_res/images/hekateros/quickstart/HekaterosPortsAndPhysicalOverview-1.3.png)

***
## Installation
### Mounting
Hekateros is built with a mounting plate to allow users to attach Hekateros to a wide variety of surfaces. Use the “Hekateros Base Mount Bolt Hole Pattern”, included in the Hekateros packaging, as a guide to drill appropriately spaced holes for mounting. Hekateros should be firmly mounted before any motions are initiated.

### Workspace Requirements
Hekateros requires a clear, well-defined workspace in which to operate. This workspace is defined according to the model of Hekateros being used. The diagrams on the following page describe the workspace for 4DOF and 5DOF arms, as well as Long and Short Hekateros models.
#### Side View (for all Hekateros models):
Annotated dimensions: Long (Short)

![Hekateros Reach Side View](http://www.roadnarrows.com/distro/_res/images/hekateros/quickstart/HekaterosReachSideView.png)

#### Top View (for 5DOF Hekateros models only):
Annotated dimensions: Long (Short)

![Hekateros Reach Top View](http://www.roadnarrows.com/distro/_res/images/hekateros/quickstart/HekaterosReachOverheadView.png)

### Power
The robotic arm is powered by a 12VDC 7 Amp Power Adapter, included with the Hekateros package. This adapter, which plugs into the base panel of the arm using a 2.5mm barrel connector jack, provides power to all of Hekateros’ systems. When the AC adapter is connected to Hekateros and supplying power, the green<sup>1</sup> Line Power LED (shown in the “Out Of The Box” figure) will illuminate. While this indicates that power is plugged in, no power is being supplied to the arm’s motors or embedded Computer on Module (COM). Power for the system components is switched on/off using the small, black Power Toggle (Rocker) Button located on the base panel.  When the Power Button is toggled on, the blue Status LED and the Alarm LED will flash, indicating that power is supplied to the system components which will automatically boot the COM. Please note that the boot sequence of the embedded COM  takes approximately 30 seconds. After full robotic services are established, the Status LED will turn solid on and the Alarms LED will turn off.

&#9135;&#9135;&#9135;&#9135;&#9135;

1. If the arm’s circuit breaker is broken, the Line Power LED will illuminate red. The circuit can be reset by pushing the Breaker Reset tab.

***
## Operational Checkout
The operational checkout will confirm that Hekateros has been properly setup and is ready for action. Hekateros is a ROS compliant robotic manipulator. The ROS software interface requires that either the Ethernet or WiFi connections are enabled. 

A connection to the embedded COM on Hekateros can be made using the serial USB Console port (on the equipment deck), a hardwired Ethernet connection, or via a WiFi connection.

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

**&#8658; Note:**
All required processing may be run on the embedded COM, however it is highly recommended that a supporting Host Computer is used to offload the more computationally intensive tasks. 

**&#8658; Note:**
The Host Computer should be running Ubuntu 12.04 LTS and ROS Groovy for maximum software compatibility. Detailed system configuration for the Host computer may be found at the [Installation Guide](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Installation-Guide) page on the Hekateros github [wiki](https://github.com/roadnarrows-robotics/hekateros/wiki/).

### Ethernet
Hekateros is configured to use DHCP and DNS for a default Ethernet connection. If these services are available on your network (and they should be available in most default configurations), Hekateros will appear on the network under the hostname _hekateros_. Connect Hekateros to your Ethernet infrastructure equipment such as a router, switch, or hub, as shown in the following diagram:
![Ethernet DHCP](http://roadnarrows.com/distro/_res/images/hekateros/HekaterosWiredConnection.png)

**&#8658; Note:**
Skip this step if you are connecting to a WiFi network.

**&#8658; Note:**
See the [Network](https://github.com/roadnarrows-robotics/hekateros/wiki/Network) page on the Hekateros github [wiki](https://github.com/roadnarrows-robotics/hekateros/wiki/) for extensive networking information and configuration options.

### Powering On
Plug in the barrel connector of the provided power adaptor into the Hekateros, and then connect the power adaptor AC plug into a power supply outlet. When plugged in, ensure that the green Line Power LED on the base panel is illuminated, indicating that Hekateros is ready to be powered on.

Next, toggle the black Power Button, applying power to the system. The the blue Status Power LED and Equipment Deck Alarm LED with flash, indicating the system is booting up (no service). When fully booted, the Status LED is solid blue while the Alarm LED is turned off.

**&#8658; Note:**
When no Ethernet network is present, it will take approximately two extra minutes to boot. Be patient.
 
### Console
Console access provides a low-level interface to your Hekateros Arm. This connection mode is useful when configuring the Ethernet and WiFi connections, or when troubleshooting difficult software issues. Console access is provided using serial communication over USB. To initiate a console connection, connect the USB Console port on the Hekateros Equipment deck to a USB port on your Host Computer.

![USB Console](http://roadnarrows.com/distro/_res/images/hekateros/HekaterosUSBConsoleAccess.png)

Once the USB connection has been made, a USB device will be available on your Host Computer (for example /dev/ttyUSB0). Use a terminal emulator program to open the console connection with serial configuration settings set to 115200/8-N-1, with no hw/sw flow control. We recommend using picocom:
```bash
user@host:~$ picocom -b115200 /dev/ttyUSB0
```
A successful console connection will result in the Hekateros root command prompt - this provides full access to the embedded COM inside the Hekateros arm.
```bash
root@hekateros:~#
```
To terminate the picocom session use the control sequence: **ctrl-A + ctrl-X.**

### WiFi
An alternative network interface to Ehternet is WiFi. These instructions should work well for many default wireless network configurations. 

![WiFi Managed](http://roadnarrows.com/distro/_res/images/hekateros/HekaterosWiFiConnection.png)

To enable your WiFi connection, log in to the embedded COM using the console port.

##### 1. Save a backup of wpa_supplicant.conf file
```bash
root@hekateros:~# cp /etc/wpa_supplicant.conf /etc/wpa_supplicant.conf.sav
```
##### 2. Write a configuration file for WPA security
```bash
root@hekateros:~# wpa_passphrase MYNETWORK PASSPHRASE  > /etc/wpa_supplicant.conf
root@hekateros:~# sed -i 's/#//g' /etc/wpa_supplicant.conf
```
Where MYNETWORK is the SSID of your network and PASSPHRASE is the corresponding password.
##### 3. Modify the interfaces file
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
##### 4. Reboot
```bash
root@hekateros:~# reboot
```
These configuration instructions should work in most situations, but if there are other network security precautions in place (such as a firewall), we recommend contacting your local network administrator for help in configuring the wireless connection.

### Confirm Connectivity 
To confirm that DNS and DHCP are available and functioning properly on your local network setup, open a Terminal window on the Host computer and ping the Hekateros arm with the following command:
```bash
user@host:~$ ping -c3 hekateros
PING hekateros (192.168.9.140) 56(84) bytes of data.
64 bytes from hekateros (192.168.9.140): icmp_req=1 ttl=64 time=0.440 ms
64 bytes from hekateros (192.168.9.140): icmp_req=2 ttl=64 time=0.439 ms
64 bytes from hekateros (192.168.9.140): icmp_req=3 ttl=64 time=0.474 ms
user@host:~$
```

If successful, this command returns a series of ping probes as shown above. If there are problems with the DNS or DHCP configuration on your network, you may receive the following output from ping:
```bash
user@host:~$ ping -c3 hekateros
ping: unknown host hekateros
```

See the [Troubleshooting](https://github.com/roadnarrows-robotics/hekateros/wiki#trouble-shooting) section for details on fixing an “unknown host” error.

Once the connection with Hekateros has been established, you may access the embedded COM via ssh:
```bash
user@host:~$ ssh robot@hekateros
# you will be prompted for a password, the password is ‘tobor’
# upon login, the prompt will change, and you will have access to the embedded COM
robot@hekateros:~$
```

### Using Hekateros ROS
This section assumes that a host computer has been configured as described in the [Installation Guide](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Installation-Guide) page on the Hekateros github [wiki](https://github.com/roadnarrows-robotics/hekateros/wiki/).

When the Hekateros arm is powered on, a few key processes are automatically started on the embedded COM. 
* **_roscore_** - manages the ROS master graph and inter-process communication
* **_hekateros_control_** - the ROS node that provides an extensive control interface to the Hekateros hardware
* **_xbox_360_** - the daemon/ROS node that monitors hot/cold plug-in of Xbox360 controller.
* **_hek_teleop_** - the ROS node that provides teleoperation of the Hekateros.
    
It is recommended that users familiarize themselves with ROS before moving forward: http://wiki.ros.org/

Once users are familiar with ROS, and their Host Computer has been configured as described in the Hekateros Wiki, users may take advantage of standard ROS mechanisms to interact with the Hekateros Manipulator.

Assuming that roscore and the hekateros_control node are running on the Hekateros embedded COM, and that a Hekateros network interface is properly configured, users may begin interacting with their Hekateros arm using ROS control nodes installed on their Host Computer.

On the Host Computer, export the ROS_MASTER_URI environment variable. This environment variable tells your host machine where the ROS master server is running (i.e. on the Hekateros, listening on port 11311). 
```bash
user@host:~$ export ROS_MASTER_URI=http://hekateros:11311
```
**&#8658; Note:**
If the DNS failed to recognize ‘hekateros’ as an acceptable domain, see the Troubleshooting section to determine the correct IP address.

**&#8658; Note:**
Port 11311 cannot be blocked in your network.

#### Hekateros Panel Graphical Interface
Now that the ROS_MASTER_URI variable is defined, the user can launch the graphical **_hek_panel_** application on their Host Computer.
```bash
user@host:~$ rosrun hekateros_control hek_panel
```
When the **_hek_panel_** has launched, the following window will appear with most of the button options inactive. (See the [hek_panel](https://github.com/roadnarrows-robotics/hekateros/wiki/hek_panel) page on the Hekateros github [wiki](https://github.com/roadnarrows-robotics/hekateros/wiki) for detailed information.)

![hek_panel](http://www.roadnarrows.com/distro/_res/images/hekateros/hek_panel_uncalibrated.png)

The **_hek_panel_** is divided into 6 frames (from top to bottom): Title frame, Left and Right Button trays, Robot Status, Joint State, and Message Status Bar.

#### Hekateros Teleoperation
While the Hekateros panel offers a wide variety of flexible and powerful control options, the arm can be manually controlled using a gamepad. Locate the gamepad controller, the USB dongle, and USB Standard A to mini A/B adaptor included with the Hekateros arm. The adaptor and dongle should be plugged into the USB port located at the base of the arm. When the dongle is plugged in, press and briefly hold the sync button  on the dongle and on the gamepad simultaneously. Once the controller has paired with the dongle, press the start button on the gamepad and manual control mode will be activated.

See the [hek_panel](https://github.com/roadnarrows-robotics/hekateros/wiki/Teleoperation) page on the Hekateros github [wiki](https://github.com/roadnarrows-robotics/hekateros/wiki) for detailed information.

Teleoperation has several control modes. When first connected to the Hekateros, the the "First-Person Mode" is initiated. “First-Person Mode”  offers control from the perspective of the end-effector camera (similar to that of a first-person video game).

**&#8658; Note:**
Calibration is required prior to driving the Hekateros via manual control.

The following graphic depicts the gamepad button mapping in "First-Person Mode". Take a test drive.

![hek_teleop](http://www.roadnarrows.com/distro/_res/images/hekateros/HekaterosControllerInFirstPersonMode.png)

### Calibration
Before the arm can be used, the calibration action must be run to completion. To start the calibration process, ensure that the Hekateros workspace is clear of obstacles - the arm will self-discover its limits and must not be disrupted by objects that interfere with its movement. Once the calibration is completed, Hekateros is safe and ready for operation.  Calibration is held until termination of the **_hekateros_control_** node, either through user termination or when the system is rebooted or power cycled.

See the [Calibration](https://github.com/roadnarrows-robotics/hekateros/wiki/Calibration) page on the Hekateros github [wiki](https://github.com/roadnarrows-robotics/hekateros/wiki) for detailed information.

### Canned Motions
Hekateros’ control software includes five default “canned” positions, selected by either using the **_hek_panel_** soft buttons or the **_hek_teleop_** hard buttons.

<table>
<tr>
  <td><b>Parked Position</b></td><td>From this position, the arm can be safely released and/or powered off.</td>
</tr>
<tr>
  <td><b>Zero Point Position</b></td><td>This is the recommended best position to begin calibration.</td>
</tr>
<tr>
  <td><b>Balanced Position</b></td><td>A good position to start teleoperation, or when mounted on a mobile platform.</td>
</tr>
<tr>
  <td><b>Open Gripper</b></td><td>Fully open the end effector gripper.</td>
</tr>
<tr>
  <td><b>Close Gripper</b></td><td>Fully close the end effector gripper.</td>
</tr>
</table>

The following figure shows the **Parked**, **Zero Point**, and **Balanced** positions, along with mapped lettered buttons on the game controller.

![hek_panel](http://www.roadnarrows.com/distro/_res/images/hekateros/HekaterosPresetPositions.png)

### Powering Down
The power-down sequence helps to protect Hekateros and it’s internal electronics from damaging power surges and possible file corruption. First, Hekateros must be placed in a safe, stable position - powering down the servos will cause the arm to fall. The **Parked Position** is the recommended safe position. Next, use the following command to begin the halt process for the COM:
```bash
root@hekateros:~$ halt
```
Wait for the COM to halt fully. This should take about 30s.

Then toggle the Power Button to the off position. Only the green Power LED should be illuminating.

***
## Troubleshooting 
### LED Diagnosis
Several LEDs can be used to signal various problems.

#### Line Power LED
![Off](http://www.roadnarrows.com/distro/_res/images/hekateros/icon_led_dark_16.png)![spacer](http://www.roadnarrows.com/distro/_res/images/hekateros/spacer_16.png) Off: No input power is supplied. Check Power connection.

![Green](http://www.roadnarrows.com/distro/_res/images/hekateros/icon_led_green_16.png)![spacer](http://www.roadnarrows.com/distro/_res/images/hekateros/spacer_16.png) Green: Power is being supplied.

![Red](http://www.roadnarrows.com/distro/_res/images/hekateros/icon_led_red_16.png)![spacer](http://www.roadnarrows.com/distro/_res/images/hekateros/spacer_16.png) Red: Power is supplied, however the circuit breaker has been thrown. To reset, push the circuit Breaker Reset tab.
**&#9888; Warning:** If the circuit breaker continues to trigger, you may have a serious electrical issue that needs immediate attention.

#### Status LED
![dark](http://www.roadnarrows.com/distro/_res/images/hekateros/icon_led_dark_16.png)![spacer](http://www.roadnarrows.com/distro/_res/images/hekateros/spacer_16.png) Off: System components (i.e. the embedded COM, Dynamixel Chain, and other electronics) are unpowered.

![dark](http://www.roadnarrows.com/distro/_res/images/hekateros/icon_led_dark_16.png)![blue](http://www.roadnarrows.com/distro/_res/images/hekateros/icon_led_blue_16.png) Flashing: No service (booting up, power off, fatal errors).

![blue](http://www.roadnarrows.com/distro/_res/images/hekateros/icon_led_blue_16.png)![spacer](http://www.roadnarrows.com/distro/_res/images/hekateros/spacer_16.png) Blue: System components are powered - fully operational.

#### Alarm LED
![dark](http://www.roadnarrows.com/distro/_res/images/hekateros/icon_led_dark_16.png)![spacer](http://www.roadnarrows.com/distro/_res/images/hekateros/spacer_16.png) Off: No alarms.

![dark](http://www.roadnarrows.com/distro/_res/images/hekateros/icon_led_dark_16.png)![red](http://www.roadnarrows.com/distro/_res/images/hekateros/icon_led_red_16.png) Flashing: No service  (**_hekateros_control_** stopped, booting up, fatal errors).

![red](http://www.roadnarrows.com/distro/_res/images/hekateros/icon_led_red_16.png)![spacer](http://www.roadnarrows.com/distro/_res/images/hekateros/spacer_16.png) Red: Either 1 or more servos are alarmed or the Hekateros has been emergency stopped.

#### Diagnostic Serial Access
The user may connect to the on-board computer using the USB Console Port at the top of the Equipment Deck. Connection may be made using a terminal emulator such as _picocom_. 

See the page [Console](https://github.com/roadnarrows-robotics/wiki/Console) on the Hekateros github [wiki](https://github.com/roadnarrows-robotics/wiki) for more details.

#### Ping to Hekateros Failed (Connecting without DNS)
Initiate a serial connection as described in USB Console Access, and run the _ifconfig_ command
```bash
root@hekateros:~# ifconfig
```
The ifconfig command will produce a set of network information, including Hekateros’ IP address (of the form XXX.XXX.XXX.XXX under the eth0 or wlan0 section, labeled: inet addr). This will be used in place of the domain name “hekateros”.
```bash
user@host:~$ ping IPADDRESS
```
Going through this process will work around a DNS server (or lack thereof). Instead of relying on the hekateros hostname, one may always use the IP address in its place.

***
## Support Links
Hekateros support is backed by RoadNarrows and its community of roboticists who are ready and willing to help with any questions or  issues that may arise while you explore the manipulator.
Support can be found from several places, starting at the yet-to-be-identified Hekateros support page, hopefully on github.

RoadNarrows support is currently by email:
support@roadnarrows.com


## OLD OLD Prerequisites:
Visit the [ROS Hekateros - Installation Guide](https://github.com/roadnarrows-robotics/hekateros/wiki/ROS-Hekateros-Installation-Guide) for detailed system configuration instructions.

## Packages Overview:
The Hekateros ROS packages provide a variety of features for the 4DOF and 5DOF robotic manipulators, including: a hardware control package, universal robot description files ( **URDF** ) for use in simulation, and semantic robot description files ( **SRDF** ) for integration with [MoveIt!](http://moveit.ros.org) (the ROS motion planning suite), as well as a number of example roslaunch (.launch) files to help you get started. 

#### A map of the hekateros ROS packages:
* **hekateros** - meta-package to tie all the Hekateros ROS packages together.
* **hekateros_control** - The hardware control package provides a [ROS Industrial](http://www.ros.org/wiki/Industrial/Industrial_Robot_Driver_Spec) compliant Hekateros interface.
* **hekateros_desc** - This is where the robot description files live.
* **hekateros_launch** - A collection of ROS launch files to make building hekateros ROS applications easy!
* **hekateros_moveit_4dof** - (under development) a hekateros MoveIt! configuration package for 4DOF models.
* **hekateros_moveit_5dof** - (under development) a hekateros MoveIt! configuration package for 5DOF models.

If you have any requests for additional features or bug-fixes, feel free to use the github issue tracking system, or contact the [package maintainer](https://github.com/pack3754/) directly.

## Basic Test 
* Plugin your Hekateros
* Open a bash console (add instructions for ssh, or serial with picocom) 
* start roscore
```bash
    $ roscore &
```
* start the hekateros_control node
```bash
    $ rosrun hekateros_control hekateros_control &
```
* run the calibration sequence
```bash
    $ rosrun hekateros_control calibrate &
```
* run the demo program
```bash
    $ rosrun hekateros_control test &
```


## What Next???
Learn more about the hekateros_control node on the [Intro to the hekateros_control node](Introduction-to-the-hekateros_control-node) page.

Try some of the examples: 
* [MoveIt!](https://github.com/roadnarrows-robotics/hekateros/wiki/ROS-Hekateros-Examples:-MoveIt)

## Contribute!
* When developing your own software for Hekateros, we recommend forking the official github repository. If/When you develop some great new application or functionality, we would greatly appreciate your contributions to the main project!
