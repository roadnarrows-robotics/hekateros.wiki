Currently, the Hekateros ROS packages are supported only under Ubuntu Linux 12.04 (64 bit version).

Installing Ubuntu, ROS, and the supporting Hekateros packages may be intimidating for a first-timer, but  if you follow this step-by-step guide, you'll do just fine! We provide some helpful pointers along the way - e.g. if you're brand new to Linux, git/github, or the BASH command line, this guide will cover some of the basics - [Setup Git](https://help.github.com/articles/set-up-git)

A more detailed introduction to the BASH command line can be found here: [linuxcommand.org](http://www.linuxcommand.org/)

### Step One: Install Ubuntu 12.04 (64Bit): 
**Instructions for installing Ubuntu 12.04 (Long Term Support LTS) 64-Bit can be found here:**
  * [http://www.ubuntu.com/download/desktop](http://www.ubuntu.com/download/desktop) - (be sure to install the 64 bit version!)

### Step Two: Install ROS (Groovy or newer)
**Instructions for installing ROS on you new Ubuntu System can be found here:**
  * [http://www.ros.org/wiki/groovy/Installation/Ubuntu](http://www.ros.org/wiki/groovy/Installation/Ubuntu)

Be sure to install additional utilities for the new _catkin_ build system...
``` bash 
    $ sudo apt-get install python-wstool
```

... and the ROS [_MoveIt!_](http://moveit.ros.org/wiki/MoveIt!) motion planning framework...
``` bash 
    $ sudo apt-get install ros-groovy-moveit-full ros-groovy-robot-model-visualization
```

... and finally, source the ROS configuration files:
``` bash 
    $ source /opt/ros/groovy/setup.bash
```

**Note:** If you want the ROS setup.bash script to be sourced automatically whenever a new terrminal is opened, add the previous command to the end of your .bashrc.
``` bash
    $ echo "source /opt/ros/groovy/setup.bash" >> ~/.bashrc
```

##### Before moving on, please follow some of the tutorials, [here](http://www.ros.org/wiki/ROS/Tutorials), to learn more about ROS:

### Step Three: Install RoadNarrows System Dependencies: 
##### BROKEN - RoadNarrows Core libraries will be deployed soon.

RoadNarrows maintains a debian package repository for their core software libraries. 

Add the RoadNarrows repository to your list of apt-get sources
``` bash
    $ sudo sh -c "echo 'deb [arch=amd64] http://roadnarrows.com/legal/mire-support/apt precise main' > /etc/apt/sources.list.d/rnr.sources.list" 
```

Update the apt cache
``` bash
    $ sudo apt-get update
```

Install the required RoadNarrows packges (**broken, but coming soon!**)
``` bash
    $ sudo apt-get install rnr-hekateros-dev rnr-peripherals-dev
```

### Finally - You can install the Hekateros ROS packages!!!
For now, there are no binary packages available for the Hekateros ROS packages. The recommended method for installation is to overlay the Hekateros ROS packages on your system with a catkin workspace (see [Catkin Tutorials](http://www.ros.org/wiki/catkin/Tutorials/) for more details on the new ROS build system):

* Create a directory for your catkin workspace

``` bash
    $ mkdir -p ~/catkin_rnr/src
```

* Initialize the catkin workspace

``` bash
    $ cd ~/catkin_rnr/src
    $ catkin_init_workspace
```

* Clone the required ROS packages

``` bash
    $ echo "instructions coming soon!"
```

* Build the hekateros ROS packages:

``` bash
    $ cd ~/catkin_rnr
    $ catkin_make
```
* Source devel/setup.bash to add this workspace to your ROS search paths:

``` bash
    $ source devel/setup.bash
```