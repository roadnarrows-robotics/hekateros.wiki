## Prerequisites
* The software installation procedures must have completed. (See [Host Installation Guide](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Host-Installation-Guide))

### &#9654; Step One: Update RoadNarrows System SDK Dependencies
RoadNarrows maintains a debian package repository for their core software libraries. Depending on you Ubuntu configuration, the RoadNarrows System SDK packages may be semi-automatically install.

Update the required RoadNarrows packages
``` bash
sudo apt-get install rnr-hekateros-dev rnr-peripherals-dev
```

### &#9654; Step Two: Installing the Hekateros ROS packages

Update to latest source:
``` bash
cd ~/catkin_rnr/src/peripherals
git pull
cd ~/catkin_rnr/src/hekateros
git pull
```

Build the Hekateros ROS packages:
``` bash
cd ~/catkin_rnr
catkin_make
```