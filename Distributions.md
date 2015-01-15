# Hekateros Distributions

<table>
<tr>
<td>
<img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/ArtemisionZeusAllFive256.png" alt="test" />
</td>
<td>
Hekateros distributions are managed by the <em>git</em> branch facilities on
github.com.
<br><br>
After a target distribution is feature complete and stable,
a release branch is created. Thereafter, only bug fixes will be applied
to the branch until end-of-life. 
<br><br>
The <em><b>master</b></em> branch has major development activity and can be
quite unstable. Using this branch is highly discouraged.
</td>
</tr>
</table>

## Contents
* [**Mythology**](https://github.com/roadnarrows-robotics/hekateros/wiki/Distributions#greek-mythology-theme)
* [**Idas**](https://github.com/roadnarrows-robotics/hekateros/wiki/Distributions#idas)
* [**Jasius**](https://github.com/roadnarrows-robotics/hekateros/wiki/Distributions#jasius)

## Greek Mythology Theme
The Hekateros robotic manipulator is named after the ancient god of the same
name in Greek mythology.
In that mythology, Hekateros was the daimon, or spirit, of the
hekateris - a rustic dance of quickly moving hands.
As his myth story evovled, he perhaps became associated with the
dexterity of hands in skills other than dance.
He had ten children, five sons called the Dactys or Fingers and 
five daughters called the Hekaterides or Moving Hands.

In the spirit of the hekateris, the first five distributions will be named after
the Dactyls, starting from the little finger and ending with the thumb.

The iconic distribution images seen on this page have been graphically altered
from an photo taken of the Artemision Bronze (ca. 480–300 BCE) from ancient
Greece.
It is unclear whether the statue was a
depiction of Zeus holding a lightning bolt or of Poseidon holding a trident.
The item remains missing. I chose to embelish with a lightning bolt.

## Idas
The little finger.
The pinky.
The virtual mic on a hand phone.
The characteristic devilish pose used by Dr. Evil and Mini-Me. 
January.

### Prerequisites
<table>
<tr>
  <td rowspan="6">
  <img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/ArtemisionZeusIdas256.png" alt="Idas" title="the little finger" />
  </td>
  <td>Branch</td><td>idas</td>
</tr>
<tr><td>ROS</td><td>groovy</td></tr>
<tr><td>Host</td><td>Ubuntu 12.04 64-bit</td></tr>
<tr><td>Target</td><td>Linaro OMAP Arm 32-bit</td></tr>
<tr><td>RN Key Packages</td>
  <td>
  <ul>
    <li>rnr-peripherals-dev 1.2.3+</li>
    <li>rnr-dynamixel-dev 2.3.0+</li>
    <li>rnr-hekateros-dev 3.1.0+</li>
  </ul>
  </td>
</tr>
</table>

### Description
Idas is the very first Hekateros distribution. Basic robotic functionality was
the focus of development for this distribution. Features:
* Base line, real-time embedded software. 
* GitHub repositories.
* ROS catkin package structure.
* _**hekateros_control**_ ROS node.
* _**heks_panel**_ ROS node.
* _**hek_teleop**_ ROS node.
* _**xbox_360**_ ROS node.
* Boot-up scripts.
* Simple utilities.
* Basic MoveIt! support.
* GStreamer camera support.

## Jasius
The next distribution release. Planned features:
* ROS Indigo
* Ubuntu 14.04 64-bit host support.
* New Arm multi-core target processor.
* Faster real-time performance.
* Integrated vision processing.
* End effector SDK
* ROS Bridge
* Several TBD applications.
