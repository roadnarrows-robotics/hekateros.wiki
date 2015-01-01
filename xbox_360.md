## Node Summary
  Datum                 |  Value
  :-----                |  :-----
**Meta Package:**       | peripherals
**Package:**            | hid
**Node:**               | xbox_360
**Platforms:**          | target, host
**Maintainer Status:**  | maintained
**Maintainer:**         | RoadNarrows
**Author:**             | Robin Knight
**License:**            | MIT

## Overview
The **_xbox_360_** ROS node provides ROS interfaces to Xbox360 game controllers.

See [**Teleoperation**](https://github.com/roadnarrows-robotics/) for teleoperation specifics.

**&#8658; Note:**
On target, the **_xbox_360_** node is automatically started by _init_ with the `/etc/init.d/hek_xbox` script.

## Usage
Assuming the Hekateros has the default network hostname of _hekateros_, to manually start the node on a host:
```base
$ export ROS_MASTER_URI=http://hekateros:11311
$ rosrun hid xbox_360 [--daemon] [--log=<level>] [--logfile=<file>]
```

## Description
The **_xbox_360_** node interfaces with the Mircorsof&reg; Xbox360&reg; game controllers to provided ROS interfaces. Both the wired and wireless versions of the Xbox360 are supported.

When evoked with the `--daemon` option, the **_xbox_360_** node becomes a hybrid of a traditional daemon process and a ROS node. As a daemon, **_xbox_360_** uses the _inotify_ mechanism to watch for the (hot plug-in) connection and disconnection of an Xbox360 game controller. When a controller is connected, **_xbox_360_** transitions to a ROS node. When disconnected, it transitions back to a daemon process and resumes watching.

## Options
<table>
<tr><td>--daemon</td><td>Start the node as a daemon process.</td></tr>
<tr><td>--log=<em>level</em></td><td>Set RoadNarrows logging level. One of: off error diag1 diag2 diag3. <b>TODO:</b> integrate with ROS logging.</td></tr>
<tr><td>--logfile=<em>file</em></td><td>Log RoadNarrows logging to file. <b>TODO:</b> integrate with ROS logging.</td></tr>
<tr><td>--help</td><td>Print help.</td></tr>
</table>
