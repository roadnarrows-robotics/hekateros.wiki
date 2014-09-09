# &#9785; This Page Is Incomplete

# Overview
## Why Calibrate
The Hekateros actuators all have 4096 position absolute encoders giving 0.088&deg; resolution.  However, this position is at the motor, not at the **joint**, which is the critical measurment for all robots. All Hekateros' joints are gear reduced to encrease torque, slow movement, and increase accuracy and precision. Gear reduction gives rise to encoder ambiguity. For example, a joint gear ratio of 2:1 will have some or all of the encoder positions map to 2 different physical positions.  Therefore, calibration is required.

Because of the encoder ambiguity, once calibrated, the data cannot not be saved to non-volatile store (e.g. a YAML file) to be read back on power-up.

## Encoders vs. Odometers
The 360&deg; absolute encoder marks the position of an actuator. While in operation, the embedded Hekateros library keeps a software contructed odometer in sync with the encoder. Think of unrolling the encoder an infinite number of rolls onto an x-axis where negative values are clockwise rotations and positive values are counter-clockwise rotations. After calibration the odometers are reset so that zero aligns with 0&deg; joint position.

From an odometer position and resolution along with the known joint gear ratio, its simple math to determine joint angle.

TODO Insert Image Here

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

The _off-the-shelf_ version of the Hekateros Standard comes with three types of joints and calibration techniques:

Joint<br>Name | Joint<br>Type | Calibration<br>Technique | Description &amp; Notes
-----         | -----         | -----------              | -----------
base_rot | continuous | optical tdc | There are two optical limit switches placed at 0&deg; and 180&deg; to minimize rotation during calibaration.
shoulder | revolute | optical limit | Limits range of rotation.
elbow | revolute | optical limit | Limits range of rotation.
wrist_pitch | revolute | optical limit | Limits range of rotation.
wrist_rot | continuous | optical tdc | 0&deg; top-dead-center.
grip | reverse mimic | torque limit | The standard gripper.

## Special Wrist Joints
The wrist pitch and rotation joints are partially coupled mechanically. The requirement that Hekateros support continuous rotation of the wrist joint while supporting wrist pitch forced a design using beveled gears. The side effects are that wrist pitch effects wrist rotation, but not vice versa.

Software automatically "_decouples_" the wrist joints by counter-rotating the wrist rotation to offset wrist pitch movement.


# How Calibration Works
Hekateros can be calibrated starting at nearly all starting positions, but it is strongly advise to start near the Zero Point position as illustrated below.

TODO insert image here

The calibration sequence starts from the end effector and procedes down to the base. The workspace must remain unobstructed. 

Calibration holds along as the **_hekateros_control_** ROS node runs. Multi-week uptime has been observed.

## Hekateros Panel
From the **_hek_panel_** ROS node graphical user interface push the calibrate button ![calib](https://github.com/roadnarrows-robotics/hekateros/wiki/images/icons/icon_calib.png). Press Cancel Calibrate IMG or EStop at any time to abort calibration.

See the [hek_panel](https://github.com/roadnarrows-robotics/hekateros/wiki/hek_panel) page on the Hekateros github [wiki](https://github.com/roadnarrows-robotics/hekateros/wiki/) for more information.


## Calibration Sequence

### 1. Freeze
### 2. Gripper
### 3. Wrist Pitch
### 4. Wrist Rotation
### 5. Elbow
### 6. Shoulder
### 7. Base Rotation
### 8. Zero Point


# How-To Video
TODO 
