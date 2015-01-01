## Node Summary
  Datum                 |  Value
  :-----                |  :-----
**Meta Package:**       | hekateros
**Package:**            | hekateros_control
**Node:**               | hek_panel
**Platforms:**          | host
**Maintainer Status:**  | maintained
**Maintainer:**         | RoadNarrows
**Author:**             | Robin Knight
**License:**            | MIT

## Overview
The **_hek_panel_** ROS node presents a graphical user interface to the user of the connected Hekateros. The user can:
* monitor the Hekateros status, state and health
* initiate Hekateros calibration
* quickly emergency stop the Hekateros
* perform canned movement trajectories
* safely freeze, park, and release the Hekateros
* clear alarms

The **_hek_panel_** is divided into 6 frames (from top to bottom): Title frame, Left and Right Button trays, Robot Status, Joint State, and Message Status Bar.

**&#8658; Note:**
The **_hek_panel_** node should only be started on a client host.

## Usage
Assuming the Hekateros has the default network hostname of _hekateros_, to manually start:
```base
$ export ROS_MASTER_URI=http://hekateros:11311
$ rosrun hekateros_control hek_panel
```

## Description
### Robot Status
The Hekateros Robot Status is an extension of the ROS Industrial Robot Status.
<table>
<tr><td>Mode:</td><td>Auto or Manual</td></tr>
<tr><td>State:</td><td>Uncalibrated, Calibrating, or Calibrated</td></tr>
<tr><td>Motors</td><td>The motors are [not] being driven.</td></tr>
<tr><td>Moving</td><td>The Hekateros is [not] moving.</td></tr>
<tr><td>Alarms</td><td>The Hekateros is [not] alarmed. The LED icon matches the state of the Hekateros red Alarm LED.</td></tr>
<tr><td>EStop</td><td>The Hekateros has [not] been emergency stopped.</td></tr>
</table>

### Joint State
The Hekateros Joint State is an extension of the ROS Industrial Joint State.
<table>
<tr><td>Joint</td><td>The joint name.</td></tr>
<tr><td>Servo Id</td><td>The Dynamixel servo id.</td></tr>
<tr><td>State</td><td>uncalibrated, calibrating, or calibrated</td></tr>
<tr><td>Position</td><td>Joint position in degrees.</td></tr>
<tr><td>Odometer</td><td>Servo odometer ticks.</td></tr>
<tr><td>Encoder</td><td>Servo encoder ticks.</td></tr>
<tr><td>Velocity</td><td>Joint velocity in percent of maximum.</td></tr>
<tr><td>Speed</td><td>Raw servo speed [-1023, 1023]</td></tr>
<tr><td>Effort</td><td>Raw effort [-1023, 1023]. Effort roughly approximates motor torque.</td></tr>
<tr><td>Temp</td><td>Servo temperature in Celsius.</td></tr>
<tr><td>Voltage</td><td>Servo input voltage.</td></tr>
<tr><td>Alarms</td><td>Servo alarms: ok (no alarms), V (voltage out-of-range), T (temperature out-of-range), pos (position out-of-range), load (torque out-of-range).</td></tr>
</table>

### Left Buttons
<table>
<tr>
 <td><img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/icons/icon_calib.png" alt="calib" /></td>
 <td>Calibrate</td><td>Initiate Hekateros calibration.<br>
     <b>&#9888; Warning:</b>  The arm should be placed near the zero point and the workspace cleared of obstructions.</td>
</tr>
<tr>
 <td><img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/icons/icon_calib_cancel.png" alt="cancel calib" /></td>
 <td>Cancel Calibrate</td><td>Cancel in-progress calibration.<br>
   <b>&#8658; Note:</b> The arm must be calibrated before operation. Calibration will have to be restarted to use the arm.</td>
</tr>
<tr>
 <td><img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/icons/icon_hek_park.png" alt="park" /></td>
 <td>Park</td><td>Canned trajectory to move to the Hekateros parked position. The robot can be safely released from this position.</td>
</tr>
<tr>
 <td><img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/icons/icon_hek_balance.png" alt="balance" /></td>
 <td>Balance</td><td>Canned trajectory to move to the balanced position. Ideal position to begin teleoperation or when mounted on a mobile platform. 
</td>
</tr>
<tr>
 <td><img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/icons/icon_hek_zeropt.png" alt="zeropt" /></td>
 <td>Zero Point</td>
 <td>Canned trajectory to move to the zero point. The zero point is where all joints are at zero degrees (except the gripper).<br> 
<b>&#8658; Note:</b> This is the recommended position when initiating the calibration action.
</td>
</tr>
<tr>
 <td><img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/icons/icon_gripper_open.png" alt="gripper open" /></td>
 <td>Open Gripper</td><td>Canned trajectory to open the gripper to its maximum position.</td>
</tr>
<tr>
 <td><img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/icons/icon_gripper_close.png" alt="gripper close" /></td>
 <td>Close Gripper</td><td>Canned trajectoy to close the gripper to its minimum closed position or until torque limit is reached (e.g. when grasping an object).
.</td>
</tr>
<tr>
 <td><img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/icons/icon_hek_in_motion.png" alt="specify move" /></td>
 <td>Specify Move</td><td>Open the Specify Move Dialog to specify a move.</td>
</tr>
</table>

### Right Buttons
<table>
<tr>
 <td><img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/icons/icon_estop.png" alt="estop" /></td>
 <td>EStop</td>
 <td>Emergency stop the Hekateros. All motors will become undriven.<br>
<b>&#9888; Warning:</b> The Hekateros may fall when EStop is pushed.</td>
</tr>
<tr>
 <td><img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/icons/icon_estop_reset.png" alt="reset estop" /></td>
 <td>Reset EStop</td>
 <td>Reset the Emergency Stop state. Motors remain undriven. Alarms are cleared.</td>
</tr>
<tr>
 <td><img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/icons/icon_pause.png" alt="freeze" /></td>
 <td>Freeze</td><td>Freeze the arm at the current position. All motors remain driven.</td>
</tr>
<tr>
 <td><img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/icons/icon_stop.png" alt="release" /></td>
 <td>Release</td>
 <td>Release the arm. All motors cease to be driven. Useful for manually positioning or training the arm.<br>
<b>&#9888; Warning:</b> The Hekateros may fall when Released is pushed.</td>
</tr>
<tr>
 <td><img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/icons/icon_alarm.png" alt="clear alarms" /></td>
 <td>Clear Alarms</td><td>Clear any servo alarms.<br>
 <b>&#8658; Note:</b> Only over-loading conditions may be cleared. Temperature and voltage cannot be cleared by this action (the arm must be powered off).<br>
 <b>&#8658; Note:</b> Alarms may reassert if the alarm condition persists.</td>
</tr>
<tr>
 <td><img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/icons/icon_settings.png" alt="settings" /></td>
 <td>Settings</td><td>Dialog to view and set user preferences. Settings are saved in $HOME/.roadnarrows/hek_panel.xml.
</td>
</tr>
<tr>
 <td><img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/icons/icon_info.png" alt="about" /></td>
 <td>About</td><td>Dialog to display Hekateros information.</td>
</tr>
<tr>
 <td><img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/icons/icon_exit.png" alt="quit" /></td>
 <td>Quit</td><td>Quit this <b><em>hek_panel</em></b> application.</td>
</tr>
</table>

## Screen Shots
### Hekateros Uncalibrated
A **_hek_panel_** screen shot of Hekateros uncalibrated.

![Uncalibrated](https://github.com/roadnarrows-robotics/hekateros/wiki/images/hek_panel_uncalibrated.png)

[Enlarge](https://github.com/roadnarrows-robotics/hekateros/wiki/images/hek_panel_uncalibrated.png)

### Hekateros Calibrating
A **_hek_panel_** screen shot of Hekateros as it is being calibrated.

![Calibrating](https://github.com/roadnarrows-robotics/hekateros/wiki/images/hek_panel_calibrating.png)

[Enlarge](https://github.com/roadnarrows-robotics/hekateros/wiki/images/hek_panel_calibrating.png)

### Hekateros Calibrated
A **_hek_panel_** screen shot after the Hekateros has been calibrated. The arm is ready for action.

![Calibrated](https://github.com/roadnarrows-robotics/hekateros/wiki/images/hek_panel_calibrated.png)

[Enlarge](https://github.com/roadnarrows-robotics/hekateros/wiki/images/hek_panel_calibrated.png)

### About Dialog
The About Dialog provides information about the connected Hekateros.

![About Dlg](https://github.com/roadnarrows-robotics/hekateros/wiki/images/hek_panel_dlg_about.png)

### Settings Dialog
The Settings Dialog customizes user preferences. The settings are saved in:
```bash
~/.roadnarrows/hek_panel.xml
```
![Settings Dialog](https://github.com/roadnarrows-robotics/hekateros/wiki/images/hek_panel_dlg_settings.png)

### Specify Move Dialog
The Specify Move Dialog allows the user to specify a simple trajectory move for the Hekateros.

![Specify Move Dialog](https://github.com/roadnarrows-robotics/hekateros/wiki/images/hek_panel_dlg_specify_move.png)

### Manual Mode
The Hekateros has two modes of operation:
* Auto - The Hekateros is capable of moving autonomously without direct user control.
* Manual - The user has taken direct control of the Hekateros (e.g. teleoperating).
The screen shot shows the functions available after a user has taken manual control.

![Manual Mode](https://github.com/roadnarrows-robotics/hekateros/wiki/images/hek_panel_manual_mode.png)

[Enlarge](https://github.com/roadnarrows-robotics/hekateros/wiki/images/hek_panel_manual_mode.png)
