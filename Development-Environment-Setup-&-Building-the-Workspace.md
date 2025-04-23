
This page will go over how to set up the development environment for our ROS2 workspace. Setup includes installation of the PX4 Autopilot firmware, Installation of various packages. Downloading the codebase for the project, building it and running a simulation. 

## Pre-Requisites
* Ubuntu 22.04 
* ROS2 Humble Installed ([installation instructions](https://github.com/Weber-State-UAV-Program/Documentation-2024-2025/wiki/ROS2-Humble-Installation))

# Installing PX4 Autopilot

>  **NOTE** The version of PX4 Autopilot used for this project is V1.15.3. It is Very important that all development is done using the same version of PX4 that is intended to run on the flight hardware, otherwise unexpected behavior may occur. For the purposes of this documentation, everything related to PX4 is based on v1.15, documentation for this version of PX4 can be found [here](https://docs.px4.io/v1.15/en/)

Clone the PX4-Autopilot repository to your development machine, and navigate into the _PX4-Autopilot_ directory.
```bash
git clone https://github.com/PX4/PX4-Autopilot.git --recursive
cd PX4-Autopilot
```

This will clone the latest release branch of PX4, checkout v1.15.3. 

```bash
git checkout v1.15.3
```

Update submodules

```bash
make submodulesclean
```

Run the ubuntu.sh bash script to install everything.

```bash
bash ./Tools/setup/ubuntu.sh
```
>**IMPORTANT** At this point you must reboot the computer to finish installation

PX4 should now be installed. Ensure that it can be built and the simulation started by running:

```bash
make px4_sitl
```
The process should complete without errors. 




