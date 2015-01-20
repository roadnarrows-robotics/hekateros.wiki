# ![Tuning](https://github.com/roadnarrows-robotics/hekateros/wiki/images/tuning_fork.png) Overview
The Hekateros can be tuned for optimization of performance and for ease of use within on-site installations. The tuning is accomplished by editing one or both on-target text files:
* `/etc/profile.d/hekateros.sh` startup _shell_ script.
* `/etc/hek_tune.conf` real-time tuning XML document.

## Contents
* [Startup Tuning](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#-startup-tuning)
 * [ROS_MASTER_URI](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#ros_master_uri)
 * [HEK_REMOTE_TELEOP](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#hek_remote_teleop)
* [Real-Time Tuning](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#-real-time-tuning)
 * [&lt;global&gt;](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#global-tuning)
  * [&lt;kinematic_hz&gt;](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#kinematic_hz)
  * [&lt;clear_torque_offset&gt;](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#clear_torque_offset)
  * [&lt;velocity_derate&gt;](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#velocity_derate)
  * [&lt;trajectory&gt;](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#trajectory)
   * [&lt;norm&gt;](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#norm)
   * [&lt;epsilon&gt;](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#epsilon)
 * [&lt;joint&gt;](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#per-joint-tuning)
  * [&lt;position_tolerance&gt;](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#position_tolerance)
  * [&lt;velocity_tolerance&gt;](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#velocity_tolerance)
  * [&lt;over_torque_threshold&gt;](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#over_torque_threshold)
  * [&lt;pid&gt;](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#pid)
   * [&lt;Kp&gt;](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#Kp)
   * [&lt;Ki&gt;](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#Ki)
   * [&lt;Kd&gt;](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#Kd)
   * [&lt;max_delta_v&gt;](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#max_delta_v)

# &#10687; Startup Tuning
By factory default, **_roscore_** and three Hekateros specific ROS nodes are automatically started during Hekateros boot up.

![On-Target ROS](https://github.com/roadnarrows-robotics/hekateros/wiki/images/on_tgt_ros.png)

* **_roscore_** - The ROS prerequisite core includes the ROS Master which provides registrations services for all ROS nodes and the Parameter Server, and the ROS node **_rosout_** that provides system-wide logging services.
* **_hekateros_control_** - The Hekateros central ROS node that provides the real-time control of the Hekateros.
* **_hek_teleop_** - The ROS Node that provides teleoperation services.
* **_xbox_360_** - The ROS Node that provides interfaces to the Xbox360 controller family.

[top](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#-overview)

## Relevant File
`/etc/profile.d/hekateros.sh`

### ROS_MASTER_URI 
This environment variable determines where the ROS core services are located on the network, and whether **_roscore_** should be automatically started on-target.

![On-Target No roscore](https://github.com/roadnarrows-robotics/hekateros/wiki/images/on_tgt_ros_no_roscore.png)

#### Motivation
If the Hekateros is situated within a site with multiple, inter-communicating robots, then the **_roscore_** services are best started on a server that can handle the service load and provide network access to all ROS nodes.

Likewise, if extensive publish/subscribe services need registration, or the Parameter Server is heavily queried, or copious logging is required, ROS node start up times can be serverely impacted and the Hekateros real-time performance adversely effected.

In either of these cases, move the **_roscore_** to a host server external to the Hekateros.

#### Syntax:
```
export ROS_MASTER_URI=uri

uri  ::= http://host[:port]
host ::= domain_name | ip_addr
port ::= NUMBER
```
#### Rule:
IF **ROS_MASTER_URI** is set AND<br>
&nbsp;  host &#8800; localhost AND<br>
&nbsp;  host &#8800; _hostname_ AND<br>
&nbsp;  host &#8800; _inet_addr_<br>
THEN<br>
&nbsp;  Do not automatically start **_roscore_** on-target.<br>
ELSE<br>
&nbsp;  Automatically start **_roscore_** on-target.<br>
<br>
WHERE:<br>
&nbsp;  _hostname_ is the network name of the Hekateros.<br>
&nbsp;  _inet_addr_ is the assigned IP address of Hekateros.
#### Default:
**ROS_MASTER_URI** is unset &#8801; `ROS_MASTER_URI=http://localhost:11311`.

[top](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#-overview)

### HEK_REMOTE_TELEOP 
This environment variable determines whether to automatically start the teleoperation related ROS nodes on target during boot up.

![On-Target No teleop](https://github.com/roadnarrows-robotics/hekateros/wiki/images/on_tgt_ros_no_teleop.png)

#### Motivation
The USB host port on the embedded Linux processor is the dedicated communication channel between all of the joint actuators, the health monitoring subprocessor, and the end effector camera. When an Xbox360 controller is plugged directly into a USB port on the Hekateros, additional USB communication and processor load is added. The results may cause critical control loops to widen, resulting in jerky, unsmooth motions.

If remote teleoperation is the desired or required method to teleoperate one or more arms, then conflict between the host and target ROS teleop nodes will arise if the nodes are running on-target.

In either of these cases, disable automatic start up on-target.

#### Syntax:
```
export HEK_REMOTE_TELEOP=state

state ::= 0 | 1 | false | true
```
#### Rule:
IF **HEK_REMOTE_TELEOP** is set AND<br>
&nbsp;  state = 1 OR state = true<br>
THEN<br>
&nbsp;  Do not automatically start the teleop related nodes on-target.<br>
ELSE<br>
&nbsp;  Automatically start the teleop related nodes.<br>
#### Default:
**HEK_REMOTE_TELEOP** is unset &#8801; `HEK_REMOTE_TELEOP=false`.

[top](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#-overview)

# &#10687; Real Time Tuning
These tuning parameters effect the real-time performance of the Hekateros. The parameters are applied to the real-time embedded libraries _libhekateros.so_ and _libDynamixel.so_, and to the embedded **_hekateros_control_** ROS node.

If `/etc/hek_tune.conf` does not exist, a template is provided to serve as a starting point.
```bash
robot@hekateros$ sudo cp /usr/local/share/Hekateros-x.y.z/etc/hek_tune.conf /etc/hek_tune.conf
```
where _x.y.z_ is the latest version.

Any parameter not specified in the tune file is set to the compiled-in default.

All tuning parameters are specified within the `<tuning>` XML child element of the top-level `<hekateros>` root XML element.

Skeleton XML tuning layout:
```
<hekateros>
  <tuning>
    <global>
      ...
    </global>
    <joint name="JOINT_NAME_1">
      ...
    </joint>
    <joint name="JOINT_NAME_2">
      ...
    </joint>
    ...
  </tuning>
</hekateros>
```

[top](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#-overview)

## Relevant File
`/etc/hek_tune.conf`

### Global Tuning
Global tuning parameters apply to the Hekateros behavior as a whole, as opposed to tuning parameters that apply to specific sub-components, such as joints.

Global parameters are child elements of the `<global>` XML element.
```
<global>
  <kinematic_hz>HZ</kinematic_hz>
  <clear_torque_offset>OFFSET_PCT</clear_torque_offset>
  <velocity_derate>DERATE_PCT</velocity_derate>
  <trajectory>
    ...
  </trajectory>
</global>
```

[top](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#-overview)

#### &lt;kinematic_hz&gt;
<table>
<tr><th>Units</th><th>Default</th><th>Range</th></tr>
<tr><td>Hertz</td><td>30.0</td><td>&ge; 0.1</td></tr>
</table>
Kinematic thread cycle rate.
```
kin_hz  = kinematic_hz
T_cycle = 1/kin_hz
```

The embedded real-time library _libhekateros.so_
executes a kinodynamics thread for real-time robot control. The thread
reads the joint dynamics, applies movement control for goal
kinematics and stopping, and controls over torque conditions.
In addition, health is monitored.

Two kinodyamic thread scheduling algorithms were implemented and tested.
Algorithm 1 was found superior in both kinematics coherency and processor load.
It is the default task scheduler. Algorithm 2 has been kept in the code and is 
documented here for the inquisitive.

##### &#8634; Scheduling Algorithm 1
This approach follows closely to the classical robot hybrid deliberate/reactive
paradigm illustrated in the following diagram. 

![HybridArch](https://github.com/roadnarrows-robotics/hekateros/wiki/images/robot_hybrid_arch.png)

**Block** | *Description*
  -----   |  -----------
Sense     | Reads joints' current positions, speeds, and load. Filters and transforms the raw data into joint state.
React     | Applies fast stopping and torque control actions.
Plan      | Applies PIDs to joints to attain new joint target parameters for smooth goal positioning. The target parameters are converted to raw servo speed (and encoder positions) data. 
Act       | Synchronously sends speed (and encoder positions) data to all servos.

**&#8658; Note:**
The Dynamixel Bus supports a single request message that can be transmitted to
all servos simultaneously. This nice feature allows all servos to act 
synchronously within just a few micro-seconds and also reduces message
bandwidth.

**&#8658; Note:**
Encoder positions are only sent to a subset of the servos that are configured 
in _servo_ mode. In _continuous_ mode, encoder positions have no effect. 
All of Hekateros servos are configured in _continuous_ mode.

Each cycle is divided into a series of sense&#8596;react tasks, one per joint.
Next, planning new target joint state is performed. The joint state is
converted to raw servo data. Finally, the raw servo data is sent to all of the
relevant servos.
The extra task is for monitoring the health of the next motor in a round robin
queue.
The kinematic execution cycle is illustrated in the following graphic.

![Kinematics execution cycle 2](https://github.com/roadnarrows-robotics/hekateros/wiki/images/kincycle2.png)

**&#8658; Note:**
Depending on joint work load, the sense&#8596;react tasks are not equal in time.

##### &#8634; Scheduling Algorithm 2
Each cycle is divided into tasks.
```
T_task = T_cycle / (N + 1)

N = number_of_joints
```
Each joint kinodynamics is monitored and controlled each cycle. The extra
task is for health monitoring of the next motor in a round robin queue.
The kinematic execution cycle is illustrated in the following graphic.

![Kinematics execution cycle](https://github.com/roadnarrows-robotics/hekateros/wiki/images/kincycle.png)

[top](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#-overview)

#### &lt;clear_torque_offset&gt;
<table>
<tr><th>Units</th><th>Default</th><th>Range</th></tr>
<tr><td>% of over torque threshold</td><td>90.0%</td><td>10% - 99.5%</td></tr>
</table>
Clear torque condition hysteresis threshhold offset.

The fraction is of the joint's over torque threshold. Once the servos
associtated with a joint enter the over torque condition, the condition
does not clear until torque is below the clear torque threshold. 

The working value is converted to raw motor load values internally.
```
clear_torque_offset = clear_torque_offset / 100.0
clear_over_torque_cond_th = over_torque_th * clear_torque_offset
```

See [&lt;over_torque_threshold&gt;](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#over_torque_threshold) for more details.

[top](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#-overview)

#### &lt;velocity_derate&gt;
<table>
<tr><th>Units</th><th>Default</th><th>Range</th></tr>
<tr><td>% of goal velocities</td><td>100.0%</td><td>10.0% - 100.0%</td></tr>
</table>

Hekateros robot velocity derate.

When a new move command is received, all of the goal velocities are
multiplied by this derated value.

The working value is converted to a normalized value internally.

```
velocity_derate = velocity_derate / 100.0
joint_i_goal_vel = joint_i_goal_vel * velocity_derate
```

[top](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#-overview)

#### &lt;trajectory&gt;
Multi-Point Trajectory Tuning

Examples are MoveIt! that describes a set of waypoints to the end position.
```
<trajectory>
  <norm>L_ENUM</norm>
  <epsilon>DIST_DEG</epsilon>
</trajectory>
```

[top](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#-overview)

#### &lt;norm&gt;
<table>
<tr><th>Units</th><th>Default</th><th>Range</th></tr>
<tr><td>enum</td><td>Linf</td><td>L1 L2 Linf</td></tr>
</table>
Trajectory distance norm is used to find distance to a waypoint from the
current position.
Supported enums (and norms):

**L1:**
The L<sub>1</sub> norm, a.k.a the Taxicab or Manhattan norm.

![L1 Eq](https://github.com/roadnarrows-robotics/hekateros/wiki/images/L1Eq.png)

**L2:**
The L<sub>2</sub> norm, a.k.a the Euclidean norm.

![L2 Eq](https://github.com/roadnarrows-robotics/hekateros/wiki/images/L2Eq.png)

**Linf:**
The L<sub>inf</sub> norm. Actually this is the Maximum norm - a special case of
L<sub>inf</sub> or L<sub>sup</sub>.

![Linf Eq](https://github.com/roadnarrows-robotics/hekateros/wiki/images/LinfEq.png)

[top](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#-overview)

#### &lt;epsilon&gt;
<table>
<tr><th>Units</th><th>Default</th><th>Range</th></tr>
<tr><td>degrees</td><td>20.0&deg;</td><td>&ge; 0.0&deg;</td></tr>
</table>
Trajectory trajectory distance epsilon.

Trajectory waypoints distances within epsilon are considered reached. The final
goal point is excluded from this set.

The working value is converted to radians internally.
```
epsilon = deg_to_rad(epsilon)

||WP-P|| < epsilon <==> waypoint reached
```
WP is the vector of joint waypoint positions and P is the vector
of current joint positions.

[top](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#-overview)

### Per Joint Tuning
These are tuning parameters that apply specifically to the given joint.
There can be one `<joint>` element per each joint.
Joints not specified have default values.
Tuning parameters for any joints not found during operation are ignored.
```
<joint name="JOINT_NAME">
  <position_tolerance>POS_TOL_DEG</position_tolerance>
  <velocity_tolerance>VEL_TOL_DEG_PER_SEC</velocity_tolerance>
  <over_torque_th>OVER_TORQUE_TH_PCT</over_torque_th>
  <pid>
    ...
  </pid>
</joint>
```
Reserved JOINT_NAME strings:
<table>
<tr><th>Name</th><th>Description</th></tr>
<tr><td>base_rot</td><td>base rotation joint</td></tr>
<tr><td>shoulder</td><td>shoulder joint </td></tr>
<tr><td>elbow</td><td>elbow joint</td></tr>
<tr><td>wrist_pitch</td><td>wrist pitch joint</td></tr>
<tr><td>wrist_rot</td><td>wrist rotation joint</td></tr>
<tr><td>grip</td><td>end effector simple gripper joint</td></tr>
</table>

[top](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#-overview)

#### &lt;position_tolerance&gt;
<table>
<tr><th>Units</th><th>Default</th><th>Range</th></tr>
<tr><td>degrees</td><td>0.2&deg;</td><td>&ge; 0.0&deg;</td></tr>
</table>
The joint position control tolerance.

A joint goal position that is within the position tolerance of the current
joint position is considered identical. If the joint was moving to the 
goal position, the joint will be automatically stopped.

The working value is converted to radians internally.
```
tol_pos = deg_to_rad(tol_pos)
|joint_i_goal_pos - joint_i_cur_pos| < tol_pos <==> same position.
```

[top](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#-overview)

#### &lt;velocity_tolerance&gt;
<table>
<tr><th>Units</th><th>Default</th><th>Range</th></tr>
<tr><td>degrees/second</td><td>1.0&deg;/s</td><td>&ge; 0.0&deg;/s</td></tr>
</table>
A joint velocity control tolerance.

A joint goal velocity that is within the velocity tolerance of the current
joint velocity is considered identical. No speed updates will be written
to the servo contoller.

The working value is converted to radians/second internally.
```
tol_vel = deg_to_rad(tol_vel)
|joint_i_goal_vel - joint_i_cur_vel| < tol_vel <==> same velocity.
```

[top](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#-overview)

#### &lt;over_torque_threshold&gt;
<table>
<tr><th>Units</th><th>Default<br>(base)</th><th>Default<br>(end effector)</th><th>Range</th></tr>
<tr><td>% of maximum torque</td>
<td>80.0%</td><td>40.0%</td>
<td>10.0% - 100.0%</td></tr>
</table>
The joint over torque threshold.

**&#8658; Note:**
The actual defaults are specified in the compiled product spec on a per joint
basis.

The working value is converted to raw motor load values internally.

```
joint_i_over_torque_th = over_torque_th / 100.0 * max_motor_load(joint_i)
```
The following graphic shows the detection and clearing of over torque condition
hysteresis. When a joint's motor(s) are in an over torque condition, the joint
kinodynamics will limit further movement in the direction that may exacerbate
the condition, while attempting to alleviate the condition by moving minutely
in the direction opposite of the torque direction.

![Torque Control](https://github.com/roadnarrows-robotics/hekateros/wiki/images/torquectl.png)

[top](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#-overview)

#### &lt;pid&gt;
Joint position and velocity PID K constants.
```
<pid>
  <Kp>FPN</Kp>
  <Ki>FPN</Ki>
  <Kd>FPN</Kd>
  <max_delta_v>MAX_DELTA_V</max_delta_v>
</pid>
```

[top](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#-overview)

#### &lt;Kp&gt;
<table>
<tr><th>Units</th><th>Default</th><th>Range</th></tr>
<tr><td>FPN</td><td>3.0</td><td>&ge; 0.0</td></tr>
</table>
Joint PID proportional constant.

[top](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#-overview)

#### &lt;Ki&gt;
<table>
<tr><th>Units</th><th>Default</th><th>Range</th></tr>
<tr><td>FPN</td><td>0.05</td><td>&ge; 0.0</td></tr>
</table>
Joint PID integral constant.

[top](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#-overview)

#### &lt;Kd&gt;
<table>
<tr><th>Units</th><th>Default</th><th>Range</th></tr>
<tr><td>FPN</td><td>0.1</td><td>&ge; 0.0</td></tr>
</table>
Joint PID deriviative constant.

[top](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#-overview)

#### &lt;max_delta_v&gt;
<table>
<tr><th>Units</th><th>Default</th><th>Range</th></tr>
<tr><td>degrees/second</td><td>30.0</td><td>= 0.0 (no maximum)<br>
                                            &ge; 0.0</td></tr>
</table>
Maximum target delta velocity from current joint velocity (ramp).
This parameter limits the acceleration.

[top](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#-overview)
