# Hekateros Software Installation Guide
Hekateros software installation and update guides.

##### Contents
* [**Robot Software Installation**](https://github.com/roadnarrows-robotics/hekateros/wiki/sw_install_robot)
* [**Robot Software Update**](https://github.com/roadnarrows-robotics/hekateros/wiki/sw_update_robot)
* [**Host Software Installation**](https://github.com/roadnarrows-robotics/hekateros/wiki/sw_install_host)
* [**Host Software Update**](https://github.com/roadnarrows-robotics/hekateros/wiki/sw_update_host)

---

## Background
There are two sets of software specifically developed by RoadNarrows Robotics
for Hekateros - RoadNarrows SDK and ROS packages.
Moreover, since the Hekateros works optimally in a networked 
environment, RoadNarrows Robotics supports two targets. All must be kept in
sync for proper operation.

### Software Matrix
**Target** | **Software**
  ------   |  -----------
Hekateros Embedded Robot | RoadNarrows SDK Packages<br>RoadNarrows ROS Packages
Hekateros Networked Host | RoadNarrows SDK Packages<br>RoadNarrows ROS Packages

### RoadNarrows SDK Packages
The RoadNarrows Software Development Kits are development packages
comprising of binaries, headers, and configuration files.
For the Hekateros, the SDKs provided the real-time robotic framework and
are independent of ROS.
For designers, the SDKs provide a standardize way to develop applications.
The interfaces are open and are documented on line at
[TBD](http://roadnarrows.com).
Depending on the SDK, the source may or may not be open.
The SDKs are updated via the <em>'apt-get'</em> Linux mechanism.

### RoadNarrows ROS Packages
The RoadNarrows Robot Operating System packages are open-source software
specifically designed to make the Hekateros ROS compliant.
These packages are updated via the <em>'git pull'</em> and
<em>'catkin_make'</em> mechanisms.

### The Division of Labor
The Hekateros software spans both the Hekateros embedded robot and the
networked client Linux host platforms. Hekateros works optimally when the
target functions are allocated to the real-time control of the robot, while the
hosts provide user interfaces and high-level functions such as motion planning
and vision processing. The targets:
* Hekateros Embedded Robot
* Hekateros Networked Hosts
