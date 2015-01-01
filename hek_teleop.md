## Node Summary
  Datum                 |  Value
  :-----                |  :-----
**Meta Package:**       | hekateros
**Package:**            | hekateros_control
**Node:**               | hek_teleop
**Platforms:**          | target, host
**Maintainer Status:**  | maintained
**Maintainer:**         | RoadNarrows
**Author:**             | Robin Knight
**License:**            | MIT

## Overview
The **_hek_teleop_** ROS node provides teleoperation of the Hekateros. The node sits between the Human Interface Device (HID) node and the **_hekateros_control_** node. It translates HID actions into Hekateros movements and operations. 

See [**Teleoperation**](https://github.com/roadnarrows-robotics/hekateros/wiki/Teleoperation) for teleoperation specifics.

**&#8658; Note:**
On target, the **_hek_teleop_** node is automatically started by _init_ with the `/etc/init.d/hek_teleop` script.

## Usage
Assuming the Hekateros has the default network hostname of _hekateros_, to manually start the node on a host:
```base
$ export ROS_MASTER_URI=http://hekateros:11311
$ rosrun hekateros_control hek_teleop [--log=<level>] [--logfile=<file>]
```

## Description
The **_hek_teleop_** node subscribes to **_hekateros_control_** status and state published data to keep a coherent state of the robot. It also subscribes to the status and state of the HID node. Between these two sets of data, the appropriate user requests are translated into Hekateros actions and user feedback.

Depending on HID capabilities, **_hek_teleop_** supports:
* haptic feedback related to motor torque
* various HID LED patterns

## Options
<table>
<tr><td>--log=<em>level</em></td><td>Set RoadNarrows logging level. One of: off error diag1 diag2 diag3. <b>TODO:</b> integrate with ROS logging.</td></tr>
<tr><td>--logfile=<em>file</em></td><td>Log RoadNarrows logging to file. <b>TODO:</b> integrate with ROS logging.</td></tr>
<tr><td>--help</td><td>Print help.</td></tr>
</table>

