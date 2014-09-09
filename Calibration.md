# &#9785; This Page Is Incomplete

# Overview
## Why Calibrate
The Hekateros actuators all have 4096 position absolute encoders giving 0.088&deg; resolution.
However, this position is at the motor, not at the **joint**, which is the critical measurment for
all robots. All Hekateros' joints are gear reduced to encrease torque, slow movement, and increase
accuracy and precision. Gear reductions gives rise to encoder ambiguity. For example, a joint gear
ratio of 2:1 will have some or all of the encoder positions map to 2 different physical position.
Therefore, calibration is required.

## Joint Types
The _off-the-shelf_ version of the Hekateros comes with three types of joints and calibration techniques:

Joint<br>Name | Joint<br>Type | Calibration<br>Technique | Description &amp; Notes
-----         | -----         | -----------              | -----------
base_rot | continuous | Optical Limit Switches (2) | The base joint has continuous rotation. There
are two optical limit switches placed 180&deg; apart to minimize rotation during calibaration


# How Calibraion Works
## Odometers vs. Encoders



