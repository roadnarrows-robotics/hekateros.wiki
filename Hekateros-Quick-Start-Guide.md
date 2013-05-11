If you've found yourself on this page, it's _probably_ because:
* **A)** You have just opened a brand new Hekateros robotic manipulator, and you want to learn how to use it!
* **B)** You are keen on taking a virtual Hekateros for a test drive in a simulated environment
* **C)** You are a robot enthusiast, and you just can't get enough robots! Or...
* **D)** You have unwittingly followed a series of unfortunate links that have led you here dazed and wondering "How?" and/or "Why?" you got here.

Well any way you look at it... You're in luck! This page will tell you the "How" and the "Why", and just about everything else that you need to know to get started with a new (or simulated) Hekateros robotic manipulator and [ROS](ros.org).

## Overview:
The Hekateros ROS packages provide a variety of software support for the 4DOF and 5DOF robotic manipulators. A brief map of the packages:
* **hekateros** - A ROS _meta-package_ that will allow you to install all hekateros-related software in one fell keystroke.
* **hekateros_control** - This is the hardware interface package. It contains all of the 
* **hekateros_desc**
* **hekateros_launch**
* **hekateros_moveit_4dof**
* **hekateros_moveit_5dof**

## Prerequisites:
The Hekateros ROS packages were developed under:
 * _Ubuntu 12.04 64-bit_
 * _ROS Groovy Galapagos_ 

Therefore, before you can use this software - you must have a machine (real or virtual will do) running Ubuntu 12.04, with ROS and several RoadNarrows libraries installed.

### Install Ubuntu: 
* Instructions for installing Ubuntu 12.04 (Long Term Support LTS) 64-Bit can be found here:
  * [ubuntu.com/download/desktop](http://www.ubuntu.com/download/desktop)

### Install ROS (Groovy or newer)
* Instructions for installing ROS on you new Ubuntu can be found here:
  * [http://www.ros.org/wiki/groovy/Installation/Ubuntu (http://www.ros.org/wiki/groovy/Installation/Ubuntu)
* Be sure to install utilities for the brand spankin' new _catkin_ build system, and to source the ROS configuration files:
  * sudo apt-get install python-wstool
  * sudo source /opt/ros/groovy/setup.bash
* It is helpful to understand the basics about ROS before moving on. Follow some of the tutorials here:
  * [http://www.ros.org/wiki/ROS/Tutorials](http://www.ros.org/wiki/ROS/Tutorials)

### Install RoadNarrows Hekateros System Software Libraries:
* Installing RoadNarrows System Libraries:
  * TODO(dhp) - add instructions for roadnarrows apt repo)

### Finally - You can install the Hekateros ROS packages!!!
* Installing the Hekateros ROS Packages:
  * mkdir ~/catkin_ws/src
  * cd ~/catkin_ws/src
  * catkin_init_workspace
  * wstool init
  * wstool set hekateros --git http://github.com/roadnarrows-robotics/hekateros
* Build the hekateros ROS packages:
  * cd ~/catkin_ws
  * catkin_make
* Source devel/setup.bash to add this workspace to your ROS search paths:
  * source devel/setup.bash
* Try some of the examples:
  * sim
  * minimal launch
  * Coming soon - chess, looking at you, defend the goal

## Contribute!
  * When developing your own software for Hekateros, we recommend forking the official github repository. If you develop some new application or functionality, we would greatly appreciate notifying RoadNarrows by issuing a "pull request"
