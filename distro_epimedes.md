# Hekateros Epimedes Distribution
&#8962; [**Home**](https://github.com/roadnarrows-robotics/hekateros/wiki)<br>
&#8678; [**Back**](https://github.com/roadnarrows-robotics/hekateros/wiki/Distribution)<br>

![Epimedes][logo_epimedes]

The middle finger &#183;
The finger who shall not be named&#183;
Month of May

## Status
In Development (expected stable, official branch release 2016.06.30)

## Brief
The Epimedes distrubution will provide extended features and visualizers for
the robot. 

## Prerequisites
Note that all prerequisites are subject to change.

**System** | **Component** | **Branch/Version**
  ------   |   ---------   |   --------------
Hekateros Robot | Hardware | 2.x (odroid xu4)
Hekateros Robot | OS | Ubuntu 16.04 LTS (Xenial) 32-bit armhf</td>
Hekateros Host | OS | Ubuntu 16.04 LTS (Xenial) 64-bit amd64</td>
ROS.org | ros-kame-PACKAGE | kame
ROS Industrial | industrial_core | branch kame-devel
ROS Third Party | usb_cam | branch develop
RoadNarrows ROS | peripherals<br>hekateros | branch master<br>branch epimedes
RoadNarrows SDKs | rnr-hekateros-dev<br>rnr-peripherals-dev | &ge; 3.3.4<br>&ge; 1.3.2

## Clone
<b>Note:</b> Use master branch until the epimedes branch is released.
```
git clone https://github.com/roadnarrows-robotics/hekateros --branch epimedes
```

## Description
Planned distro functionality includes:
* gazebo
* recording
* object auto localization and orientation
* auto-trajectory to object


<!-- images -->
[logo_epimedes]: https://github.com/roadnarrows-robotics/hekateros/wiki/images/ArtemisionZeusEpimedes256.png
[logo_epimedes_sm]: https://github.com/roadnarrows-robotics/hekateros/wiki/images/ArtemisionZeusEpimedes128.png
