## Operating System (OS) — Ubuntu 20.04

This repository requires the use of Ubuntu 20.04 distribution of Linux for local installation.

- If you already have Ubuntu 20.04 (or a Linux distribution derived from Ubuntu 20.04), you can skip this section and continue with installing ROS.
- If you have a Linux-based OS other than Ubuntu 20.04 (with X/X11 Window System), you have an option to use Docker via Option 3.
- If you don't have any Linux distribution, please continue with either Option 1 or 2.

### Option 1 \[preferred\] — Install Ubuntu 20.04 alongside existing OS (dual-boot/multi-boot)

> Note that for this approach, you require an (empty) USB flash drive.

General instructions:

1. Download the ISO image for Ubuntu 20.04 (Desktop image)
   - [Download link](https://releases.ubuntu.com/focal)
2. Create a live USB of Ubuntu 20.04
   - To do this, you can use [balenaEtcher](https://www.balena.io/etcher) or other alternatives
3. Boot from live Ubuntu USB
   - Reboot, go into the boot menu and select the live USB with Ubuntu 20.04
4. Install Ubuntu alongside your current OS by following the (default) installation instructions
5. Boot into your new Ubuntu 20.04

For more details, you can follow one of many tutorials such as [random example 1](https://linuxconfig.org/how-to-install-ubuntu-20-04-alongside-windows-10-dual-boot) or [random example 2](https://medium.com/linuxforeveryone/how-to-install-ubuntu-20-04-and-dual-boot-alongside-windows-10-323a85271a73).

### Option 2 \[alternative\] — Create Ubuntu 20.04 as a virtual machine

> This option might result in some limitations with rendering Gazebo simulations. However, everything necessary should be functional.

These steps focus on [VMware Workstation Player](https://www.vmware.com/products/workstation-player.html) to configure your virtual machine (supported on Windows and Linux). However, you are free to use any other virtualisation software. Users of macOS can, for example, try [Parallels](https://www.parallels.com).

1. Download the ISO image for Ubuntu 20.04 (Desktop image)
   - [Download link](https://releases.ubuntu.com/focal)
2. Download software for the creation/running of virtual machines
   - Example: [VMware Workstation 16.2.4 Player for Windows or Linux](https://customerconnect.vmware.com/en/downloads/details?downloadGroup=WKST-PLAYER-1624&productId=1039&rPId=91446)
3. Install this software.
   - Free non-commercial option should work
4. Create a new virtual machine using the downloaded ISO image for Ubuntu 20.04.
   - Try to dedicate at least 20 GB of space.

### Option 3 \[alternative for users of other Linux distributions\] — Run everything in Docker container(s)

Follow the instruction under <https://github.com/snt-spacer/phantomx_pincher> | `Instructions/Installation/Option B – Docker`.

In short:

```bash
# Clone the repository
git clone https://github.com/snt-spacer/phantomx_pincher.git -b ros1
# Install Docker
bash phantomx_pincher/.docker/host/install_docker.bash
# Run a Docker container (a prebuilt image will be downloaded by default)
bash phantomx_pincher/.docker/run.bash
# If you want to edit local files persistently and run them inside Docker
bash phantomx_pincher/.docker/devel.bash
# If you want to build a new Docker image using your local changes
bash phantomx_pincher/.docker/build.bash
```

You can skip all other installation steps in this document and then go straight to using the software.

## ROS Noetic

Instructions are taken from <http://wiki.ros.org/noetic/Installation/Ubuntu>

1. Setup your keys

```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt update && sudo apt install curl
curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
```

2. Install ROS Noetic

```bash
sudo apt update && sudo apt install ros-noetic-desktop
```

3. Setup/source environment

```bash
echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

4. Install essentials for building packages

```bash
sudo apt install build-essential python3-catkin-tools python3-rosdep python3-rosinstall python3-rosinstall-generator python3-vcstool python3-wstool
```

5. Initialise `rosdep`

```bash
sudo rosdep init && rosdep update
```

## Gazebo Fortress

Instructions are taken from https://gazebosim.org/docs/fortress/install_ubuntu

1. Install essentials

```bash
sudo apt-get update && sudo apt-get install lsb-release wget gnupg
```

2. Setup your keys

```bash
sudo wget https://packages.osrfoundation.org/gazebo.gpg -O /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] http://packages.osrfoundation.org/gazebo/ubuntu-stable $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/gazebo-stable.list > /dev/null
```

3. Install ~Ignition~ Gazebo Fortress

```bash
sudo apt-get update && sudo apt-get install ignition-fortress
```

# PhantomX Pincher

You can follow the instruction directly under <https://github.com/snt-spacer/phantomx_pincher> | `Instructions/Installation/Option A – Local Installation`.

Below is an exact copy of these instructions for your convenience.

1. Clone the repository, import dependencies, install dependencies and build with [catkin tools](https://catkin-tools.readthedocs.io).

```bash
# Install essentials
sudo apt update && sudo apt install -y git python3-catkin-tools python3-vcstool
# Create a workspace
mkdir -p phantomx_pincher_ws/src && cd phantomx_pincher_ws
# Clone this repository into your favourite ROS workspace
git clone https://github.com/snt-spacer/phantomx_pincher.git -b ros1 src/phantomx_pincher
# Import dependencies
vcs import src < src/phantomx_pincher/phantomx_pincher.repos
# Specify which Gazebo version to use
export IGNITION_VERSION=fortress
# Install dependencies
rosdep install -y -r -i --rosdistro noetic --from-paths src
# Build
catkin build --cmake-args "-DCMAKE_BUILD_TYPE=Release"
```

2. Setup permissions for real robot

```bash
sudo cp src/phantomx_pincher/phantomx_pincher_control/udev/50-phantomx-pincher.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules && udevadm trigger
```

3. Setup/source environment

```bash
# Must be sourced in every terminal (or inside `~/.bashrc`)
source devel/local_setup.bash
```
