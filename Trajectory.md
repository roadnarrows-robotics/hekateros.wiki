# ![Trajectory](https://github.com/roadnarrows-roboitcs/hekateros/wiki/images/armtraj.png) Overview
A trajectory defines a set of curves the links of a robotic manipulator are to
follow. Typically the curves are a set of waypoints defining joint kinematics
from the starting position to the destination end position.
A waypoint is a set of vectors specifying joint position, velocity, and,
optionally, acceleration, and load (torque).

## MoveIt!
MoveIt! is one of the signature corner pieces of ROS. It provides visualizers
of the virtual robot is virtual environments, along with inverse kinematics 
plug-ins. 

When MoveIt! generates a trajectory, it produces a dense set of waypoints.
Each waypoint is a tuple of joint position and velocity vectors.
The velocity vector specifies the target velocity _at_ the target joint
positions.
The starting and ending waypoints have zero velocity.

## Hekateros Embedded Library
For each joint, the Hekateros embedded library assigns a software PID. 
A joint move specifies a goal position and velocity. The PID accelerates the
joint to the goal velocity, and then ramps down to zero velocity to stop at
the goal position.

Notice the subtle difference of the velocity between the embedded
software and MoveIt!. 

## Hekateros Follow Trajectory Action Server
The Hekateros follow trajectory actionlib server runs as a ROS thread within
_**hekateros_control**_. It takes a trajectory and manages the movement through
the set of waypoints. The starting waypoint must be within _epsilon_ of the
current postition or an abort with error is produces.
This check is important to protect the arm and the workspace of errant
trajectories.

For each waypoint, the action server checks if the current position is
within _epsilon_ distance of the waypoint, as measured using the _norm_.
If true, then the next target waypoint is processed.
First the velocity vector **V<sub>i</sub>** is groomed to keep the joint
velocities within the optimal Hekateros joint velocities.
Then the move is initiated.

The final endpoint fully uses the joint PIDs with their close tolerances to
terminate the trajectory.

## The Trajectory
The concepts of a trajectory can be visualized in the following graph. Each
waypoint is specified by position and velocity vectors P<sub>i</sub> and 
V<sub>i</sub> respectively. Hekateros is sequenced through the set of waypoints
from i=1 to m.
Note that the time **t** steps t<sub>k</sub> depend on the distance and velocity
to the next waypoint, and so, are variable.

![Trajectory Path](https://github.com/roadnarrows-robotics/hekateros/wiki/images/graph_traj_space.png)

The trajectory as defined as a 2-tuple of matrices.

![Trajectory](https://github.com/roadnarrows-robotics/hekateros/wiki/images/eq_traj_mat.png)

The i<sup>th</sup> waypoint position vector **P<sub>i</sub>** contains elements
p<sub>i,j</sub> specifying the position of joint j in radians.

![P](https://github.com/roadnarrows-robotics/hekateros/wiki/images/eq_pos_i_vec.png)

The i<sup>th</sup> waypoint velocity vector **V<sub>i</sub>** contains elements
v<sub>i,j</sub> specifying the velocity of joint j in radians/second.

![V](https://github.com/roadnarrows-robotics/hekateros/wiki/images/eq_vel_i_vec.png)

The rule to deterimine if the target waypoint i is sufficiently close is
defined by the distance of that waypoint from the current
position **P<sub>cur</sub>** of the Hekateros.

![dist](https://github.com/roadnarrows-robotics/hekateros/wiki/images/eq_wp_dist.png)

Both _epsilon_ and the _norm_ are defined in [Tuning](https://github.com/roadnarrows-robotics/hekateros/wiki/Tuning).
