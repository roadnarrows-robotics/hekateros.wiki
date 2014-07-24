## Introduction
Hekateros is a ROS operated robot. It conforms to ROS Industrial as much as possible and supports the MoveIt! and image_pipeline ROS package stacks. ROS is a feature-rich, actively developed project with many contributors. It is expected that the researchers, developers, and users of packages for the Hekateros become very familiar with ROS.

See [**ros.org**](http://www.ros.org/) for complete ROS documentation and list of available resources.

The Hekateros comes pre-installed with many ROS packages along with Hekateros specific ROS packages.

#### ROS Releases Supported
* Groovy Galapagos

## Hekateros ROS Packages
The RoadNarrows developed ROS packages specific to Hekateros are open source. Use the _git_ facilities to retrieve the source into your catkin workspace. On target, the source directory tree (for hosts, the workspace root directory is different):
```bash
/opt/hekateros_ros/       # workspace root
  src/                    # source directory
    hekeateros/           # RN hekateros packages
    industrial_core/      # as-is ROS Industrial packages
    peripherals/          # RN peripheral packages
```
### Philosophy
The Hekateros is optimized for educators to teach robotic fundamentals and for researchers and developers to  build customize applications. Therefore, the Hekateros ROS packages are open source. However, this does require more manual steps for system updates and a good understanding of build systems. See [**Installation Guide**](https://github.com/roadnarrows-robotics/hekateros/wiki/Hekateros-Installation-Guide) for more details.

## Hekateros ROS Nodes
* [**hekateros_control**](https://github.com/roadnarrows-robotics/hekateros/wiki/hekateros_control)
* [**hek_panel**](https://github.com/roadnarrows-robotics/hekateros/wiki/hek_panel)
* [**hek_teleop**](https://github.com/roadnarrows-robotics/hekateros/wiki/hek_teleop)
* [**xbox_360**](https://github.com/roadnarrows-robotics/hekateros/wiki/xbox_360)

## Screen Shots
### Node Graph: hekateros_control
![Node Graph of hekateros_control](http://roadnarrows.com/distro/_res/images/hekateros/rqt_graph_hek_control.png)

### Node Graph: hekateros_control, hek_panel, xbox_360, hek_teleop
![Node Graph: hekateros_control, hek_panel, xbox_360, hek_teleop](http://roadnarrows.com/distro/_res/images/hekateros/rqt_graph_hek_control_panel_teleop.png)