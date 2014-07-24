### The Software
There are two sets of software specifically developed for Hekateros:
* RoadNarrows System SDK Package Binaries - updated via the <em>'apt-get'</em> Linux mechanism.
* RoadNarrows ROS Open-Source Software - updated via the <em>'git pull'</em> and <em>'catkin_make'</em> mechanisms.

### The Division of Labor
The Hekateros software spans both the Hekateros embedded target and the networked client Linux host platforms. Hekateros works optimally when the target functions are allocated to the real-time control of the arm, while the hosts provide user interfaces and high-level functions such as motion planning and vision processing. To recap:
* Hekateros Embedded Target
* Hekateros Networked Host Clients(s)

### Specific Software Installation and Update Guides
* [**Target Installation Guide**](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Target-Installation-Guide)
* [**Target Update Guide**](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Target-Update-Guide)
* [**Host Installation Guide**](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Host-Installation-Guide)
* [**Host Update Guide**](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Host-Update-Guide)