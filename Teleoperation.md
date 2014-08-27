# &#9785; This Page Is Incomplete

***
# Overview
Teleoperation is the manual operation of a Hekateros at a distance. This is accomplished through a operator using a Human Interface Device (HID).

## Robot Operation Modes
ROS Industrial defines two operational modes of a robot manipulator. Hekateros adheres to this model of operation.
### Auto Mode
The robot can make autonomous moves via some controlling program(s).
### Manual Mode
The robot is under the direct control of a person or persons. Examples are teleoperation and training. Manual mode preempts auto mode.

## HIDs
The Microsoft&reg; Xbox360&reg; gamepad is currently the only HID supported. Future HIDs are planned to be supported as requested by users.
* Alternative gamepad manufacturers
* Keyboard and mouse
* 3D gesture capturing device

***
# Xbox360&reg; Gamepad
## LED Patterns
<table>
<tr>
  <td><img src="http://www.roadnarrows.com/distro/_res/images/hekateros/xboxleds_off.png" alt="leds_off" width="64" width="64" /></td>
  <td>Xbox360 in auto-sleep mode or no power (e.g. batteries dead).</td>
</tr>
<tr>
  <td><img src="http://www.roadnarrows.com/distro/_res/images/hekateros/xboxleds_on.gif" alt="leds_on" width="64" width="64" /></td>
  <td>Linked with USB dongle but no communication with <b><em>hek_teleop</em></b>.</td>
</tr>
<tr>
  <td><img src="http://www.roadnarrows.com/distro/_res/images/hekateros/xboxleds_pause.gif" alt="leds_pause" 
 width="64" width="64" /></td>
  <td>Paused or EStopped.</td>
</tr>
<tr>
  <td><img src="http://www.roadnarrows.com/distro/_res/images/hekateros/xboxleds_firstperson.gif" alt="leds_firstperson" width="64" width="64" /></td>
  <td>First Person Mode teleoperation.</td>
</tr>
<tr>
  <td><img src="http://www.roadnarrows.com/distro/_res/images/hekateros/xboxleds_joint_elbow.png" alt="leds_joint_elbow" width="64" width="64" /></td>
  <td>Joint Mode: Elbow Selected teleoperation.</td>
</tr>
<tr>
  <td><img src="http://www.roadnarrows.com/distro/_res/images/hekateros/xboxleds_joint_shoulder.png" alt="leds_joint_shoulder" width="64" width="64" /></td>
  <td>Joint Mode: Shoulder Selected teleoperation.</td>
</tr>
</table>

## First-Person Mode
![xbox360 fp mode](http://www.roadnarrows.com/distro/_res/images/hekateros/HekaterosControllerInFirstPersonMode.png)

## Individual Joint Mode
![xbox360 fp mode](http://www.roadnarrows.com/distro/_res/images/hekateros/HekaterosControllerInJointMode.png)

## Calibration Mode (future)
![goat](http://www.roadnarrows.com/distro/+spool/chevre.gif)