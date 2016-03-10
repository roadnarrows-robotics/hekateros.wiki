# Overview
Hekateros software installation and update guides.

### Contents
* [**Target Installation Guide**](https://github.com/roadnarrows-robotics/hekateros/wiki/Target-Installation-Guide)
* [**Target Update Guide**](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Target-Update-Guide)
* [**Host Installation Guide**](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Host-Installation-Guide)
* [**Host Update Guide**](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Host-Update-Guide)

## Background
There are two sets of software specifically developed by RoadNarrows Robotics
for Hekateros. Both must be kept in sync.

#### RoadNarrows System SDK Packages
The RoadNarrows System Software Development Kits are development packages
comprising of binaries, headers, and configuration files.
For the Hekateros, the SDKs provided the real-time robotic framework.
For designers, the SDKs provide a standardize way to develop applications.
The interfaces are open and are documented on line at
[RoadNarrows Distro](http://roadnarrows.com/distro).
Depending on the SDK, the source may or may not be open.
The SDKs are updated via the <em>'apt-get'</em> Linux mechanism.

#### RoadNarrows ROS Packages
The RoadNarrows Robot Operating System packages are open-source software
specifically designed to make the Hekateros ROS compliant.
These packages are updated via the <em>'git pull'</em> and
<em>'catkin_make'</em> mechanisms.

#### The Division of Labor
The Hekateros software spans both the Hekateros embedded target and the
networked client Linux host platforms. Hekateros works optimally when the
target functions are allocated to the real-time control of the arm, while the
hosts provide user interfaces and high-level functions such as motion planning
and vision processing. To recap:
* Hekateros Embedded Target
* Hekateros Networked Host Clients(s)
