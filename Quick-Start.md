# Quick Start Guide
If you're here, it's probably because:
* A) You have just opened a brand new Hekateros robotic manipulator, and you want to learn how to use it!
* B) You are keen on taking a virtual Hekateros for a test drive in a simulated environment
* C) You are a robot enthusiast, and like all things related to robotics
* D) You have unwittingly followed a series of internet links, that have led you here dazed and wondering "How/Why?"

## Prerequisites:
## Baby Steps:
## What Next?

## Prerequisites:
The hekateros ROS packages were developed under:
 * _Ubuntu 12.04 64-bit_
 * _ROS Groovy Galapagos_ 

### Installing Ubuntu and ROS: 
* Install Ubuntu 12.04 (Long Term Support LTS) 64-Bit:
  * [ubuntu.com](http://www.ubuntu.com/download/desktop)
* Install ROS on your system as described here: 
  * [http://www.ros.org/wiki/groovy/Installation/Ubuntu](http://www.ros.org/wiki/groovy/Installation/Ubuntu)
* Be sure to install utilities for the new _catkin_ build system, and to source the ROS configuration file:
  * sudo apt-get install python-wstool
  * sudo source /opt/ros/groovy/setup.bash
* It is helpful to understand the basics about ROS before moving on. Follow some of the tutorials here:
  * [http://www.ros.org/wiki/ROS/Tutorials](http://www.ros.org/wiki/ROS/Tutorials)

### Installing RoadNarrows Libraries:
  * TODO(dhp) - add instructions for roadnarrows apt repo)
* Create a catkin workspace somewhere on your system (e.g. in your home directory) and add the Hekateros ROS packages to the workspace:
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
  * ??? Chess ??? Dance ???
* Contribute!
  * When developing your own software for Hekateros, we recommend forking the official github repository. If you develop some new application or functionality, we would greatly appreciate notifying RoadNarrows by issuing a "pull request"
