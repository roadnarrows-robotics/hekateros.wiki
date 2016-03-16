# Robot Software Installation

**Target: Hekateros Embedded Robot**

The Hekateros platform is shipped pre-packaged with the requisite
software and configuration. So the following steps are only needed if:

A and (B or C) is TRUE

A. Your Hekateros hardware is version 2.0+.

B. Your apt repository source list and keys applied to the old RoadNarrows repository.

C. Your apt repository source list and keys is skrogged

##### Contents
* [**Official Repository**](https://github.com/roadnarrows-robotics/hekateros/wiki/#official_repository)
* [**Legacy Repository**](https://github.com/roadnarrows-robotics/hekateros/wiki/#legacy_repository)

---

## Official Repository
All commands below execute on target via a HDMI monitor, USB keyboard,
and USB mouse connected to the Hekateros or by an ssh window.


### Prerequisites
* Hekateros 2.x hardware version.
* Software upgrade requires Hekateros to have network connectivity and DNS services.

### &#9654; Step 1. Setup your keys
```bash
wget -O - http://distro.roadnarrows.com/distro.roadnarrows.key | sudo apt-key add -
```

### &#9654; Step 2. Setup your sources.list

#### 2.A Stable repository

``` bash
sudo sh -c "echo 'deb [arch=armhf] http://distro.roadnarrows.com/repo-stable trusty main' > /etc/apt/sources.list.d/rnr.sources.list" 
```

#### 2.B Unstable repository (Not Recommended)

``` bash
sudo sh -c "echo 'deb [arch=armhf] http://distro.roadnarrows.com/repo trusty unstable' > /etc/apt/sources.list.d/rnr.sources.list" 
```

### &#9654; Step 3. Apt Update

Update the apt cache
``` bash
sudo apt-get update
```

### &#9654; Step 4. Apt Install RNR SDKs
Install the required RoadNarrows packages
``` bash
sudo apt-get install rnr-hekateros-dev rnr-peripherals-dev
```

---

## Legacy Repositories
All commands below execute on target via the USB console port
or by an ssh window.

### Prerequisites
* Hekateros 1.x hardware version.
* Software upgrade requires Hekateros to have network connectivity and DNS services.

The RoadNarrows legacy repos. Only use for RoadNarrows robots with 
gumstix overo processors and Ubuntu 12.04 hosts.

### &#9654; Step 1. Setup your keys
```bash
wget -O - http://roadnarrows.com/packages.roadnarrows.key | sudo apt-key add -
```

### &#9654; Step 2. Setup your sources.list
Add the RoadNarrows repository to your list of apt-get sources
``` bash
sudo sh -c "echo 'deb [arch=amd64] http://roadnarrows.com/distro/apt precise main' > /etc/apt/sources.list.d/rnr.sources.list" 
```

### &#9654; Step 3. Apt Update

Update the apt cache
``` bash
sudo apt-get update
```

### &#9654; Step 4. Apt Install RNR SDKs
Install the required RoadNarrows packages
``` bash
sudo apt-get install rnr-hekateros-dev rnr-peripherals-dev
```
