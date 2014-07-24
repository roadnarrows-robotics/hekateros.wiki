## Node Summary
* **Stack:** hekateros
* **Package:** hekateros_control
* **Node:** hekateros_control
* **Platforms:** Target
* **Maintainer status:** maintained
* **Maintainer:** RoadNarrows
* **Author:** Robin Knight
* **License:** MIT

## Overview
The core Hekateros ROS interface is provided by a single ROS node - **_hekateros_control_**. It is the Main Man. All things robotic flow from here.

#### Note
On target, the **_hekateros_control_** node is automatically started by _init_ with the `/etc/init.d/hek_control` script.

## Usage
To manually start the node on target:
```base
$ rosrun hekateros_control hek_teleop [--log=<level>] [--logfile=<file>]
```

## Description
The _hekateros_control_ node provides an extensive set of services, subscribed topics, and published state data that allow users to interact with Hekateros Manipulators via standard ROS mechanisms (e.g. `rosservice call [...]`, `rostopic pub [...]` and `rostopic echo [...]`). The hekateros ROS messaging, service and actionlib client libraries also allow users to write advanced applications in C++ and python.

Users are also provided with two default client applications: 
 * **hek_panel**  - a graphical control panel for controlling the arm 
 * **hek_teleop** - a user interface using the xbox360 gamepad controller 

### Starting the hekateros_control node
After following the instructions laid out in the [Installation Guide](https://github.com/roadnarrows-robotics/hekateros/wiki/ROS-Hekateros-Installation-Guide), starting the _hekateros_control_ node is a piece of cake! 

First start roscore in one terminal:
```bash
roscore
```

In a second terminal, start the _hekateros_control_ node
```bash
rosrun hekateros_control hekateros_control
```

This _rosrun_ command starts the _hekateros_control_ node, which performs several actions to establish a connection with the robot and initialize services, publishers or subscribers provided by the robot. A successful connection will look something like this:

```bash
daniel@sharetheroad:Desktop $ rosrun hekateros_control hekateros_control 
librnr: Diag1: log.c[106] Logging level set to 2
[ INFO] [1374017210.613025935]: Hekateros description loaded:
	 RoadNarrows Hekateros 5DOF long beta robotic manipulator with RoadNarrows Graboid 1DOF simple end effector
libhekateros: Diag1: hekRobot.cxx[267] Connected to Hekateros.
[ INFO] [1374017212.409179467]:  -- Robot connected!
[ INFO] [1374017212.417759128]:  -- Services registered!
[ INFO] [1374017212.419816929]:  -- Published topics registered!
[ INFO] [1374017212.420295864]:  -- Subscribed topics registered!
[ INFO] [1374017212.426452612]:  -- Action servers registered!
[ INFO] [1374017212.426479108]:  -- Ready to calibrate Hekateros
[ WARN] [1374017212.426494989]:  -- Please put Hekateros in a safe position before calibrating.
[ WARN] [1374017212.426508894]:  -- See user manual: "Calibrating Hekateros" for guidance.

```

The last three log messages prompt you to ready the arm for calibration. Before the arm will accept any other control commands, it must successfully complete the calibration sequence. To calibrate the arm, first place it in a position that will be free of collisions (straight up is a good position). Next, you may initiate the calibration sequence in one of three ways - 

**intiate calibration by making a service call**
```bash
rosservice call /hekateros_control/calibrate "{}"
```
This simple command initiates the calibration sequence, but it does not provide any feedback on the progress or state of the arm.

**initiate calibration via an action server client request**
```bash
rosrun hekateros_control calibrate_arm
```
This command runs a python application (i.e. calibrate_arm) from the heakteros_control package. The application makes a calibrate request to the hekateros calibrate action server (this action server is provided by the hekateros_control node), which initiates a mechanism that publishes calibration feedback on the /hekateros_control/calibrate_as/feedback topic. This allows users to monitor the calibration state of the arm while the action is completed.

**initiate calibration via the hekateros_panel GUI**
```bash
rosrun hekateros_control hekateros_panel
```
This launches the hekateros_panel GUI. At this point, the calibration sequence can be initiated by the click of a button! Behind the scenes, this initiates the same request to the calibrate action server. Feedback from the calibration sequence is displayed in the GUI, and after the sequence has finished, the GUI may be used to initiate other actions.

TODO DHP - add images of hekateros_panel

### Next Steps
Once the Hekateros arm has been calibrated, users may interact with any of the features provided by the hekateros_control node. The best way to learn about the available features is to use the `rosnode info [...]` command.
```bash
rosnode info /hekateros_control
```

If the hekateros_control node is running, this will list all of the services, subscriptions, and published data that are provided. At the time of this writing that is:

```bash
daniel@sharetheroad:Desktop $ rosnode info /hekateros_control 
--------------------------------------------------------------------------------
Node [/hekateros_control]
Publications: 
 * /hekateros_control/follow_joint_traj_as/feedback [control_msgs/FollowJointTrajectoryActionFeedback]
 * /hekateros_control/calibrate_as/result [hekateros_control/CalibrateActionResult]
 * /hekateros_control/robot_status_ex [hekateros_control/HekRobotStatusExtended]
 * /hekateros_control/follow_joint_traj_as/status [actionlib_msgs/GoalStatusArray]
 * /hekateros_control/calibrate_as/status [actionlib_msgs/GoalStatusArray]
 * /rosout [rosgraph_msgs/Log]
 * /hekateros_control/joint_states_ex [hekateros_control/HekJointStateExtended]
 * /hekateros_control/calibrate_as/feedback [hekateros_control/CalibrateActionFeedback]
 * /hekateros_control/robot_status [industrial_msgs/RobotStatus]
 * /hekateros_control/follow_joint_traj_as/result [control_msgs/FollowJointTrajectoryActionResult]
 * /hekateros_control/joint_states [sensor_msgs/JointState]

Subscriptions: 
 * /hekateros_control/calibrate_as/cancel [unknown type]
 * /hekateros_control/follow_joint_traj_as/cancel [unknown type]
 * /hekateros_control/follow_joint_traj_as/goal [unknown type]
 * /hekateros_control/joint_command [unknown type]
 * /hekateros_control/calibrate_as/goal [unknown type]

Services: 
 * /hekateros_control/release
 * /hekateros_control/freeze
 * /hekateros_control/estop
 * /hekateros_control/goto_balanced
 * /hekateros_control/open_gripper
 * /hekateros_control/goto_parked
 * /hekateros_control/close_gripper
 * /hekateros_control/is_desc_loaded
 * /hekateros_control/is_alarmed
 * /hekateros_control/get_product_info
 * /hekateros_control/goto_zero
 * /hekateros_control/set_robot_mode
 * /hekateros_control/calibrate
 * /hekateros_control/clear_alarms
 * /hekateros_control/get_loggers
 * /hekateros_control/is_calibrated
 * /hekateros_control/set_logger_level
```