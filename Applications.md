A compendium of specific applications and demos for the Hekateros. 
As more applications are created, links will be added. 
## Contents
* [MoveIt!](https://github.com/roadnarrows-robotics/hekateros/wiki/Applications#moveit)

# MoveIt!
ROS MoveIt! signature inverse kinematics and visualizers.

**Platforms:** host

## Usage
```bash
$ roslaunch hekateros_moveit hek_moveit.launch [hek_model:=<model>] [hek_version:=<version>]
```

## Options
Argument | Description
------ | -----------
hek_model:=_model_ | Hekateros model. One of: 5L 4L 5S 4S. Default: 5L
hek_version:=_version_ | Hekateros major.minor version. Default: 1.3

**&#8658; Note:**
ROS launch files supports minimal argument validation facilities.
Specifying an incorrect value can lead to python splurge. For supported models
and versions:
```bash
$ ls hekateros_moveit/config
```

## Description
Launching the _hek_moveit.launch_ file will launch a suite of MoveIt! ROS nodes
and applications, including the viisualizer.
