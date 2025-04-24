
<img src="https://github.com/user-attachments/assets/739432da-4de1-4690-8c8e-5091df422ecd" width="300">

The flight stack firmware running on the Orange Cube Flight Computer is PX4-Autopilot. This firmware facilitates many of the autonomous functions, as well as low level control and in flight stabilization of the drone. It requires extensive configuration for use in this project. Documentation for this open source project can be found [here](https://docs.px4.io/v1.15/en/)

>**NOTE:** It is HIGHLY recommended that you read through the [basic concepts](https://docs.px4.io/main/en/getting_started/px4_basic_concepts.html) as well as the [ROS2 User Guide](https://docs.px4.io/v1.15/en/ros2/user_guide.html) to get a fundamental understanding of PX4 and using it with ROS2. 


> [!WARNING]
> This project uses v1.15.3 of the PX4-Autopilot software. PX4 is under consistent and heavy development, especially the ROS2 interface side. Ye be warned.

## Flashing the Firmware

1. Launch QGroundControl 
2. Click the top left icon > Vehicle Setup
3. Click Firmware
4. Plug the Orange Cube Plus into a computer using the micro-USB port on the side
5. Select PX4 Pro from the list of options and confirm

>**INFO** More information on updating the firmware can be found [here](https://docs.px4.io/main/en/config/firmware.html)

## Calibration
Calibration of the IMUs, Compass, Gyroscopes is periodically necessary. Any time the drone is set up in a new location, and it is good practice to periodically perform a full calibration. To calibrate the sensor, follow the calibration steps listed for each 

- [Compass Calibration](https://docs.px4.io/main/en/config/compass.html#complete-calibration)
- [Accelerometer Calibration](https://docs.px4.io/main/en/config/accelerometer.html)
- [Gyroscope Calibration](https://docs.px4.io/main/en/config/gyroscope.html)
- [Level Horizon Calibration](https://docs.px4.io/main/en/config/level_horizon_calibration.html)
- [ESC Calibration](https://docs.px4.io/main/en/advanced_config/esc_calibration.html)

A full list of setup and configuration can be found [here](https://docs.px4.io/main/en/config/)


## Configuration

PX4 Configuration parameters can be set from the QGroundControl `Parameters` page within Vehicle Setup. [Here](https://docs.px4.io/main/en/advanced_config/parameter_reference.html) is a list of the full parameter refrence for PX4. Listed below are all of the parameters that were updated for this project. 

|Parameter|Value|Default Value|Description|
|---------|-----|-------------|-----------|
