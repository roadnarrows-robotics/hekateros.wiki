### Step One: Install Ubuntu 12.04 (64Bit): 
* **Instructions for installing Ubuntu 12.04 (Long Term Support LTS) 64-Bit can be found here:**
  * [http://www.ubuntu.com/download/desktop](http://www.ubuntu.com/download/desktop)

### Step Two: Install ROS (Groovy or newer)
* **Instructions for installing ROS on you new Ubuntu System can be found here:**
  * [http://www.ros.org/wiki/groovy/Installation/Ubuntu](http://www.ros.org/wiki/groovy/Installation/Ubuntu)

* Be sure to install additional utilities for the new _catkin_ build system...
```bash 
    $ sudo apt-get install python-wstool
```

* ... and the ROS MoveIt! motion planning framework...
```bash 
    $ sudo apt-get install ros-groovy-moveit-full ros-groovy-robot-model-visualization
```

* ... and finally, source the ROS configuration files:
```bash 
    $ source /opt/ros/groovy/setup.bash
```

* **Note:** If you want the ROS setup.bash script to be sourced automatically whenever a new terrminal is opened, add the previous command to the end of your .bashrc.
```bash
    $ echo "source /opt/ros/groovy/setup.bash" >> ~/.bashrc
```

* It is helpful to understand the basics about ROS before moving on. Follow some of the tutorials here:
  * [http://www.ros.org/wiki/ROS/Tutorials](http://www.ros.org/wiki/ROS/Tutorials)

### Step Three: Install RoadNarrows System Dependencies:
RoadNarrows maintains a debian package repository for their core software libraries. For access to this repository, you must add the repository to your list of apt sources.
```bash
    $ sudo sh -c "echo 'deb [arch=amd64] http://roadnarrows.com/legal/mire-support/apt precise main' > /etc/apt/sources.list.d/rnr.sources.list" 
```
* TODO - dhp - add instructions for using RN's apt-get repo

### Finally - You can install the Hekateros ROS packages!!!
* Until the Hekateros package is available via apt-get, the packages must be downloaded and built from source.
* We recommend overlaying the Hekateros packages on your ROS installation with a catkin workspace (see [Catkin Tutorials](http://www.ros.org/wiki/catkin/Tutorials/) for more details on the new ROS build system):
```bash
mkdir -p ~/catkin_rnr/src
cd ~/catkin_rnr/src
catkin_init_workspace
wstool init
wstool set hekateros --git http://github.com/roadnarrows-robotics/hekateros
wstool update hekateros
```

* Build the hekateros ROS packages:
```bash
cd ~/catkin_rnr
catkin_make
```
* Source devel/setup.bash to add this workspace to your ROS search paths:
```bash
source devel/setup.bash
```