While the Hekateros software may be executed entirely on the embedded computer module (COM) in the Hekateros platform, it is  recommended that users interface with the arm through a Host Computer. This page provides detailed configuration and installation instructions for the Hekateros ROS interface on a development host machine.

The Hekateros ROS packages are supported under Ubuntu Linux 12.04 (64 bit). Effective use of the Hekateros software requires a working knowledge of Linux and the BASH command line. If you're new to Linux, git/github, or the BASH command line - visit these pages first to get your bearings: 

* [Setup Git](https://help.github.com/articles/set-up-git)
* [linuxcommand.org](http://www.linuxcommand.org/)

### Step One: Install Ubuntu 12.04 (64Bit)
**Instructions for installing Ubuntu 12.04 (Long Term Support LTS) 64-Bit can be found here:**
  * [http://www.ubuntu.com/download/desktop](http://www.ubuntu.com/download/desktop) - (be sure to install the 64 bit version!)

### Step Two: Install ROS (Groovy or newer)
**Instructions for installing ROS on you new Ubuntu System can be found here:**
  * [http://www.ros.org/wiki/groovy/Installation/Ubuntu](http://www.ros.org/wiki/groovy/Installation/Ubuntu)

Be sure to install additional utilities for the new _catkin_ build system...
``` bash 
sudo apt-get install python-wstool
```

... and the ROS [_MoveIt!_](http://moveit.ros.org/wiki/MoveIt!) motion planning framework...
``` bash 
sudo apt-get install ros-groovy-moveit-full ros-groovy-robot-model-visualization
```

... _and_ the control-msgs package
``` bash 
sudo apt-get install ros-groovy-control-msgs
```

... don't forget to run rosdep...
```bash
sudo rosdep init
rosdep update
```

... and finally, source the ROS configuration files:
``` bash 
source /opt/ros/groovy/setup.bash
```

**Recommended**: If you want the ROS setup.bash script to be sourced automatically whenever a new terrminal is opened, add the previous command to the end of your .bashrc.
``` bash
echo "source /opt/ros/groovy/setup.bash" >> ~/.bashrc
```
**Before moving on, please follow some of the [ROS Tutorials](http://www.ros.org/wiki/ROS/Tutorials).**

### Step Three: Install RoadNarrows System Dependencies
RoadNarrows maintains a debian package repository for their core software libraries. 

Add the RoadNarrows GPG public key using "apt-key add"
```bash
wget -O - http://roadnarrows.com/packages.roadnarrows.key | sudo apt-key add -
```

Add the RoadNarrows repository to your list of apt-get sources
``` bash
sudo sh -c "echo 'deb [arch=amd64] http://roadnarrows.com/distro/apt precise main' > /etc/apt/sources.list.d/rnr.sources.list" 
```

Update the apt cache
``` bash
sudo apt-get update
```

Install the required RoadNarrows packages
``` bash
sudo apt-get install rnr-hekateros-dev rnr-peripherals-dev
```

Also install the python-imaging libraries for GUI support.
```bash
sudo apt-get install python-imaging python-imaging-tk
```

Download and install the rnr-config.cmake file
```bash
sudo wget -P /usr/local/lib/cmake/rnr http://roadnarrows.com/distro/rnr-config.cmake
```

Finally - You are ready to install the Hekateros ROS packages!!!

### Step Four: Installing the Hekateros ROS packages
We recommend overlaying the Hekateros ROS packages on your existing ROS installation using a catkin workspace (see [Catkin Tutorials](http://www.ros.org/wiki/catkin/Tutorials/)).

Create a directory for your catkin workspace (for example in your home directory)
``` bash
mkdir -p ~/catkin_rnr/src
```

Initialize the catkin workspace
``` bash
cd ~/catkin_rnr/src
catkin_init_workspace
```

Clone the required ROS packages inside the catkin_rnr/src directory
``` bash
git clone http://github.com/roadnarrows-robotics/hekateros
git clone http://github.com/roadnarrows-robotics/peripherals
git clone https://github.com/ros-industrial/industrial_core
```

Build the Hekateros ROS packages:
``` bash
cd ~/catkin_rnr
catkin_make
```

Source devel/setup.bash to add this workspace to your ROS search paths:
``` bash
source ~/catkin_rnr/devel/setup.bash
```

**Recommended:** If you want the RoadNarrows setup.bash script to be sourced automatically whenever a new terrminal is opened, add the previous command to the end of your .bashrc.
``` bash
echo "source ~/catkin_rnr/devel/setup.bash" >> ~/.bashrc
```

### Step Five: Perform an Installation Sanity Check
At this point, the Hekateros ROS packages should be installed, and your system should be configured. To verify, please run the hekateros_control sanity_check_installation script.
```bash
rosrun hekateros_control hek_panel
```