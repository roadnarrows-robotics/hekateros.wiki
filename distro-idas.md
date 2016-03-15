# Hekateros Idas Distribution

![Idas][logo_idas]
The little finger &#183; <br>The pinky &#183; The virtual mic on a hand phone &#183; The characteristic devilish pose used by Dr. Evil and Mini-Me<br> &#183; January

## Status
End-of-Life

## Brief

Idas is the first official software release of Hekateros.
It provides basic robotic functionality under ROS.

## Prerequisites
**System** | **Component** | **Branch/Version**
  ------   |   ---------   |   --------------
Hekateros Robot | Hardware | 1.x (gumstix overo version)
Hekateros Robot | OS | Linaro 3.5.0 OMAP Arm 32-bit
Hekateros Host | OS | Ubuntu 12.04 LTS (Precise) 64-bit </td>
ROS.org | ros-groovy-PACKAGE | groovy
ROS Industrial | industrial_core | branch groovy-devel
RoadNarrows Hekateros ROS | hekateros<br>peripherals | branch idas-1.1.0<br>branch idas-1.1.0


<tr><td rowspan="9">RoadNarrows SDK Packages</td>
  <td>rnr-botsense-dev</td><td>&ge; 3.0.4</td></tr>
<tr><td>rnr-dynamixel-dev</td><td>&ge; 2.8.0</td></tr>
<tr><td>rnr-gpio-dev</td><td>&ge; 1.2.0</td></tr>
<tr><td>rnr-hekateros-dev</td><td>&ge; 3.2.0</td></tr>
<tr><td>rnr-i2c-dev</td><td>&ge; 1.2.2</td></tr>
<tr><td>rnr-librnr-dev</td><td>&ge; 1.13.0</td></tr>
<tr><td>rnr-libserial-dev</td><td>&ge; 1.13.0</td></tr>
<tr><td>rnr-netmsgs-dev</td><td>&ge; 1.1.2</td></tr>
<tr><td>rnr-peripherals-dev</td><td>&ge; 1.2.3</td></tr>
</table>

### Description
Idas is the very first Hekateros distribution. Basic robotic functionality was
the focus of development for this distribution. Features:
* Base line, real-time embedded software. 
* GitHub repositories.
* ROS catkin package structure.
* _**hekateros_control**_ ROS node.
* _**heks_panel**_ ROS node.
* _**hek_teleop**_ ROS node.
* _**xbox_360**_ ROS node.
* Boot-up scripts.
* Simple utilities.
* Basic MoveIt! support.
* GStreamer camera support.

[logo_idas]: https://github.com/roadnarrows-robotics/hekateros/wiki/images/ArtemisionZeusIdas256.png
[logo_idas_sm]: https://github.com/roadnarrows-robotics/hekateros/wiki/images/ArtemisionZeusIdas128.png
