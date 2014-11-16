![Hekateros Logo](https://github.com/roadnarrows-robotics/hekateros/wiki/images/HekaterosLogo.png)

## Contents
* [Introduction](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Reference#introduction)
 * [Product Family](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Reference#product-family)
* [Mechanics and Electronics](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Reference#mechanics-and-electronics)
 * [Workspace](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Reference#workspace)
 * [Actuators](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Reference#actuators)
 * [Limit Switches](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Reference#limit-switches)
 * [Slip Rings](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Reference#slip-rings)
 * [Coordinate System](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Reference#coordinate-system)
 * [Units](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Reference#units)
 * [Joints](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Reference#joints)
 * [Functional Blocks](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Reference#functional-blocks)
* [Software Configuration](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Reference#software-configuration)
 * [User Accounts](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Reference#user-accounts)
 * [Linaro Packages](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Reference#linaro-packages)
 * [RoadNarrows System Packages](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Reference#roadNarrows-system-packages)
 * [Hekateros ROS](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Reference#hekateros-ros)
 * [Hekateros Specific Utilities](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Reference#hekateros-specific-utilities)

# Introduction
The **Hekateros Reference** page provides consolidated, comprehensive
information on Hekateros product family mechanical, electrical, and software
systems.

Hekateros is a family of robotic manipulators designed for education, research
and light-industrial applications. Named after the Greek word “hekateris” - a
dance of swiftly moving hands - Hekateros is a reliable and extensible robot
made to meet your lab’s research needs.

Hekateros platforms are ideal for applications and research in robotic control
systems, visual-servoing, machine intelligence, artistic installments, and
light-manufacturing.

## Product Family
The Hekateros robotic manipulator comes in either a 4DOF (articulated planar
arm) or 5DOF (articulated planar arm + rotating base) configuration and may
have long, short, mini, or custom-sized linkage lengths. The Hekateros Standard
models are the 5L, 5S, 4L, and 4S. The Hekateros Mini models are the 5Mini and
4Mini. Summary of features:
 
<table>
<tr>
  <th>Model</th>
  <th>DOF</th>
  <th>Reach<br>(mm)</th>
  <th>Payload<br>(Kg)</th>
  <th>Continuous<br>Rotation</th>
  <th>&mu;P</th>
  <th>Interfaces</th>
</tr>
<tr>
  <td>5L</td>
  <td>5+EE<sup>&#42;</sup></td>
  <td>863</td>
  <td>0.5</td>
  <td>base, wrist</td>
  <td>yes</td>
  <td>Power, Ethernet, WiFi, Bluetooth, USB, console, Dynabus<sup>&#8224;</sup>, LEDs</td>
</tr>
<tr>
  <td>5S</td>
  <td>5+EE<sup>&#42;</sup></td>
  <td>579</td>
  <td>0.75</td>
  <td>base, wrist</td>
  <td>yes</td>
  <td>Power, Ethernet, WiFi, Bluetooth, USB, console, Dynabus<sup>&#8224;</sup>, LEDs</td>
</tr>
<tr>
  <td>4L</td>
  <td>4+EE<sup>&#42;</sup></td>
  <td>863</td>
  <td>0.5</td>
  <td>wrist</td>
  <td>yes</td>
  <td>Power, Ethernet, WiFi, Bluetooth, USB, console, Dynabus<sup>&#8224;</sup>, LEDs</td>
</tr>
<tr>
  <td>4S</td>
  <td>4+EE<sup>&#42;</sup></td>
  <td>579</td>
  <td>0.75</td>
  <td>wrist</td>
  <td>yes</td>
  <td>Power, Ethernet, WiFi, Bluetooth, USB, console, Dynabus<sup>&#8224;</sup>, LEDs</td>
</tr>
<tr>
  <td>5Mini</td>
  <td>5+1</td>
  <td>TBD</td>
  <td>TBD</td>
  <td>no</td>
  <td>no</td>
  <td>Power, USB2Dynabus<sup>&#8225;</sup></td>
</tr>
<tr>
  <td>4Mini</td>
  <td>4+1</td>
  <td>TBD</td>
  <td>TBD</td>
  <td>no</td>
  <td>no</td>
  <td>Power, USB2Dynabus<sup>&#8225;</sup></td>
</tr>
</table>

&#9135;&#9135;&#9135;&#9135;&#9135;

&#42; The Standard models support various End Effectors, which may have 0, 1, or more DOFs.

&#8224; The Dynabus is a 3-wire serial, half-duplex bus used to power and communicate with the Robotis&reg; Dynamixel&reg; actuators.

&#8225; USB2Dynabus is a RoadNarrows product that provides communitcation with the Dynamixel 3-wire bus via USB.

***
# Mechanics and Electronics
## Overview
### Hekateros Standard
Standard models are the Hekateros 5L, 5S, 4L, and 4S. The figure below
highlights the key hardware components and features of Hekateros Standard:
 
![Hekateros_5L](https://github.com/roadnarrows-robotics/hekateros/wiki/images/HekaterosPortsAndPhysicalOverview-1.3.png)

[Enlarge](https://github.com/roadnarrows-robotics/hekateros/wiki/images/HekaterosPortsAndPhysicalOverview-1.3.png)

### Hekateros Mini
Mini models are the Hekateros 5Mini and 4Mini

TODO - insert diagram here

## Workspace
A workspace is the area the robot can reach to perform operations. It is a
(sub)portion of the maximum reach space or maximum work envelope. The physical
characteristics of the robot define the maximum reach space, including link
lengths, joint types and movement ranges.

### Hekateros Standard
The diagrams below describe the maximum reach space for the Standard 4DOF and
5DOF arms, as well as for the Long and Short models. The Long (Short) model
dimensions are are annotated as X (Y).
#### Side View
![Hekateros Reach Side View](https://github.com/roadnarrows-robotics/hekateros/wiki/images/HekaterosReachSideView.png)

#### Top View (5L/5S Only)
![Hekateros Reach Top View](https://github.com/roadnarrows-robotics/hekateros/wiki/images/HekaterosReachOverheadView.png)

### Hekateros Mini
The diagrams below describe the maximum reach space for the Mini 4DOF and 5DOF
arms.
#### Side View
TODO - insert diagram here

#### Top View
TODO - insert diagram here

## Actuators
All of the Hekateros robotic manipulators use the Robotis&reg; Dynamixel&reg;
actuators (commonly referred to as servos). Key Dynamixel features:
<table>
  <tr>
  <td><ul>
    <li>Arm processor</li>
    <li>Maxon motor</li>
    <li>Metal gears</li>
    <li>4096 absolute position  encoder</li>
    <li>Rugged casing</li>
    <li>Bus topology (reduces wiring)</li>
    <li>Well-defined message protocol</li>
  </ul></td>
  <td><img alt="dynamixel" src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/dynamixel.png" /></td>
  </tr>
</table>

The Dynamixels allow for the distributed processing of real-time critical
operations.

## Limit Switches
Optical limit switches are installed on all of the Hekateros Standard joints to
aid in calibration and safe operation of the arm. The limit switch on/off data
are sent to the Hekateros Subprocessor.

The end effector joint(s) and the Hekateros Mini joints have no optical limit
switches. Calibration is done by torque limits. 

## Slip Rings
The Hekateros Standard models contain 360&deg; continuous rotation slip rings.
These slip rings provide power and data across a continuous rotating joint. 
* Base Rotation Slip Ring
 * Provides base power and data connections between the electronics located in the Base Bay and the System Bay. 5DOF arms only. N/A for 4DOF arms.
* Wrist Rotation Slip Ring
  * Provides power and data connections between the electronics located in the System Bay and the End Effector.

## Coordinate System
The coordinated system used by the Hekateros defines the zero degree position
for all joints when the arm is positioned straight up, facing forward, and with
the end effector completely closed. When viewed from the back facing forward,
forward pitch is positive angle, back pitch is negative, counter-clockwise
rotation is positive, clockwise rotation is negative, and end effector open
positions positive.

## Units
<table>
<tr>
  <th>System</th>
  <th>Position</th>
  <th>Velocity</th>
  <th>Acceleration</th>
  <th>Torque</th>
</tr>
<tr>
  <td>ROS Industrial</td>
  <td>radians</td>
  <td>radians/second</td>
  <td>radians/second<sup>2</sup></td>
  <td>?</td>
</tr>
<tr>
  <td>Hekateros Embedded</td>
  <td>radians</td>
  <td>radians/second<sup>&#8224;</sup></td>
  <td>not used</td>
  <td>unitless</td>
</tr>
<tr>
  <td>Hekateros GUI</td>
  <td>degrees</td>
  <td>degress/second<sup>&#8225;</sup></td>
  <td>not used</td>
  <td>unitless</td>
</tr>
</table>

&#9135;&#9135;&#9135;&#9135;&#9135;

&#8224; The goal is to migrate embedded velocity units to radians/second to be more in-line with ROS industrial.

&#8225; The goal is to migrate displayed velocity units to degrees/second to be more in-line with ROS industrial.

## Joints
### Hekateros Standard
<table>
<tr>
  <th>Name</th>
  <th>Type</th>
  <th>Servo<br>Model</th>
  <th>&#35;</th>
  <th>Servo<br>Ids</th>
  <th>Gear<br>Ratio</th>
  <th>Min</th>
  <th>Max</th>
</tr>
<tr>
  <td>base_rot<sup>&#8224;</sup></td>
  <td>continuous</td>
  <td>MX-64T</td>
  <td>1</td>
  <td>1</td>
  <td>2.0</td>
  <td>-&#8734;&deg;</td>
  <td>+&#8734;&deg;</td>
</tr>
<tr>
  <td>shoulder</td>
  <td>revolute</td>
  <td>MX-106T</td>
  <td>2</td>
  <td>2,3</td>
  <td>2.0</td>
  <td>-77.0&deg;</td>
  <td>+120.0&deg;</td>
</tr>
<tr>
  <td>elbow</td>
  <td>revolute</td>
  <td>MX-106T</td>
  <td>1</td>
  <td>4</td>
  <td>4.0</td>
  <td>-135.0&deg;</td>
  <td>+135.0&deg;</td>
</tr>
<tr>
  <td>wrist_pitch</td>
  <td>revolute</td>
  <td>MX-28T</td>
  <td>1</td>
  <td>5</td>
  <td>1.5</td>
  <td>-114.0&deg;</td>
  <td>+114.0&deg;</td>
</tr>
<tr>
  <td>wrist_rot</td>
  <td>continuous</td>
  <td>MX-28T</td>
  <td>1</td>
  <td>6</td>
  <td>1.5</td>
  <td>-&#8734;&deg;</td>
  <td>+&#8734;&deg;</td>
</tr>
</table>  
 
&#9135;&#9135;&#9135;&#9135;&#9135;

&#8224; Only for 5DOF arms.

### Hekateros Mini
<table>
<tr>
  <th>Name</th>
  <th>Type</th>
  <th>Servo<br>Model</th>
  <th>&#35;</th>
  <th>Servo<br>Ids</th>
  <th>Gear<br>Ratio</th>
  <th>Min</th>
  <th>Max</th>
</tr>
<tr>
  <td>base_rot<sup>&#8224;</sup></td>
  <td>revolute</td>
  <td>MX-28T</td>
  <td>1</td>
  <td>1</td>
  <td>1.0</td>
  <td></td>
  <td></td>
</tr>
<tr>
  <td>shoulder</td>
  <td>revolute</td>
  <td>MX-28T</td>
  <td>1</td>
  <td>2</td>
  <td>1.0</td>
  <td></td>
  <td></td>
</tr>
<tr>
  <td>elbow</td>
  <td>revolute</td>
  <td>MX-28T</td>
  <td>1</td>
  <td>4</td>
  <td>1.0</td>
  <td></td>
  <td></td>
</tr>
<tr>
  <td>wrist_pitch</td>
  <td>revolute</td>
  <td>MX-28T</td>
  <td>1</td>
  <td>5</td>
  <td>1.0</td>
  <td></td>
  <td></td>
</tr>
<tr>
  <td>wrist_rot</td>
  <td>revolute</td>
  <td>MX-28T</td>
  <td>1</td>
  <td>6</td>
  <td>1.0</td>
  <td></td>
  <td></td>
</tr>
<tr>
  <td>grip</td>
  <td>reverse<br>mimic</td>
  <td>MX-28T</td>
  <td>1</td>
  <td>10</td>
  <td>1.0</td>
  <td></td>
  <td></td>
</tr>
</table>
 
&#9135;&#9135;&#9135;&#9135;&#9135;

&#8224; Only for 5DOF arms.

### End Effector
<table>
<tr>
  <th>Product</th>
  <th>Name</th>
  <th>Type</th>
  <th>Servo<br>Model</th>
  <th>&#35;</th>
  <th>Servo<br>Ids</th>
  <th>Gear<br>Ratio</th>
  <th>Min</th>
  <th>Max</th>
</tr>
<tr>
  <td>Graboid</td>
  <td>grip</sup></td>
  <td>reverse<br>mimic</td>
  <td>MX-28T</td>
  <td>1</td>
  <td>10</td>
  <td>2.0</td>
  <td>0.0&deg;</td>
  <td>+60.0&deg;</td>
</tr>
<tr>
  <td>Vise</td>
  <td>grip</sup></td>
  <td>reverse<br>mimic</td>
  <td>MX-28T</td>
  <td>1</td>
  <td>10</td>
  <td></td>
  <td></td>
  <td></td>
</tr>
</table>

## Functional Blocks
### Heketeros Standard
#### Base
The Hekateros Base provides a stationary point to mount the arm to a workspace surface, connect external electrical cables, and easily scan status. The base electrical interface is located at the back of the arm.

##### Base Board
The RoadNarrows designed Base board, mounted internally, serves to route the external electrical interfaces between the Base and the System Bay.

##### Interfaces
Reading left to right, the interfaces are:

<table>
<tr><th>Interface</th><th>Description</th></tr>
<tr>
  <td>Dynabus</td>
<td>Receptacle to add more Dynamixel 12V, 3-wire servos. The added servos will be connected to the same Dynabus, but treated in software as a separate kinematic chain.</td>
</tr>
<tr>
  <td>Status LED</td>
<td>The blue LED indicates power and service status.</td>
</tr>
<tr>
  <td>Power Rocker Button</td>
<td>off - power is killed to all 5V electronics; Dynabus 12V power is killed.<br>
on - Line power is provided to electronics and servos.
</td>
</tr>
<tr>
  <td>USB mini A/B</td>
<td>Powered USB 2.0 mini A/B receptacle. Only the USB host interface is supported. Ideal location to plug in the gamepad </td>
</tr>
<tr>
  <td>Ethernet</td>
<td>RJ-45 receptacle for Ethernet 10/100baseT.<br>
&#8658; Note: Although Ethernet should be plug-n-play, Linaro only checks during boot up.</td>
</tr>
<tr>
  <td>Line Power LED</td>
<td>The green/red LED indicates input power (green) or the circuit breaker is broken (red).</td>
</tr>
<tr>
  <td>Line Power</td>
<td>Barrel receptacle to plug the 12V power into the Hekateros.</td>
</tr>
<tr>
  <td>Breaker Reset Button</td>
<td>Push in to reset.</td>
</tr>
</table>
 
### System Bay
The System Bay holds the "_brains_" of the Hekateros. All electrical signals
terminate in the System Bay.

#### Main Processor
The Hekateros processing system is built around the gumstix&reg; Overo&reg; FireSTORM Comuter-On-Module (COM). The processor is a Texas Instruments DaVinci DM3730 OMAP running at 800Mhz. The architecture is a single core, 32-bit ARM Cortex-A8. Pre-installed is the Linaro (embedded Ubuntu) operating system on a microSD card inserted into the Overo microSD slot. The Overo is mounted onto a gumstix Tobi&reg; The Tobi provides Overo power and signal break-outs and Ethernet 10/100baseT.

#### Subprocessor
An Arduino Pro Mini with an ATmega168 16MHz processor provides interfaces to slow, low-level hardware and performs system health monitoring. Functions:
* In-service/out-of-service monitoring.
* Alarm and Status LED management.
* Optical limit switch monitoring.
* GPIO to/from Overo.
* GPIO to/from End Effector interface.

#### Powered USB Hub
The powered 7-port USB 2.0 hub expands the single Main Processor USB port into several internal and external ports.

#### System Hub
The RoadNarrows designed System Hub board provides:
* DC/DC conversion.
* USB to Dynamixel protocol bridge.
* USB to Subprocessor communication.
* GPIO.
* Power and signal routing between external and System Bay internal components. 

### Equipment Decks
The Equipment Decks provide mechanical and electrical attachment points for additional hardware that should be mounted within the dynamic workspace.
The left Equipment Deck is located above the System Bay.
The right Equipment Deck is on the opposite side at the base of the shoulder joint. The left Equipment Deck also contain electrical interfaces.

##### Interfaces
Reading left to right, the interfaces are:

<table>
<tr><th>Interface</th><th>Description</th></tr>
<tr>
  <td>Alarm LED</td>
<td>The red LED indicates alarm and service status.</td>
</tr>
<tr>
  <td>Dynabus</td>
<td>Receptacle to add more Dynamixel 12V, 3-wire servos. The added servos will be connected to the same Dynabus, but treated in software as a separate kinematic chain.</td>
</tr>
<tr>
  <td>USB Standard A(2)</td>
<td>Two powered USB 2.0 standard A receptacles.</td>
</tr>
<tr>
  <td>USB Console</td>
<td>USB mini B receptacle. The console provides low-level serial interface to the Overo.</td>
</tr>
<tr>
  <td>Antennae</td>
<td>WiFi 802.11b/g and Bluetooth.</td>
</tr>
</table>

#### End Effector Interface
The End Effector mechanical, electrical, and software interfaces are open. Hopefully, this will encourages researchers and designs to build (and share) their specific end effectors.

##### Mechanical
TODO add diagram(s) here

##### Simple End Effector Board
The RoadNarrows designed board terminates electrical power and signals. Future options will include a processor for "smart" end effectors.
TODO add diagram(s) here

##### Interfaces
<table>
<tr><th>Interface</th><th>Description</th></tr>
<tr>
  <td>USB Standard A</td>
<td>Powered USB 2.0 standard A receptacle.</td>
</tr>
<tr>
  <td>Dynabus</td>
<td>Receptacle to add end effector Dynamixel 12V, 3-wire servos. The added servos will be connected to the same Dynabus, but treated in software as a separate kinematic chain.</td>
</tr>
<tr>
  <td>GPIO</td>
<td>JST-ZH receptical with two, user-defined input or output GPIOs.</td>
</tr>
</table>

## Hekateros Mini
TBD

***
# Software Configuration
## Overview
The Hekateros Standard target software image is stored on a 16GB microSD card inserted into the Main Processor. The image includes:
* Boot files
* Linaro (embedded Ubuntu) operating system.
* Device drivers
* File system
* Applications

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
### &#9881; dynashell
**Platforms:** Hekateros,host

The _dynashell_ utility provides a feature-rich set of commands to directly
control and monitor a chain of Dynamixel servos.
Although _dynashell_ can be used while the Hekateros ROS services are running,
best results occur when these services are stop.
#### &#9888; Warning
Using _dynashell_ bypasses all safety checks and limits that the
_hekateros_control_ ROS node performs. **Damage** to the Hekateros may occur if
care is not taken.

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

_picocom_ is a minimal dumb-terminal emulation program. It is very useful when
you wish to have a console port connection with Hekateros.
