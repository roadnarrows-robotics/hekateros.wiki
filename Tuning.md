# ![USB Console](https://github.com/roadnarrows-robotics/hekateros/wiki/images/tuning_fork.png) Overview
The Hekateros can be tuned for optimization of performance and for ease of use within on-site installations. The tuning is accomplished by editing one or both on-target text files:
* The `/etc/profile.d/hekateros.sh` startup _shell_ script.
* The `/etc/hek_tuning.conf` real-time tuning XML document.

# Startup Tuning
By factory default, four ROS nodes (the **_rosmaster_** is actually a set of nodes and services) are automatically started during Hekateros boot up.

![On-Target Nodes](https://github.com/roadnarrows-robotics/hekateros/wiki/images/ontgt_ros_nodes.png)

* **_rosmaster_** - The ROS Master provides registrations services for all ROS nodes, is the Parameter Server, and starts system-wide logging services (**_rosout_**).
* **_hekateros_control_** - The Hekateros central ROS node that provides the real-time control of the Hekateros.
* **_hek_teleop_** - The ROS Node that provides teleoperation services.
* **_xbox_360_** - The ROS Node that provides interfaces to the Xbox360 controller family.

## Motivation
If the Hekateros is situated within a site with multiple, inter-communicating robots, then the **_rosmaster_** services are best started on a server that can handle the service load and provide network access to all ROS nodes.

Likewise, if extensive publish/subscribe services need registration, or the Parameter Server is heavily queried, or copious logging is required, a ROS node start up time can be serverely impacted and Hekateros real-time performance adversely effected.

In either of these cases, move the **_rosmaster_** to a host server external to the Hekateros.

## Edit File
`/etc/profile.d/hekateros.sh`

### ROS_MASTER_URI 
This environment variable determines where the ROS Master services are located on the network, and whether **_rosmaster_** should be automatically started on-target.
#### Syntax:
```
ROS_MASTER_URI ::= http://host[:port]

host ::= domain_name | ip_addr
port ::= NUMBER
```
#### Rule:
IF **ROS_MASTER_URI** is set AND<br.
&nbsp;  host &#8800; localhost AND<br.
&nbsp;  host &#8800; hostname AND<br.
&nbsp;  host &#8800; inet_addr<br.
THEN<br.
&nbsp;  Do not start the rosmaster on-target<br.
ELSE<br.
&nbsp;  Automatically start rosmaster on-target<br.
<br.
WHERE:<br.
&nbsp;  hostname is the network name of the Hekateros<br.
&nbsp;  inet_addr is the assigned IP address of Hekateros
#### Default:
**ROS_MASTER_URI** is unset &#8801; `http://localhost:11311`.

remote teleop
- real-time performance

# Embedded Real-Time Tuning
/usr/local/share/Hekateros/etc/hek_tune.conf for a template.

## Global Tuning

## Per Joint Tuning
