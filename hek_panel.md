## Node Summary
* **Meta Package:** hekateros
* **Package:** hekateros_control
* **Node:** hek_panel
* **Platforms:** Host
* **Maintainer status:** maintained
* **Maintainer:** RoadNarrows
* **Author:** Robin Knight
* **License:** MIT

## Overview
The **_hek_panel_** ROS node presents a graphical user interface to the user of the connected Hekateros. The user can:
* monitor the Hekateros status, state and health
* initiate Hekateros calibration
* quickly emergency stop the Hekateros
* perform canned movement trajectories
* safely freeze, park, and release the Hekateros
* clear alarms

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
<tr><td>Calibrate/Cancel</td><td>Initiate Hekateros calibration/Cancel calibration.</td></tr>
<tr><td>Park</td><td>Canned trajectory to move to the Hekateros parked position. The robot can be safely released from this position.</td></tr>
<tr><td>Balance</td><td>Canned trajectory to move to the balanced position.</td></tr>
<tr><td>Zero Point</td><td>Canned trajectory to move to the zero point. From here, recalibration can be safely performed.</td></tr>
<tr><td>Open Gripper</td><td>Canned trajectory to open the gripper.</td></tr>
<tr><td>Close Gripper</td><td>Canned trajectoy to close the gripper.</td></tr>
<tr><td>Specify Move</td><td>Open the Specify Move Dialog to specify a move.</td></tr>
</table>

### Right Buttons
<table>
<tr><td>EStop/Reset</td><td>Emergency stop the Hekaters/Reset EStop. <b>&#9888; Warning:</b> The Hekateros may fall when EStop is pushed.</td></tr>
<tr><td>Freeze</td><td>Freeze the arm at the current position. All motors remain driven.</td></tr>
<tr><td>Release</td><td>Release the arm. All motors cease to be driven. <b>&#9888; Warning:</b> The Hekateros may fall when Released is pushed.</td></tr>
<tr><td>Clear Alarms</td><td>Clear any servo alarms. Note: Alarms may reassert if the alarm condition persists.</td></tr>
<tr><td>Settings</td><td>Dialog to set user preferences.</td></tr>
<tr><td>About</td><td>Dialog to display Hekateros information.</td></tr>
<tr><td>Quit</td><td>Quit this hek_panel application.</td></tr>
</table>

## Screen Shots
### Hekateros Uncalibrated
A **_hek_panel_** screen shot of Hekateros uncalibrated.

![Uncalibrated](http://roadnarrows.com/distro/_res/images/hekateros/hek_panel_uncalibrated.png)

### Hekateros Calibrating
A **_hek_panel_** screen shot of Hekateros as it is being calibrated.

![Calibrating](http://roadnarrows.com/distro/_res/images/hekateros/hek_panel_calibrating.png)

### Hekateros Calibrated
A **_hek_panel_** screen shot after the Hekateros has been calibrated. The arm is ready for action.

![Calibrated](http://roadnarrows.com/distro/_res/images/hekateros/hek_panel_calibrated.png)

### About Dialog
The About Dialog provides information about the connected Hekateros.

![About Dlg](http://roadnarrows.com/distro/_res/images/hekateros/hek_panel_dlg_about.png)

### Settings Dialog
The Settings Dialog customizes user preferences. The settings are saved in:
```bash
~/.roadnarrows/hek_panel.xml
```
![Settings Dialog](http://roadnarrows.com/distro/_res/images/hekateros/hek_panel_dlg_settings.png)

### Specify Move Dialog
The Specify Move Dialog allows the user to specify a simple trajectory move for the Hekateros.

![Specify Move Dialog](http://roadnarrows.com/distro/_res/images/hekateros/hek_panel_dlg_specify_move.png)

### Manual Mode
The Hekateros has two modes of operation:
* Auto - The Hekateros is capable of moving autonomously without direct user control.
* Manual - The user has taken direct control of the Hekateros (e.g. teleoperating).
The screen shot shows the functions available after a user has taken manual control.

![Manual Mode](http://roadnarrows.com/distro/_res/images/hekateros/hek_panel_manual_mode.png)