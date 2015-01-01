## Contents
* [**Overview**](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-ROS#overview)
* [**Hekateros ROS Packages**](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-ROS#hekateros-ros-packages)
 * [**Hekateros Core ROS Nodes**](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-ROS#hekateros-core-ros-nodes)
 * [**hekateros_control**](https://github.com/roadnarrows-robotics/hekateros/wiki/hekateros_control)
 * [**hek_panel**](https://github.com/roadnarrows-robotics/hekateros/wiki/hek_panel)
 * [**hek_teleop**](https://github.com/roadnarrows-robotics/hekateros/wiki/hek_teleop)
 * [**xbox_360**](https://github.com/roadnarrows-robotics/hekateros/wiki/xbox_360)
* [**Hekateros ROS Scripts**](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-ROS#hekateros-ros-scripts)
 * [**calibrate**](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-ROS#calibrate)
 * [**reload_config**](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-ROS#reload_config)

# Overview
Hekateros is a ROS operated robot. It conforms to ROS Industrial as much as
possible and supports the **MoveIt!** and **image_pipeline** ROS package stacks.
The Hekateros ROS packages provide a variety of features for the Hekateros 4DOF
and 5DOF robotic manipulators, including: a hardware control package, universal
robot description files ( URDF ) for use in simulation, and semantic robot
description files ( SRDF ) for integration with MoveIt! (the ROS motion
planning suite), as well as a number of example roslaunch (.launch) files to
help you get started.

## Philosophy
The Hekateros is optimized for educators to teach robotic fundamentals and for
researchers and developers to  build customize applications. Therefore, the
Hekateros ROS packages are open source. However, this does require more manual
steps for system updates and a good understanding of build systems.
See [**Installation Guide**](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Installation-Guide) for more details.

## Contact
If you have any requests for additional features or bug-fixes, feel free to use
the github issue tracking system, or contact the package maintainer directly.

## ROS
ROS is a feature-rich, actively developed project with many contributors.
It is expected that the researchers, developers, and users of packages for the
Hekateros become very familiar with ROS.

See [**ros.org**](http://www.ros.org/) for complete ROS documentation and list of available resources.

The Hekateros comes pre-installed with many ROS packages along with Hekateros
specific ROS packages.

### Supported ROS Releases 
* Groovy Galapagos for [Idas](https://github.com/roadnarrows-robotics/hekateros/wiki/Distributions#idas)
* Indigo Igloo for [Jasius](https://github.com/roadnarrows-robotics/hekateros/wiki/Distributions#jasius) (in development)

# Hekateros ROS Packages
The RoadNarrows developed ROS packages specific to Hekateros are open source.
Use the _git_ facilities to retrieve the source into your catkin workspace.
On target, the source directory tree (for hosts, the workspace root directory
is different):
```bash
/opt/hekateros_ros/         # workspace root
  src/                      # source directory
    hekateros/              # RN Hekateros packages
      hekateros/            # meta-package to tie all the Hekateros ROS packages together
      hekateros_apps/       # application for demos (future)
      hekateros_control/    # core control package provides ROS Industrial compliant Hekateros interfaces
      hekateros_desc/       # robot physical description stl and urdf files.
      hekateros_launch/     # a collection of ROS launch files to make building hekateros ROS applications easy
      hekateros_moveit/     # Hekateros MoveIt! configuration and launch files
      hekateros_rosbridge/  # web interface to Hekateros (future)
    industrial_core/        # as-is ROS Industrial packages
    peripherals/            # RN peripheral packages
```

## Hekateros Core ROS Nodes

### Screen Shots
#### Node Graph: hekateros_control
![Node Graph of hekateros_control](https://github.com/roadnarrows-robotics/hekateros/wiki/images/rqt_graph_hek_control.png)

[Enlarge](https://github.com/roadnarrows-robotics/hekateros/wiki/images/rqt_graph_hek_control.png)

#### Node Graph: hekateros_control, hek_panel, xbox_360, hek_teleop
![Node Graph: hekateros_control, hek_panel, xbox_360, hek_teleop](https://github.com/roadnarrows-robotics/hekateros/wiki/images/rqt_graph_hek_control_panel_teleop.png)

[Enlarge](https://github.com/roadnarrows-robotics/hekateros/wiki/images/rqt_graph_hek_control_panel_teleop.png)

## hekateros_control
The core Hekateros ROS interface is provided by a single ROS node -
**_hekateros_control_**. It is the Main Man.
All things robotic flow enlightened from here.

[**man page**](https://github.com/roadnarrows-robotics/hekateros/wiki/hekateros_control)

## hek_panel
The **_hek_panel_** ROS node presents a graphical user interface to the user of
the connected Hekateros.

[**man page**](https://github.com/roadnarrows-robotics/hekateros/wiki/hek_panel)

## hek_teleop
The **_hek_teleop_** ROS node provides teleoperation of the Hekateros.
The node sits between the Human Interface Device (HID) node and the
**_hekateros_control_** node. It translates HID actions into Hekateros
movements and operations. 

[**man page**](https://github.com/roadnarrows-robotics/hekateros/wiki/hek_teleop)

## xbox_360
The **_xbox_360_** ROS node provides ROS interfaces to Xbox360 game controllers.

[**man page**](https://github.com/roadnarrows-robotics/hekateros/wiki/xbox_360)

# Hekateros ROS Scripts
## calibrate
### Node Summary
  Datum                 |  Value
  :-----                |  :-----
**Meta Package:**       | hekateros
**Package:**            | hekateros_control
**Node:**               | calibrate
**Platforms:**          | target, host
**Maintainer Status:**  | maintained
**Maintainer:**         | RoadNarrows
**Author:**             | Robin Knight
**License:**            | MIT

### Description
ROS node script to initiate Hekateros calibration via the command-line or a 
shell script.

### Usage
```bash
$ rosrun hekateros_control calibrate
```

## reload_config
### Node Summary
  Datum                 |  Value
  :-----                |  :-----
**Meta Package:**       | hekateros
**Package:**            | hekateros_control
**Node:**               | reload_config
**Platforms:**          | target, host
**Maintainer Status:**  | maintained
**Maintainer:**         | RoadNarrows
**Author:**             | Robin Knight
**License:**            | MIT

### Description
ROS node script to force the running _**hekateros_control**_ to reload tuning
parameter configuration.
See [Tuning](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning)
for tuning parameter details.

### Usage
```bash
$ rosrun hekateros_control reload_config
```
