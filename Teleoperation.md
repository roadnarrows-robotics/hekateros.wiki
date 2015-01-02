# Overview
Teleoperation is the manual operation of a Hekateros at a distance. This is accomplished through a operator using a Human Interface Device (HID).

## Robot Operation Modes
ROS Industrial defines two operational modes of a robot manipulator. Hekateros adheres to this model of operation.
### Auto Robot Mode
The robot can make autonomous moves via some controlling program(s).
### Manual Robot Mode
The robot is under the direct control of a person or persons. Examples are teleoperation and training. Manual mode preempts auto mode.

## HIDs
The Microsoft&reg; Xbox360&reg; gamepad is currently the only HID supported. Future HIDs are planned to be supported as requested by users. Candidates are:
* Alternative gamepad manufacturers
* Keyboard and mouse
* 3D gesture capturing device

## Teleoperation Framework
### Pause
Press the mapped **Pause** button to pause teleoperation. The Hekateros will transition to the Auto Robot Mode. When teleoperations are paused, all HID buttons are disabled except the mapped **Start** button.

### Start/Resume
Press the mapped **Start** button on the HID to begin or resume teleoperations. The Hekateros will transition to the Manual Robot Mode. Movement buttons are live. Be aware.

**&#8658; Note:**
Calibration is required prior to full teleoperation control of the Hekateros.

### Control Modes
The HID has three teleoperation control modes. When transitioning from pause
to active control by pressing the mapped **Start** button, depending on the
arm's operation state, either:
* The First-Person Control Mode is initiated.
* The Calibration mode is initiated.
Pressing the mapped **Mode** button toggles through the supported calibrated
teleoperation modes.
Supported control modes:

Mode | Arm State | Enter Method | Description
---- | --------- | ------------ | -----------
First-Person Control | calibrated | **Mode** button | Teleop control from the perspective of the end-effector tool zero point.
Individual Joint Control | calibrated | **Mode** button | Teleop control of the individual joints.
Calibration Control | uncalibrated | auto-detect | Calibration, freeze, and release operations.

### ROS
Hekateros teleoperation is ROSified. That means that all processes involved in teleoperation are ROS nodes. The nodes are the HID-specific node, **_hek_teleop_**, and **_hekateros_control_**. Their connectivity are illustrated below:

![teleop nodes](https://github.com/roadnarrows-robotics/hekateros/wiki/images/teleopnodes_gen.png)

Being ROS nodes, the user has flexibility on where to teleop the Hekateros. The HID-specific and **_hek_teleop_** nodes may run on the Hekateros target or on a Hekateros configured host client. Only the **_hekateros_control_** is required to run on target. An operator may have a gamepad plugged into her Hekateros host computer and control a Hekateros from halfway around the world. The only requirement is end-to-end network availability.

### Plug-N-Play
On target, the HID-specific application is a daemon process that automatically transitions into the ROS node when the corresponding HID is discovered, usually on one of the Hekateros USB host ports. This feature allows for plug-n-play teleoperation.

***
# Xbox360&reg; Gamepad
Included with the Hekateros arm are:
* the gamepad wireless controller
* the gamepad USB dongle
* the USB Standard A to mini A/B adapter

When teleoperating directly from the Hekateros, the adapter and dongle should be plugged into the USB mini A/B port located at the base of the arm.

### Pairing
When the dongle is plugged in, press and briefly hold the sync button on the dongle and on the gamepad simultaneously. This procedure should only be necessary when the pairing has been lost. The gamepad and dongle should come from the factory already paired.

### Gamepad Auto-Sleep
After a fixed time of unuse, the gamepad will autonomously go into sleep mode. The LEDs will turn off. To bring the gamepad out of sleep, press and hold the center Master button.

### Required Framework Buttons
* **Pause** - Back button
* **Start/Resume** - Start button
* **Mode** - center Master button

## First-Person Control Mode
The First-Person Mode offers control from the perspective of the end-effector camera (similar to that of a first-person video game). The shoulder, elbow, and wrist pitch joints are coupled to a single joy stick motion. Changing the wrist pitch creates a new imaginary path in Shoulder-Elbow-Wrist plane to follow.

![xbox360 fp mode](https://github.com/roadnarrows-robotics/hekateros/wiki/images/HekaterosControllerInFirstPersonMode_1.3.png)

[Enlarge](https://github.com/roadnarrows-robotics/hekateros/wiki/images/HekaterosControllerInFirstPersonMode_1.3.png)

## Individual Joint Control Mode
The Individual Joint Mode provides finer control of the individual joints.

![xbox360 fp mode](https://github.com/roadnarrows-robotics/hekateros/wiki/images/HekaterosControllerInJointMode_1.3.png)

[Enlarge](https://github.com/roadnarrows-robotics/hekateros/wiki/images/HekaterosControllerInJointMode_1.3.png)

## Calibration Control Mode
The Calibration Mode is auto-detected. If Hekateros' operational state is
uncalibrated, then transitioning from **Pause** to the Manual Robot Mode by
pressing the **Start** button, the Calibration control mode is automatically
entered.
Likewise, during active teleoperation, if the arm becomes uncalibrated, an 
automatic transition to the Calibration Mode will occur.

![xbox360 calibration mode](https://github.com/roadnarrows-robotics/hekateros/wiki/images/HekaterosControllerInCalibrate_1.3.png)

[Enlarge](https://github.com/roadnarrows-robotics/hekateros/wiki/images/HekaterosControllerInCalibrate_1.3.png)

## Button Map Table
Gamepad<br>Button | Control<br>Mode | Mapped<br>Function | Description
------- | ------- | -------- | -----------
**Back** | all | Pause | Pause teleoperation; Buttons are disabled; Hekateros in Auto Robot mode.
**Master** | all | Control Mode Toggle | Toggle through the various teleoperation control modes.
**Start** | all | Start/Resume | Start or resume teleoperation; Buttons are enabled; Hekateros in Manual Robot mode.
**Left Trigger** | FP,J | Gripper Open | Open gripper; Stops at full open; Rumble feedback.
**Right Trigger** | FP,J | Gripper Close | Close gripper; Stops a full close or torque limit on grasped object; Rumble feedback.
**Left Bump** | FP,J | Wrist Rotation (-) | Rotate wrist in negative direction.
**Right Bump** | FP,J | Wrist Rotation (+) | Rotate wrist in positive direction.
**Left Joy Y** | FP | First Person | Move shoulder, elbow, and wrist pitch in first-person mode in +/- direction.
           | J | Selected Joint | Move selected joint in +/- direction.
**Left Joy X** | FP,J | Base Rotation | Rotate base in +/- direction.
**Left Joy Click** | FP,J | Fine Tune | Toggle between coarse and fine movement teleoperation.
**D-Up** | FP | unassigned | |
     | J | Next Joint | Select next joint to control. |
**D-Right** | FP,J | unassigned | |
**D-Left** | FP,J | unassigned | |
**D-Down** | FP | unassigned | |
       | J | Previous Joint | Select previous joint to control. |
**Y** | FP,J | Zero Point Position | Move to zero point canned position.
**Y** | C | Calibration | Start calibration sequence.
**B** | aLL | EStop | Emergency stop arm; Requires double click.
**X** | FP,J | Parked Position | Move to parked canned position.
**X** | C | Release | Release the arm. All motors become undriven.
**A** | FP,J | Balanced Position | Move to balanced canned position.
**A** | C | Freeze | Freeze the arm at the current location.
**Right Joy Y** | FP,J | Wrist Pitch | Move wrist pitch in +/- direction.
**Right Joy X** | FP,J | unassigned | 
**Right Joy Click** | FP,J | Fine Tune | Toggle between coarse and fine movement teleoperation.

**&#8658; Note:**
 Modes are: all = all modes, FP = First-Person, J = Individual Joint, C = Calibration

## LED Patterns
<table>
<tr>
  <td><img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/xboxleds_off.png" alt="leds_off" width="64" width="64" /></td>
  <td>Xbox360 in auto-sleep mode or no power (e.g. batteries dead).</td>
</tr>
<tr>
  <td><img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/xboxleds_on.gif" alt="leds_on" width="64" width="64" /></td>
  <td>Linked with USB dongle but no communication with <b><em>hek_teleop</em></b>.</td>
</tr>
<tr>
  <td><img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/xboxleds_pause.gif" alt="leds_pause" 
 width="64" width="64" /></td>
  <td>Paused or EStopped.</td>
</tr>
<tr>
  <td><img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/xboxleds_firstperson.gif" alt="leds_firstperson" width="64" width="64" /></td>
  <td>First-Person Control Mode.</td>
</tr>
<tr>
  <td><img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/xboxleds_joint_elbow.png" alt="leds_joint_elbow" width="64" width="64" /></td>
  <td>Individual Joint Control Mode: Elbow selected.</td>
</tr>
<tr>
  <td><img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/xboxleds_joint_shoulder.png" alt="leds_joint_shoulder" width="64" width="64" /></td>
  <td>Individual Joint Control Mode: Shoulder selected.</td>
</tr>
<tr>
  <td><img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/xboxleds_calibrate.png" alt="leds_joint_calibrate" width="64" width="64" /></td>
  <td>Calibration Control Mode.</td>
</tr>
</table>

## ROS
![xbox teleop nodes](https://github.com/roadnarrows-robotics/hekateros/wiki/images/teleopnodes_xbox360.png)

## Examples
### Host Controlled Teleoperation
The embedded target Hekateros processor is heavily loaded controlling the real-time physical components of the arm. When teleoperating Hekateros with the Xbox360 directly plugged into the arm, additional processing loads are added. Some movements may becomed jerky as the control loops become longer. 

An alternative (the one I prefer), is to teleoperate the arm via a Hekateros configured host computer.

### &#9654; 1. Unplug the Xbox360 dongle from the Hekateros.
### &#9654; 2. Log into the Hekateros (ssh or console).
### &#9654; 3. Kill the teleop services.
```base
robot@hekateros$ sudo service hek_teleop stop
robot@hekateros$ sudo service hek_xbox stop
```
### &#9654; 4. Plug the Xbox360 dongle into your host computer.
### &#9654; 5. Open two terminal windows on your host.
First window:
```bash
user@host:~$ export ROS_MASTER_URI=http://hekateros:11311
user@host:~$ rosrun hid xbox_360
```
Second window:
```bash
user@host:~$ export ROS_MASTER_URI=http://hekateros:11311
user@host:~$ rosrun hekateros_control hek_teleop
```
### &#9654; 6. Have fun!

