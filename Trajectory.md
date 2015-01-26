# ![Trajectory](https://github.com/roadnarrows-robotics/hekateros/wiki/images/armtraj.png) Overview
A trajectory defines a set of curves the physical links and joints of a
robotic manipulator are to follow.
Typically the curves are a set of waypoints defining joint kinodynamics
from the starting position to the destination end position.
A waypoint is a set of vectors specifying joint position, velocity, and,
optionally, acceleration, and load (torque).

## MoveIt!
MoveIt! is one of the signature corner pieces of ROS.
It provides a rich set of inverse kinematics plug-ins, along with 
visualizers to display and control the virtual robot situated in virtual
environments.

When MoveIt! generates a trajectory, it produces a dense set of waypoints.
Each waypoint is a tuple of joint position and velocity vectors.
The velocity vector specifies the target velocity **at** the target joint
positions.
The starting and ending waypoints have zero velocity.

## Hekateros Embedded Library
For each joint, the Hekateros embedded library assigns a software PID. 
A joint move specifies a goal position and velocity. The PID accelerates the
joint to the goal velocity. Near the goal position, the PID ramps down to
zero velocity to stop at the goal position.

Notice the subtle difference of the velocity between the embedded
software and MoveIt!. 

### Joint PID
The joint PID is described by a set of equations described below. A new 
setpoint can be specified, asynchronously, at any time by the upper
controlling software (e.g. the follow trajectory action server).
The joint PIDs are executed every execution cycle with PID converted output
written to the effected joint servos.
See the
[Thread Execution](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#kinematic_hz)
and
[Joint PID](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#pid)
sections of the 
[Tuning](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning)
wiki page for parameter tweaks of real-time performance.

#### Eq.1) Joint PID Setpoint
When a new goal position and velocity are specified for a joint, the
joint PID setpoint (SP) along with salient joint state values are set.
The PID is unwound of any residual errors from any previous setpoint.

![SP](https://github.com/roadnarrows-robotics/hekateros/wiki/images/eq_sp.png)

Term | Description
:---- | :----
_p_<sub>goal</sub>    | Joint goal position (radians).
_v_<sub>goal</sub>    | Joint goal velocity (radians/second).

#### Eq.2) Joint PID
The joint's PID is executed every kinodynamic thread cycle.
The control of a Hekateros joint position is done by
reading the current servo encoder position, converting to joint position (PV)
and calculating the target joint velocity (CV). The CV is groomed and converted
to a target servo speed value
_s_ &#8712; [_-speed<sub>abs</sub>_, _speed<sub>abs</sub>_],
where 0 is stop. Finally, all joints with updated _s_'s are written
synchronously to the effected joint servos.

![PID](https://github.com/roadnarrows-robotics/hekateros/wiki/images/eq_pid.png)

Term | Description
:---- | :----
K<sub>_p_</sub> | Proportional gain.
K<sub>_i_</sub> | Integral gain.
K<sub>_d_</sub> | Derivative gain.
_e_ | Error  = SP<sub>_p_</sub> - PV 
PV  | Process Variable = current joint position (radians).
_t_ | Time or instantaneous time (the present)
&#964; | Variable of integration; takes on values from time 0 to the present _t_.
CV | Control Variable = joint velocity (radians/second).

#### Eq.3) Limit Maximum Delta V
The PID output velocity control variable is then limited to the maximum delta
velocity from the current joint velocity.

![PID](https://github.com/roadnarrows-robotics/hekateros/wiki/images/eq_delta_v_max.png)

Term | Description
:---- | :----
_v<sub>cur</sub>_ | Joint current velocity (radians/second).
&Delta;_v<sub>max</sub>_ | Delta maximum velocity from current velocity.
_v_ | Output from PID (radians/second).
_v'_ | Maximum limited velocity (radians/second).

#### Eq.4) Converge to Secondary Setpoint
Finaly the output _v'_ of **Eq.3** is capped by the velocity secondary setpoint.
Since the PID will try to accelerate the joint to the goal position setpoint,
the goal velocity is typically reached quickly. Of course, this is dependent
on the PID paramters. The converted _v<sub>tgt</sub>_ to servo speed is the
value written to the servo.

![PID](https://github.com/roadnarrows-robotics/hekateros/wiki/images/eq_sp_vel.png)

Term | Description
:---- | :----
SP<sub>_v_</sub> | Velocity setpoint (radians/second).
_v<sub>tgt</sub>_ | Joint target velocity on this execution cycle (radians/second).

## Hekateros Follow Trajectory Action Server
The Hekateros follow trajectory actionlib server runs as a ROS thread within
_**hekateros_control**_. It takes a trajectory and manages the movement through
the set of waypoints. The starting waypoint must be within _epsilon_ of the
current position or an abort with error is produced.
This check is important to protect the arm and the workspace from errant
trajectories.

For each target waypoint _i_, the action server checks if the current arm
position
is within _epsilon_ distance of the waypoint, as measured using the _norm_.
If true, then the next waypoint _i+1_ becomes the new target.
The velocity vector **V<sub>i+1</sub>** is groomed to keep the joint
velocities within the optimal Hekateros joint velocities.
Then the move to **P<sub>i+1</sub>** is initiated.

The final endpoint fully uses the joint PIDs with their close position
tolerances to terminate the trajectory.

## The Trajectory
The concepts of a trajectory can be visualized in the following graph. Each
waypoint _i_ is specified by position and velocity vectors **P<sub>i</sub>**
and **V<sub>i</sub>** respectively.
Hekateros is sequenced through the set of waypoints from _i=1 to m_.
Note that the time **t** intervals between steps _t<sub>k</sub>_ and
_t<sub>k+1</sub>_ depend on the waypoint distances and velocities, and so,
may be variable.

![Trajectory Path](https://github.com/roadnarrows-robotics/hekateros/wiki/images/graph_traj_space.png)

The trajectory is defined as a 2-tuple of matrices.

![Trajectory](https://github.com/roadnarrows-robotics/hekateros/wiki/images/eq_traj_mat.png)

The i<sup>th</sup> waypoint position vector **P<sub>i</sub>** contains elements
p<sub>i,j</sub> specifying the position of joint j in radians.

![P](https://github.com/roadnarrows-robotics/hekateros/wiki/images/eq_pos_i_vec.png)

The i<sup>th</sup> waypoint velocity vector **V<sub>i</sub>** contains elements
v<sub>i,j</sub> specifying the velocity of joint j in radians/second.

![V](https://github.com/roadnarrows-robotics/hekateros/wiki/images/eq_vel_i_vec.png)

The rule to deterimine if the current position **P<sub>cur</sub>** of the
Hekateros is sufficiently close to the target waypoint _i_ is 
defined by the distance norm:

![dist](https://github.com/roadnarrows-robotics/hekateros/wiki/images/eq_wp_dist.png)

Both the _epsilon_ and the _norm_ parameters are defined in
[Trajectory](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning#trajectory)
the section of the
[Tuning](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning).
wiki page.
