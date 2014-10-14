# ![USB Console](https://github.com/roadnarrows-robotics/hekateros/wiki/images/tuning_fork.png) Overview
The Hekateros can be tuned for optimization of performance and for ease of use with in on-site installations. The tuning is accomplished by editing the on-target text files:
* The `/etc/profile.d/hekateros.sh` startup _shell_ script.
* The `/etc/hek_tuning.conf` real-time tuning XML document.

# ROS Nodes
By factory default, four ROS nodes (the **_rosmaster_** is actually a set of nodes and services) are automatically started during Hekateros boot up.

![On-Target Nodes](https://github.com/roadnarrows-robotics/hekateros/wiki/images/ontgt_ros_nodes.png)

* **_rosmaster_** - The ROS Master provides registrations services for all ROS nodes, is the Parameter Server, and starts system-wide logging services (**_rosout_**).
* **_hekateros_control_** - The Hekateros central ROS node that provides the real-time control of the Hekateros.
* **_hek_teleop_** - The ROS Node that provides teleoperation services.
* **_xbox_360_** - The ROS Node that provides interfaces to the Xbox360 controller family.

## Tuning
### File
`/etc/profile.d/hekateros.sh`

### ROS_MASTER_URI 
This environment variable determines where the ROS Master services are located on the network, and whether **_rosmaster_** should be automatically started on-target.
#### Syntax
```
ROS_MASTER_URI ::= http://host[:port]

host ::= domain_name | ip_addr
port ::= NUMBER
```
#### Rule
```
IF ROS_MASTER_URI is set AND
  host &#8800; localhost AND
  host &#8800; hostname AND
  host &#8800; inet_addr
THEN
  Do not start the rosmaster on-target
ELSE
  Automatically start rosmaster on-target

WHERE:
  hostname is the network name of the Hekateros
  inet_addr is the assigned IP address of Hekateros
```
#### Default
**ROS_MASTER_URI is unset &#8801; `http://localhost:11311`.

remote ros master
- mutliple ROS robots
- extensive logging cause real-time performance

remote teleop
- real-time performance

# Embedded Tuning
/usr/local/share/Hekateros/etc/hek_tune.conf for a template.

## Global Tuning

## Per Joint Tuning
