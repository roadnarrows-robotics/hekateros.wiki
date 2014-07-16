### The Software
There are two sets of software specifically developed for Hekateros:
* RoadNarrows System SDK Package Binaries - updated via the <em>'apt-get'</em> Linux mechanism.
* RoadNarrows ROS Open-Source Software - updated via the <em>'git pull'</em> and <em>'catkin_make'</em> mechanisms.

### The Division of Labor
The Hekateros software spans both the Hekateros embedded target and the networked Linux host platforms. Hekateros works optimally when the target functions are allocated to the real-time control of the arm, while the hosts provide user interfaces and high-level functions such as motion planning and vision processing. To recap:
* Hekateros Embedded Target
* Hekateros Networked Host(s)

### Specific Software Installation and Update Guides
* [**Target Installation Guide**](https://github.com/roadnarrows-robotics/hekateros/wiki/Target-Hekateros-Installation-Guide)
* [**Target Update Guide**](https://github.com/roadnarrows-robotics/hekateros/wiki/Target-Hekateros-Update-Guide)
* [**Host Installation Guide**](https://github.com/roadnarrows-robotics/hekateros/wiki/Host-Hekateros-Installation-Guide)
* [**Host Update Guide**](https://github.com/roadnarrows-robotics/hekateros/wiki/Host-Hekateros-Update-Guide)