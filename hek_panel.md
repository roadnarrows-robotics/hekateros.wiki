## Introduction
The hek_panel ROS node presents a graphical user interface to the user to display, monitor, and perform simple tasks. The hek_panel node should only be started on a connected host computer.

## Usage
Assuming the Hekateros has the default network hostname of _hekateros_,
```base
$ export ROS_MASTER_URI=http://hekateros:11311
$ rosrun hekateros_control hek_panel
```

## Screen Shots
### Hekateros Calibrating
A hek_panel screen shot of Hekateros as it is being calibrated.

![Calibrating](http://roadnarrows.com/distro/_res/images/hekateros/hek_panel_calibrating.png)

### Hekateros Calibrated
A hek_panel screen shot after the Hekateros has been calibrated. The arm is ready for action.

![Calibrated](http://roadnarrows.com/distro/_res/images/hekateros/hek_panel_calibrated.png)

### About Dialog
The About Dialog provides information about the connected Hekateros.

![About Dlg](http://roadnarrows.com/distro/_res/images/hekateros/hek_panel_dlg_about.png)

### Settings Dialog
The Settings Dialog customizes user preferences. The settings are saved in:
```bash
~/.roadnarrows/hek_panel.xml
```
![Settings Dialog](http://roadnarrows.com/distro/_res/images/hekateros/hek_panel_dlg_settings.png)

### Specify Move Dialog
The Specify Move Dialog allows the user to specify a simple trajectory move for the Hekateros.

![Specify Move Dialog](http://roadnarrows.com/distro/_res/images/hekateros/hek_panel_dlg_specify_move.png)

### Manual Mode
The Hekateros has two modes of operation:
* Auto - The Hekateros is capable of moving autonomously without direct user control.
* Manual - The user has taken direct control of the Hekateros (e.g. teleoperating).
The screen shot shows the functions available after a user has taken manual control.

![Manual Mode](http://roadnarrows.com/distro/_res/images/hekateros/hek_panel_manual_mode.png)