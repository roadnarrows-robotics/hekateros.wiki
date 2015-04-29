# Hekateros Distributions
<img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/ArtemisionZeusAllFive256.png" alt="Artemisius Zeus" title="Artemisius Zeus"/>

<table>
<tr>
<td style="width:260px;">
<img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/ArtemisionZeusAllFive256.png" alt="Artemisius Zeus" title="Artemisius Zeus"/>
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
from a photo taken of the Artemision Bronze (ca. 480–300 BCE) of ancient
Greece.
It is unclear whether the statue was a
depiction of Zeus holding a lightning bolt or of Poseidon holding a trident.
The item remains missing. I chose to embelish with a lightning bolt.

## Idas
<table>
<tr>
  <td rowspan="2" style="width:260px;">
  <img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/ArtemisionZeusIdas256.png" alt="Idas" title="the little finger" />
  </td>
  <td>Hekateros &le; 1.3</td>
</tr>
<tr>
  <td>
Idas is the first official software release of Hekateros.
It provides basic robotic functionality under ROS.
    <p>aka:</p>
    <ul>
      <li>The little finger.</li>
      <li>The pinky.</li>
      <li>The virtual mic on a hand phone.</li>
      <li>The characteristic devilish pose used by Dr. Evil and Mini-Me. </li>
      <li>January.</li>
    </ul>
  </td>
</tr>
</table>

### Prerequisites
<table>
<tr style="text-align:left">
  <th>System</th><th>Component</th><th>Branch/Version</th>
</tr>
<tr>
  <td>Hekateros Host</td><td>OS</td><td>Ubuntu 12.04 64-bit</td>
</tr>
<tr>
  <td>Hekateros Target</td><td>OS</td><td>Linaro 3.5.0 OMAP Arm 32-bit</td>
</tr>
<tr><td>ROS.org</td><td>ros-groovy-PACKAGE<td>groovy</td></tr>
<tr><td>ROS Industrial</td><td>industrial_core</td>
      <td>branch groovy-devel</td></tr>
<tr><td rowspan="2">Hekateros ROS</td>
  <td>hekateros</td><td>branch idas-1.1.0</td></tr>
<tr><td>peripherals</td><td>branch idas-1.1.0</td></tr>
<tr><td>RoadNarrows SDK Packages</td>
  <td>
    <table>
      <tr><td>rnr-botsense-dev</td><td>&ge; 3.0.4</td></tr>
      <tr><td>rnr-dynamixel-dev</td><td>&ge; 2.8.0</td></tr>
      <tr><td>rnr-gpio-dev</td><td>&ge; 1.2.0</td></tr>
      <tr><td>rnr-hekateros-dev</td><td>&ge; 3.2.0</td></tr>
      <tr><td>rnr-i2c-dev</td><td>&ge; 1.2.2</td></tr>
      <tr><td>rnr-librnr-dev</td><td>&ge; 1.13.0</td></tr>
      <tr><td>rnr-libserial-dev</td><td>&ge; 1.13.0</td></tr>
      <tr><td>rnr-netmsgs-dev</td><td>&ge; 1.1.2</td></tr>
      <tr><td>rnr-peripherals-dev</td><td>&ge; 1.2.3</td></tr>
    </table>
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
<table>
<tr>
  <td rowspan="2" style="width:260px;">
  <img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/ArtemisionZeusJasius256.png" alt="Jasius" title="the ring finger" />
  </td>
  <td>Hekateros &ge; 2.0</td>
</tr>
<tr>
  <td>
The next distribution release. Planned features:
<ul>
  <li>ROS Indigo</li>
  <li>Ubuntu 14.04 64-bit host support.</li>
  <li>New Arm multi-core target processor.</li>
  <li>Faster real-time performance.</li>
  <li>Integrated vision processing.</li>
  <li>End effector SDK.</li>
  <li>ROS Bridge.</li>
  <li>Several TBD applications.</li>
</ul>
  </td>
</tr>
</table>
