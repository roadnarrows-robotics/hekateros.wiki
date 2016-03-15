# Hekateros Distributions
<img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/ArtemisionZeusAllFive256.png" alt="Artemisius Zeus" title="Artemisius Zeus"/>

Hekateros ROS distributions are managed by the <em>git</em> branch facilities on
github.com.

After a target distribution is feature complete and stable,
a release branch is created. Thereafter, only bug fixes will be applied
to the branch until end-of-life. 

The <em><b>master</b></em> branch has major development activity and can be
quite unstable. Using this branch is highly discouraged.

##### Contents
* [**List of Distributions**](https://github.com/roadnarrows-robotics/hekateros/wiki/Distributions#list-of-distributions)
* [**Jasius (in development)**](https://github.com/roadnarrows-robotics/hekateros/wiki/Distributions#-jasius)
* [**Idas (released)**](https://github.com/roadnarrows-robotics/hekateros/wiki/Distributions#-idas)
* [**Mythology**](https://github.com/roadnarrows-robotics/hekateros/wiki/Distributions#greek-mythology-theme)

---

## List of Distributions
**Distro** | **Release Date** | **EOL Date** | **Distro Logo**
  ------   |   ------------   |   --------   |   -----------
Epimedes | June 2016 | June 2018 | ![Epimedes][logo_epimedes_sm]
Jasius | April 2016 | December 2016 | ![Jasius][logo_jasius_sm]
Idas | April 2015 | December 2015 | ![idas][logo_idas_sm]

## &#10687; Jasius
<img src="https://github.com/roadnarrows-robotics/hekateros/wiki/images/ArtemisionZeusJasius256.png" alt="Jasius" title="the ring finger" />

### Hekateros &ge; 2.0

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

# Hekateros Idas Distribution
**Idas** | **A.K.A.** 
  ----   |   -----
![Idas][logo_idas] | The little finger &#183; <br>The pinky &#183; The virtual mic on a hand phone &#183; The characteristic devilish pose used by Dr. Evil and Mini-Me<br> &#183; January

## Status
End-of-Life

## Brief

Idas is the first official software release of Hekateros.
It provides basic robotic functionality under ROS.


### Prerequisites
**System** | **Component** | **Branch/Version**
  ------   |   ---------   |   --------------
Hekateros Robot | Hardware | 1.x (gumstix overo version)
Hekateros Robot | OS | Linaro 3.5.0 OMAP Arm 32-bit
Hekateros Host | OS | Ubuntu 12.04 LTS (Precise) 64-bit </td>
ROS.org | ros-groovy-PACKAGE | groovy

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
<tr><td rowspan="9">RoadNarrows SDK Packages</td>
  <td>rnr-botsense-dev</td><td>&ge; 3.0.4</td></tr>
<tr><td>rnr-dynamixel-dev</td><td>&ge; 2.8.0</td></tr>
<tr><td>rnr-gpio-dev</td><td>&ge; 1.2.0</td></tr>
<tr><td>rnr-hekateros-dev</td><td>&ge; 3.2.0</td></tr>
<tr><td>rnr-i2c-dev</td><td>&ge; 1.2.2</td></tr>
<tr><td>rnr-librnr-dev</td><td>&ge; 1.13.0</td></tr>
<tr><td>rnr-libserial-dev</td><td>&ge; 1.13.0</td></tr>
<tr><td>rnr-netmsgs-dev</td><td>&ge; 1.1.2</td></tr>
<tr><td>rnr-peripherals-dev</td><td>&ge; 1.2.3</td></tr>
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

[logo_idas]: https://github.com/roadnarrows-robotics/hekateros/wiki/images/ArtemisionZeusIdas256.png
[logo_jasius]: https://github.com/roadnarrows-robotics/hekateros/wiki/images/ArtemisionZeusJasius256.png
[logo_epimedes]: https://github.com/roadnarrows-robotics/hekateros/wiki/images/ArtemisionZeusEpimedes256.png
[logo_idas_sm]: https://github.com/roadnarrows-robotics/hekateros/wiki/images/ArtemisionZeusIdas128.png
[logo_jasius_sm]: https://github.com/roadnarrows-robotics/hekateros/wiki/images/ArtemisionZeusJasius128.png
[logo_epimedes_sm]: https://github.com/roadnarrows-robotics/hekateros/wiki/images/ArtemisionZeusEpimedes128.png
