The core Hekateros ROS interface is provided by a single ROS node - **hekateros_control**. 

The hekateros_control node provides an extensive set of services, subscribed topics, and published state data that allow users to interact with Hekateros Manipulators via standard ROS mechanisms (e.g. `rosservice call [...]`, `rostopic pub [...]` and `rostopic echo [...]`). The ROS messaging interface also allows users to write advanced applications in C++ and python.

Users are also provided with a graphical control panel for controlling the arm - **hekateros_panel**. This GUI allows users access to all basic functionality, and state data.

### Starting the hekateros_control node
After following the instructions laid out in the [Installation Guide](https://github.com/roadnarrows-robotics/hekateros/wiki/ROS-Hekateros-Installation-Guide), starting the hekateros_control node is a piece of cake! 

First start roscore in one terminal:
```bash
roscore
```

In a second terminal, start the hekateros_control node
```bash
rosrun hekateros_control hekateros_control
```

This _rosrun_ command starts the hekateros_control node, which performs several actions to establish a connection with the robot and initialize services, publishers or subscribers provided by the robot. A successful connection will look something like this:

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
