## User Accounts
The Hekateros comes configured with two user accounts
### robot
* user name:  robot
* password:   tobor
* group name: hekateros

The user account <b>robot</b> is the preferred and safest way to login into the Hekateros. This account has <em>sudo</em> privileges.
### root
* user name: root
* password: toor
* group name: root

## Utilites
### service
Where: target

The _service_ utility manages init.d scripts. There are five init.d scripts specific to providing full Hekateros services. These services are automatically started during boot-up.

The Hekateros specific services:
* hek_bsproxy - provides resource proxy services.
* hek_roscore - provides ROS master services
* hek_control - provides ROS hekateros_control services
* hek_xbox    - provides ROS Xbox360 services
* hek_teleop  - provides ROS hek_teleop services

To check the status of a Hekateros service:
```bash
service <hek_script> status
```

To stop a Hekateros service:
```bash
service <hek_script> stop
```

To start a Hekateros service:
```bash
service <hek_script> start
```

To restart a Hekateros service (stop if necessary, then start):
```bash
service <hek_script> restart
```
**Note:**
All ROS services depend on _hek_roscore_. The _hek_teleop_ depends on _hek_xbox_ and _hek_control_. So bring up or down any of these services in a logical order to prevent system errors.

### hek_service
Where: target
The _hek_service_ bash script is a convenience utility to check, stop, start, or restart all of the Hekateros specific init.d scripts.

Usage:
```bash
hek_serivce {status|stop|start|restart}
```
### xbox360diag
Where: target, host
The _xbox360diag_ utility is a low-level diagnostic tool that interfaces with a connected Xbox360 controller. It is not a ROS node.

To use:
* Plug-in the Xbox360 controller.
* If necessary, on the machine where the controller is plugged-in
```bash
service hek_teleop stop
service hek_xbox stop
```
* Run the diagnostic
```bash
xbox360diag
```