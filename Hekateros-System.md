# &#9785; This Page Is Incomplete
# Introduction
The **Hekateros System** page is intended to serve as a reference manual to provide consolidated information on Hekateros mechanical, electrical, and software systems.

Hekateros is a family of robotic manipulators designed for education, research and light-industrial applications. Named after the Greek word “hekateris” - a dance of swiftly moving hands - Hekateros is a reliable and extensible robot made to meet your lab’s research needs.

Hekateros platforms are ideal for applications and research in robotic control systems, visual-servoing, machine intelligence, artistic installments, and light-manufacturing.

## Product Family
The Hekateros manipulator comes in either a 4DOF (articulated planar arm) or 5DOF (articulated planar arm + rotating base) configuration and may have long, short, mini, or custom-sized linkage lengths. Summary of features:

<table>
<tr>
  <th>Model</th>
  <th>DOF</th>
  <th>Reach</th>
  <th>Payload</th>
  <th>Continuous<br>Rotation</th>
  <th>&mu;P</th>
  <th style="width:20%;">Interfaces</th>
</tr>
<tr>
  <td>5L</td>
  <td>5+EE<sup>1</sup></td>
  <td>863mm</td>
  <td>0.5Kg</td>
  <td>base<br>wrist rotation</td>
  <td>yes</td>
  <td>Power, Ethernet, WiFi, Bluetooth, USB host, console, Dynabus<sup>2</sup>, LEDs</td>
</tr>
<tr>
  <td>5S</td>
  <td>5+EE</td>
  <td>579mm</td>
  <td>0.75Kg</td>
  <td>base<br>wrist rotation</td>
  <td>yes</td>
  <td>Power, Ethernet, WiFi, Bluetooth, USB host, console, Dynabus, LEDs</td>
</tr>
<tr>
  <td>4L</td>
  <td>4+EE</td>
  <td>863mm</td>
  <td>0.5Kg</td>
  <td>wrist rotation</td>
  <td>yes</td>
  <td>Power, Ethernet, WiFi, Bluetooth, USB host, console, Dynabus, LEDs</td>
</tr>
<tr>
  <td>4S</td>
  <td>4+EE</td>
  <td>579mm</td>
  <td>0.75Kg</td>
  <td>wrist rotation</td>
  <td>yes</td>
  <td>Power, Ethernet, WiFi, Bluetooth, USB host, console, Dynabus, LEDs</td>
</tr>
<tr>
  <td>5Mini</td>
  <td>5+1</td>
  <td>x</td>
  <td>TBD</td>
  <td>no</td>
  <td>no</td>
  <td>Power, USB2Dynabus<sup>3</sup></td>
</tr>
<tr>
  <td>4Mini</td>
  <td>4+1</td>
  <td>x</td>
  <td>TBD</td>
  <td>no</td>
  <td>no</td>
  <td>Power, USB2Dynabus</td>
</tr>
</table>

&#9135;&#9135;&#9135;&#9135;&#9135;

1. EE = End Effector. The long and short models support various end effectors, which may have 0, 1, or more DOFs.

2. The Dynabus is a 3-wire serial, half-duplex bus used to power and communicate with the Robotis&reg; Dynamixel&reg; actuators.
3. USB2Dynabus is a RoadNarrows product that provides communitcation with the Dynamixel 3-wire bus via USB.

***
# Mechanics and Electronics
## Overview
### Hekateros Standard
Standard models are the Hekateros 5L, 5S, 4L, and 4S. The figure below highlights the key hardware components and features of Hekateros Standard:
 
![Hekateros_5L](http://www.roadnarrows.com/distro/_res/images/hekateros/quickstart/HekaterosPortsAndPhysicalOverview-1.3.png)

### Hekateros Mini
Mini models are the Hekateros 5Mini and 4Mini

TBD

The Hekateros processing system is built around the gumstix&reg; Overo&reg; FireSTORM Comuter-On-Module (COM). The processor is a Texas Instruments DaVinci DM3730 OMAP running at 800Mhz. The architecture is a single core, 32-bit ARM Cortex-A8. Pre-installed is the Linaro (embedded Ubuntu) operating system.

An Arduino Pro Mini with an ATmega168 16MHz processor provides interfaces to slow, low-level hardware and performs system health monitoring.

## Hek

## Actuators
## Joints
## Slip Rings
## Workspace
## Coordinate System
## Units
## System Bay
### Main Processor
### SubProcessor

***
# Software Configuration
## Overview
16 gigabyte sc micro

## User Accounts
The Hekateros comes configured with two user accounts:
### robot
* user name:  robot
* group name: hekateros
* password:   tobor

The user account <b>robot</b> is the preferred and safest way to login into the Hekateros. This account has <em>sudo</em> privileges.
### root
* user name: root
* group name: root
* password: toor

## Linaro Packages
Many Linaro packages come pre-installed on the Hekateros. Notable packages are listed below. To get a full list:
```bash
$ dpkg-query --show
```
Use the _apt_ Advance Package Tool management system to manage the Linaro packages.

### Programming
* The GNU C/C++ 4.6.3 tool chain
* GNU make 3.81
* cmake 2.8.7
* catkin_make
* Python 2.7.3
* VIM 7.3 editor
* Bash/sh shell

### SDKs
* Boost C++ libraries
* Eigen3 library
* GDK libraries
* GLib libraries
* GStreamer libraries
* GTK libraries
* OpenCV libraries
* QT4 libraries
* USB library
* ROS libraries

## RoadNarrows System Packages
The RoadNarrows packages come pre-installed on the Hekateros. They are Debian packages that are managed though the _apt_ tools.

### SDKs
The RoadNarrows 
* rnr-appkit-dev
* rnr-botsense-dev
* rnr-dynamixel-dev
* rnr-hekateros-dev
* rnr-i2c-dev
* rnr-librnr-dev
* rnr-libserial-dev
* rnr-netmsgs-dev
* rnr-peripherals-dev

## Hekateros ROS
Many core ROS packages, along with Hekateros specific ROS packages, come pre-installed.

See the documentation about these ROS packages at [**Hekateros ROS**](https://github.com/roadnarrows-robotics/hekateros/wiki/Robot-Operating-System).

## Hekateros Specific Utilities
### service
**Platforms:** Hekateros

The _service_ utility manages init.d scripts. There are five init.d scripts specific to providing full Hekateros services. These services are automatically started during boot-up.

The Hekateros specific service scripts:
* hek_bsproxy - provides BotSense resource proxy _init_ services.
* hek_roscore - provides ROS master _init_ services
* hek_control - provides ROS [**hekateros_control**](https://github.com/roadnarrows-robotics/hekateros/wiki/hekateros_control) node _init_ services
* hek_xbox    - provides ROS [**xbox_360**](https://github.com/roadnarrows-robotics/hekateros/wiki/xbox_360) node _init_ services
* hek_teleop  - provides ROS [**hek_teleop**](https://github.com/roadnarrows-robotics/hekateros/wiki/hek_teleop) node _init_ services

To check the status of a Hekateros service:
```bash
$ service <hek_script> status
```

To stop a Hekateros service:
```bash
$ service <hek_script> stop
```

To start a Hekateros service:
```bash
$ service <hek_script> start
```

To restart a Hekateros service (stop if necessary, then start):
```bash
$ service <hek_script> restart
```
**&#8658; Note:**
All ROS services depend on _hek_roscore_. The _hek_teleop_ depends on _hek_xbox_ and _hek_control_. So bring up or down any of these services in a logical order to prevent system errors.

### hek_service
**Platforms:** Hekateros

The _hek_service_ bash script is a convenience utility to check, stop, start, or restart all of the Hekateros specific init.d scripts.

Usage:
```bash
hek_serivce {status|stop|start|restart}
```
### xbox360diag
**Platforms:** target, host

The _xbox360diag_ utility is a low-level diagnostic tool to diagnose problems with a connected Xbox360 controller. It is not a ROS node.

To use:
**1.** Plug-in the Xbox360 controller.

**2.** If necessary, on the machine where the game controller is plugged-in
```bash
$ service hek_teleop stop
$ service hek_xbox stop
```
**3.** Run the diagnostic
```bash
$ xbox360diag
```
Screen shot:
```bash
  left trigger -> left rumble;  right trigger -> right rumble;  B button -> next LED pattern;  right bumper -> refresh;  X button -> exit
                            Xbox360 Wired Controller (Product Id 0x028e)
 DPad     Bump  Bk Cx St  A B X Y    Trigger   LeftJoyStick     RightJoytStick    LED  Rumble   Link Status Batt  ERTO  ER  ES  ETOT
0 0 0 0   0 0   0  0  0   0 0 0 0     0   0   0      0      0   0      0      0    14   0   0   true   0x00    0     0   0   0     0

```
### dynashell
**Platforms:** Hekateros,host

The _dynashell_ utility provides a feature-rich set of commands to directly control and monitor a chain of Dynamixel servos.
Although _dynashell_ can be used while the Hekateros ROS services are running, best results occur when these services are stop.
#### &#9888; Warning
Using _dynashell_ bypasses all safety checks and limits that the _hekateros_control_ ROS node performs. **Damage** to the Hekateros may occur if care is not taken.
#### Examples

Example shell session on a host:
```bash
$ dynashell --uri=botsense://hekateros:/dev/ttyUSB0 --baudrate=1000000
  Dynamixel Simple Shell
(enter 'help' for list of commands; partial command matching supported)

dynashell> scan
Added 7 servos to chain.
dynashell> list
Servo   1:   MX-64, model 0x0136, fwver 0x21, continuous mode
Servo   2:  MX-106, model 0x0140, fwver 0x21, continuous mode
Servo   3:  MX-106, model 0x0140, fwver 0x21, continuous mode
Servo   4:  MX-106, model 0x0140, fwver 0x21, continuous mode
Servo   5:   MX-28, model 0x001d, fwver 0x21, continuous mode
Servo   6:   MX-28, model 0x001d, fwver 0x21, continuous mode
Servo  10:   MX-28, model 0x001d, fwver 0x21, continuous mode
dynashell> read health chain
Servo   1: load    80, voltage 120, temperature  51, alarms(0x00) OK
Servo   2: load    -8, voltage 119, temperature  49, alarms(0x00) OK
Servo   3: load     0, voltage 124, temperature  42, alarms(0x00) OK
Servo   4: load   -32, voltage 120, temperature  38, alarms(0x00) OK
Servo   5: load   168, voltage 121, temperature  51, alarms(0x00) OK
Servo   6: load   -32, voltage 122, temperature  44, alarms(0x00) OK
Servo  10: load   -40, voltage 121, temperature  43, alarms(0x00) OK

...

dynashell> quit
$ 
```

Example shell session on target:
```bash
$ dynashell --uri=/dev/ttyUSB0 --baudrate=1000000
  Dynamixel Simple Shell
(enter 'help' for list of commands; partial command matching supported)

dynashell>

...

dynashell> quit
$ 
```

**&#8658; Note:**
The Dynamixel bus device is connected to the serial USB device /dev/ttyUSBn, where _n_ is typically 0 (zero). This is not always guaranteed though. To determine the connected device, on Hekateros:
```bash
$ ls -l /dev/dynabus
```
This symbolic link points to the connected device.

### picocom
**Platforms:** host

_picocom_ is a minimal dumb-terminal emulation program. Is a very useful when you wish to have a console port connection with Hekateros.