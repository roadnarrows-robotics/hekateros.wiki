If you've found yourself on this page, it's _probably_ because:
* **A)** You've just purchased a Hekateros robotic manipulator, and you want to learn about using the Hekateros ROS interface.
* **B)** You'd like to take Hekateros for a test drive in a virtual rviz/gazebo simulation 
* **C)** You are a robot enthusiast, and you just can't get enough robots!

Well any way you look at it... you're in _luck_! This page will tell you everything you need to get started with your new (or virtual) Hekateros robotic manipulator.

#### You may want to visit the [ROS Hekateros - Installation Guide](https://github.com/roadnarrows-robotics/hekateros/wiki/ROS-Hekateros-Installation-Guide) first.

Have fun!

![Hekateros](http://www.roadnarrows.com/r-and-d/Hekateros/img/hek_git.png)

## Prerequisites:
The Hekateros ROS package has the following dependenciees:
 * **Ubuntu 12.04 64-bit**
 * **ROS Groovy Galapagos** (or newer)
   * [MoveIt!](http://moveit.ros.org/wiki/MoveIt!) - ROS's motion planning library
   * [ROS Industrial](https://github.com/ros-industrial/industrial_core)
 * **RoadNarrows System Libraries**
   * [librnr](http://www.roadnarrows.com/distro/librnr/latest/srcdoc/)
   * [libserial](http://www.roadnarrows.com/distro/libserial/latest/srcdoc/) 
   * [peripherals](http://www.roadnarrows.com/distro/peripherals/latest/srcdoc/)
   * [netmsgs](http://www.roadnarrows.com/distro/netmsgs/latest/srcdoc/)
   * [botsense](http://www.roadnarrows.com/distro/botsense/latest/srcdoc/)
   * [Dynamixel] - coming soon
   * [Hekateros] - coming soon

Visit the [ROS Hekateros - Installation Guide](https://github.com/roadnarrows-robotics/hekateros/wiki/ROS-Hekateros-Installation-Guide) for detailed system configuration instructions.

## Packages Overview:
The Hekateros ROS packages provide a variety of features for the 4DOF and 5DOF robotic manipulators, including: a hardware control package, universal robot description files ( **URDF** ) for use in simulation, and semantic robot description files ( **SRDF** ) for integration with [MoveIt!](http://moveit.ros.org) (the ROS motion planning suite), as well as a number of example roslaunch (.launch) files to help you get started. 

#### A brief map of the hekateros ROS packages:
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
How about trying out some of the more advanced examples?
* [Hekateros ROS Examples](https://github.com/roadnarrows-robotics/hekateros/wiki/ROS-Hekateros-Examples)
  * [MoveIt - Motion Planning](https://github.com/roadnarrows-robotics/hekateros/wiki/ROS-Hekateros-Examples:-MoveIt)
  * More coming soon!

## Contribute!
* When developing your own software for Hekateros, we recommend forking the official github repository. If/When you develop some great new application or functionality, we would greatly appreciate your contributions to the main project!
