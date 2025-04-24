The uXRCE-DDS bridge allows all uORB topics (within the [reference](https://github.com/PX4/PX4-Autopilot/blob/main/src/modules/uxrce_dds_client/dds_topics.yaml)) used within PX4 to be available as ROS2 Topics. However, knowing which topic to publish to, and what to publish to reliably control the drone can be quite convoluted without a solid understanding of the underlying PX4 firmware. Thus we are using the ROS2-PX4 interface library to abstract some of this. 

- [ROS2-PX4 Interface Library Github](https://github.com/Auterion/px4-ros2-interface-lib)
- [ROS2-PX$ Interface Documentation](https://docs.px4.io/main/en/ros2/px4_ros2_interface_lib.html)

>[!WARNING]
>This library is very novel and still under active development. The version of this library used in this project is based on PX4 v1.15 and may not work with other versions. 

The following is a conceptual overview of how the ROS2-PX4 Control interface modes and mode executors interact with PX4

![image](https://github.com/user-attachments/assets/6815c803-ae24-4871-bf70-e25108efe82a)

>**INFO:** More information on the control interface specifically can be found [here](https://docs.px4.io/main/en/ros2/px4_ros2_control_interface.html)