### Preliminaries
<b>N.B. These instructions only apply to Hekateros 1.1 and 1.2 arms. All newer versions of the arm have the software update mechanisms pre-installed.</b>

The Hekateros on-target processor is a Texas Instruments omap single core, 32-bit arm7 processor running Linaro. Linaro is the embedded version of Ubuntu.

* All commands below execute on target via a terminal window connected to the Hekateros console port or by an ssh window.
* Software installation requires Hekateros to have network connectivity and DNS services.

### Step One: Stop All Hekateros Services
```bash
sudo hek_service stop
```
The red Alarm LED and the blue Status LED should begin to flash, indicating no robotic services.

### Step Two: Install RoadNarrows System SDK Dependencies
RoadNarrows maintains a debian package repository for their core software libraries. 

Add the RoadNarrows GPG public key using "apt-key add"
```bash
wget -O - http://roadnarrows.com/packages.roadnarrows.key | sudo apt-key add -
```

Add the RoadNarrows repository to your list of apt-get sources
``` bash
sudo sh -c "echo 'deb [arch=armhf] http://roadnarrows.com/distro/apt-linaro-omap stable main' > /etc/apt/sources.list.d/rnr.sources.list" 
```

Update the apt cache
``` bash
sudo apt-get update
```

Install the required RoadNarrows packages
``` bash
sudo apt-get install rnr-hekateros-dev rnr-peripherals-dev
```

Download and install the dynamic linker configuration file and update the system cache. This will replace the existing files.
```bash
sudo rm /etc/ld.so.conf.d/00local.conf
sudo rm /etc/ld.so.conf.d/rnr.conf  # may or may not exist
sudo wget -P /etc/ld.so.conf.d http://roadnarrows.com/distro/extras/rnr.conf
sudo ldconfig
```

Replace the cmake configuration file. This file informs RoadNarrows ROS packages where the RoadNarrows system libraries reside.
```bash
sudo rm /usr/local/lib/cmake/rnr/rnr-config.cmake
sudo wget -P /usr/local/lib/cmake/rnr http://roadnarrows.com/distro/extras/rnr-config.cmake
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
rm -fr build/ devel/  # clean any state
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