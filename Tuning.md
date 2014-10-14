# ![USB Console](https://github.com/roadnarrows-robotics/hekateros/wiki/images/tuning_fork.png) Overview
The Hekateros can be tuned for optimization of performance and for ease of use with in on-site installations. The tuning is accomplished by editing the on-target text files:
* The `/etc/profile.d/hekateros.sh` startup _shell_ script.
* The `/etc/hek_tuning.conf` XML document real-time tuning file.

# ROS Nodes
By factory default, four ROS nodes (the *_rosmaster_* is actually a set of nodes and services) are automatically started during Hekateros boot up.

# ![On-Target Nodes](https://github.com/roadnarrows-robotics/hekateros/wiki/images/ontgt_ros_nodes.png)

* rosmaster - The ROS Master provides registrations services for all ROS nodes, provides the Parameter Server, and system-wide logging services (*_rosout_*).
* hekateros_control - This ROS node provides the real-time central control for Hekateros.
* hek_teleop - The ROS Node that provides teleoperation services.
* xbox_360 - The ROS Node that provides interfaces to the Xbox360 controller family.

## Tuning
### File
`/etc/profile.d/hekateros.sh`

### ROS_MASTER_URI 
This environment variable determines where the ROS Master is located on the network, and if not local, the rosmaster is not started on-target.
#### Syntax
```
http://host[:port]

host := hostname | ip_addr
```
#### Rule
IF ROS_MASTER_URI is set AND
  `host` &#8800; `localhost` AND
  `host` &#8800; _hostname_ AND
  `host` &#8800; _inet_addr_
THEN
  Do not start the rosmaster on-target
ELSE
  Automatically start rosmaster

WHERE:
  _hostname_ is the network name of Hekateros
  _inet_addr_ is the assigned IP address of Hekateros
#### Default
Unset &#2261; `http://localhost:11311`

remote ros master
- mutliple ROS robots
- extensive logging cause real-time performance

remote teleop
- real-time performance

# Embedded Tuning
/usr/local/share/Hekateros/etc/hek_tune.conf for a template.

## Global Tuning

## Per Joint Tuning
