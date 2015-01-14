# Overview
## Why Calibrate
The Hekateros actuators all have 4096 position absolute encoders giving 0.088&deg; resolution.  However, this position is at the motor, not at the **joint**, which is the critical measurment for all robots. All Hekateros' joints are gear reduced to encrease torque, slow movement, and increase accuracy and precision. Gear reduction gives rise to encoder ambiguity. For example, a joint gear ratio of 2:1 will have some or all of the encoder positions map to 2 different physical positions.  Therefore, calibration is required.

Because of the encoder ambiguity, once calibrated, the data cannot not be saved to non-volatile store (e.g. a YAML file) to be read back on power-up. There is no way to determine how the arm was positioned during the power off state.

## Encoders vs. Odometers
The 360&deg; absolute encoder marks the position of an actuator. While in operation, the embedded Hekateros library keeps a software contructed odometer in sync with the encoder. Think of unrolling the encoder an infinite number of rolls onto an x-axis where negative values are clockwise rotations and positive values are counter-clockwise rotations. After calibration the odometers are reset so that zero aligns with 0&deg; joint position.

From an odometer position and resolution along with the known joint gear ratio, its simple math to determine joint angle.

### Example
![odometer normal](https://github.com/roadnarrows-robotics/hekateros/wiki/images/odometer_normal.png)
The above diagram illustrates the relationship between the servo encoder, the
software odometer,and the physical joint position. In the example:
* **Z** is the encoder postition that aligns with the odometer zero value. If calibrated, the zero odometer value is also the joint 0&deg; position.
* **D** is either `normal` or `reverse`. It specifies whether the odometer reverses the sense of rotation from that of the encoder. It's needed if a servo is mounted in a location such that clockwise negative rotation maps to positive joint rotation.
* **M** is the external joint gear ratio. For a `2.0` ratio, two complete rotations of the servo translates to one complete rotation of the joint.

## Optical Limit Switches
The Hekateros optical limit switches are optoelectronic devices that have an infrared LED emitter on one side of an air gap and a photodetector facing the emitter on the opposite side. When the photodetector senses the infrared beam, an output signal is pulled up to reference voltage (logical 1) and pulled down to ground (logical 0) when occluded. Occlusion bands are built into the Hekateros to mark joint limits or joint top-dead-center locations.

## Joint Types
Joint Type | Description
---------- | -----------
revolute | Limited rotation joint. Examples are roughly your knee and that door that hit you on the way out.
continuous | Unlimited rotation joint. An example is your car's wheels spinning crazy as you attempt the death defying jump.
reverse mimic | One joint with 2+ links that move in the opposite direction. Common examples are pliers and scissors.

## Calibration Techniques
Three software techniques are used to calibrate the Hekateros:

Calibration<br>Technique | Description
-----------              | -----------
optical limit | The occlusion band marks the limits of the joint.
optical tdc | The occlusion band marks know positions such as 0&deg; top-dead-center
torque limit | Motor torque is used to find the joint physical limits.

## Hekateros
The _off-the-shelf_ version of the Hekateros Standard comes with three types of joints and calibration techniques:

Joint<br>Name | Joint<br>Type | Calibration<br>Technique | Description &amp; Notes
-----         | -----         | -----------              | -----------
base_rot<sup>&#8224;</sup> | continuous | optical tdc | There are two optical limit switches placed at 0&deg; and 180&deg; to minimize rotation during calibaration.
shoulder | revolute | optical limit | Limits range of rotation.
elbow | revolute | optical limit | Limits range of rotation.
wrist_pitch | revolute | optical limit | Limits range of rotation.
wrist_rot | continuous | optical tdc | 0&deg; top-dead-center.
grip | reverse mimic | torque limit | The standard gripper.

### Special Wrist Joints
The wrist pitch and rotation joints are partially coupled mechanically. The requirement that Hekateros support continuous rotation of the wrist joint while supporting wrist pitch pushed the Hekateros design of using shared beveled gears at the wrist. The results are that wrist pitch effects wrist rotation, but not vice versa.

Software automatically "_decouples_" the wrist joints by counter-rotating the wrist rotation to offset wrist pitch movement.


# How to Calibrate
<table>
<tr>
  <td width="100px" height="300px">
    <img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/HekaterosPosZeroPtSmall.png" alt="zero pt" />
  </td>
  <td>Hekateros can be calibrated starting at nearly any position, but it is strongly advise to start near the Zero Point position as illustrated to the left. If the arm is frozen at a non-optimal position, release the arm and reposition.
<br><br>
<b>&#9888; Warning:</b> Make sure you are in position to catch the arm after release.
<br><br>
The calibration sequence starts from the end effector and procedes down to the base. The workspace must remain unobstructed. 
<br><br>
Calibration holds along as the <b><em>hekateros_control</em></b> ROS node runs. Multi-week uptime has been observed.
</td></tr>
</table>

## Methods
There are three way to initiate calibration:
* The _**calibrate**_ ROS script. (See [calibrate](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-ROS#calibrate).)
* Through the teleoperation input device. (See [teleoperation](https://github.com/roadnarrows-robotics/hekateros/wiki/Teleoperation).)
* By the _**hek_panel**_ ROS GUI. (See [hek_panel](https://github.com/roadnarrows-robotics/hekateros/wiki/hek_panel).)

## Hekateros Panel
From the graphical user interface presented by the **_hek_panel_** ROS node:

![calib](https://github.com/roadnarrows-robotics/hekateros/wiki/images/icons/icon_calib.png) Click the calibrate button to begin the calibration sequence.

![calib_cancel](https://github.com/roadnarrows-robotics/hekateros/wiki/images/icons/icon_calib_cancel.png) Click the cancel button to safely stop calibration.

![estop](https://github.com/roadnarrows-robotics/hekateros/wiki/images/icons/icon_estop.png) Click the EStop button abort calibration. 

When successfully completed, the **_hek_panel_** should display something like the following:

![hek_panel_calib](https://github.com/roadnarrows-robotics/hekateros/wiki/images/hek_panel_calibrated.png).

See the [hek_panel](https://github.com/roadnarrows-robotics/hekateros/wiki/hek_panel) page on the Hekateros github [wiki](https://github.com/roadnarrows-robotics/hekateros/wiki/) for more information.


## Calibration Sequence
The automatic calibration sequence is described in the following subsections. The calibration can be initiated by a client application through either a ROS service or a ROS action server procedure executed by **_hekateros_control_**.

**&#8658; Note:**
If the arm was already calibrated, initiating calibration forces the arm into the _Uncalibrated_ state prior to recalibration.

### 1. Freeze
The arm is frozen at the current position. All motors are driven. This action prevents the arm from falling.

### 2. Gripper
The gripper calibration use torque limits to determine the fully closed and open positions. Once calibrated, the gripper is position near the 2&deg; position.

### 3. Wrist Pitch
Wrist pitch is calibrated before the wrist rotation since rotation is coupled to pitch. The calibration uses optical limits to determine the minimum and maximum joint range. Once calibrated, the wrist is pitched to the calibrated 0&deg; position.

### 4. Wrist Rotation
Wrist rotation is calibrated after the wrist pitch since rotation is coupled to pitch. The calibration finds the optical 0&deg; top-dead-center position. Once calibrated, the wrist is rotated to the calibrated 0&deg; position.

### 5. Elbow
The elbow calibration uses optical limits to determine the minimum and maximum joint range. Once calibrated, the elbow is pitched to the calibrated 0&deg; position.

### 6. Shoulder
The shoulder calibration uses optical limits to determine the minimum and maximum joint range. Since the shoulder has a very large moment, the calibrated elbow joint moves in sync with the shoulder to reduce inertia and to reduce calibration workspace requirements. Once calibrated, the shoulder is pitched to the calibrated 0&deg; position.

### 7. Base Rotation
The base rotation<sup>&#8224;</sup> calibration finds either the optical 0&deg; or 180&deg; top-dead-center position . Once calibrated, the base is rotated to the calibrated 0&deg; position.

### 8. Zero Point
Once all joints are successfully calibrated, Hekateros will move to the pre-defined Zero Point position. It should already be at this position. However calibration may have cause some joints to move slightly.

# How-To Video
[![Calibrate Video](http://roadnarrows.com/distro/_res/video/hekateros/Calibrate.jpg)](http://youtu.be/QUIihceufag)

QUIihceufag
<a href="http://www.youtube.com/watch?feature=player_embedded&v=QUIihceufag" target="_blank"><img src="http://img.youtube.com/vi/QUIihceufag/0.jpg" 
alt="Hekateros Calibration Video" width="240" height="180" border="10" /></a>
&#9135;&#9135;&#9135;&#9135;&#9135;

&#8224; Applicable only for 5DOF versions.
