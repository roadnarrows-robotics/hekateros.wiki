### Prerequisites
* All commands below execute on target via a terminal window connected to the Hekateros console port or by an ssh window.
* Software upgrade requires Hekateros to have network connectivity and DNS services.
* The software installation procedures must have completed. (Preloaded for Heketeros v1.3+)

### Step One: Stop All Hekateros Services
```bash
sudo hek_service stop
```
The red Alarm LED and the blue Status LED should begin to flash, indicating no robotic services.

### Step Two: Update RoadNarrows System SDK Dependencies
RoadNarrows maintains a debian package repository for their core software libraries. 

Install the required RoadNarrows packages
``` bash
sudo apt-get install rnr-hekateros-dev rnr-peripherals-dev
```

### Step Three: Installing the Hekateros ROS packages

Update to latest source:
``` bash
cd /opt/hekateros_ros/src/peripherals
git pull
cd /opt/hekateros_ros/src/hekateros
git pull
```

Build the Hekateros ROS packages:
``` bash
cd /opt/hekateros_ros
catkin_make
```
### Step Four: Restart All Hekateros Services
```bash
sudo hek_service start
```
After about a minute the red Alarm LED should turn off and the blue Status LED should be solid on.
Source devel/setup.bash to add this workspace to your ROS search paths:

If this does not work, try to to power cycle the system:
``` bash
sudo halt
```
Power cycle when halted.