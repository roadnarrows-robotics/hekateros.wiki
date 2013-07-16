The core Hekateros ROS interface is provided by a single ROS node - **hekateros_control**. 

This node provides an extensive set of services, published state data, and subscribed topics that allow the user to interact easily with Hekateros via standard ROS mechanisms (such as `rosservice call [...]`, `rostopic pub [...]` and `rostopic echo [...]`). 

### Starting the hekateros_control node
After following the instructions laid out in the [Installation Guide](https://github.com/roadnarrows-robotics/hekateros/wiki/ROS-Hekateros-Installation-Guide), starting the hekateros_control node is a simple matter - the simplest form is:

```bash
rosrun hekateros_control hekateros_control
```

**Note**: The basic syntax for _rosrun_ is `rosrun <package_name> <node_name>`
