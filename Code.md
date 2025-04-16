# ROS Packages
All our code is built and run using package structures in ROS. There is one for the Base Station (arg_basestation_pkg), the Drone (arg_drone_pkg), and some custom interface messages (arg_interfaces) that are used for both the Drone and Base Station. The following sections are links to the files or folders containing the code pertinent to this year's project.

## arg_basestation_pkg
[base_exec.py](/Weber-State-UAV-Program/ARG-Drone-2024-2025/blob/main/arg_workspace_2024/src/arg_basestation_pkg/arg_basestation_pkg/base_exec.py)\
[io_controller.py](/Weber-State-UAV-Program/ARG-Drone-2024-2025/blob/main/arg_workspace_2024/src/arg_basestation_pkg/arg_basestation_pkg/io_controller.py)\
[solar_node.py](/Weber-State-UAV-Program/ARG-Drone-2024-2025/blob/main/arg_workspace_2024/src/arg_basestation_pkg/arg_basestation_pkg/solar_node.py)\
[basestation_adc_node.py](/Weber-State-UAV-Program/ARG-Drone-2024-2025/blob/main/arg_workspace_2024/src/arg_basestation_pkg/arg_basestation_pkg/basestation_adc_node.py)\
[launch.py](/Weber-State-UAV-Program/ARG-Drone-2024-2025/blob/main/arg_workspace_2024/src/arg_basestation_pkg/launch/launch.py)\
[parameters.yaml](/Weber-State-UAV-Program/ARG-Drone-2024-2025/blob/main/arg_workspace_2024/src/arg_basestation_pkg/config/parameters.yaml)\
[CMakeLists.txt](/Weber-State-UAV-Program/ARG-Drone-2024-2025/blob/main/arg_workspace_2024/src/arg_basestation_pkg/CMakeLists.txt)\
[package.xml](/Weber-State-UAV-Program/ARG-Drone-2024-2025/blob/main/arg_workspace_2024/src/arg_basestation_pkg/package.xml)

## arg_drone_pkg
[mode_executor.cpp](/Weber-State-UAV-Program/ARG-Drone-2024-2025/blob/main/arg_workspace_2024/src/arg_drone_pkg/src/mode_executor.cpp)\
[precision_land.cpp](/Weber-State-UAV-Program/ARG-Drone-2024-2025/blob/main/arg_workspace_2024/src/arg_drone_pkg/src/precision_land.cpp)\
[transform_broadcaster.cpp](/Weber-State-UAV-Program/ARG-Drone-2024-2025/blob/main/arg_workspace_2024/src/arg_drone_pkg/src/transform_broadcaster.cpp)\
[lidar_telemetry.cpp](/Weber-State-UAV-Program/ARG-Drone-2024-2025/blob/main/arg_workspace_2024/src/arg_drone_pkg/src/lidar_telemetry.cpp)\
[battery_publisher.cpp](/Weber-State-UAV-Program/ARG-Drone-2024-2025/blob/main/arg_workspace_2024/src/arg_drone_pkg/src/battery_publisher.cpp)\
[door_bridge_local.cpp](/Weber-State-UAV-Program/ARG-Drone-2024-2025/blob/main/arg_workspace_2024/src/arg_drone_pkg/src/door_bridge_local.cpp)\
[door_bridge_non_local.cpp](/Weber-State-UAV-Program/ARG-Drone-2024-2025/blob/main/arg_workspace_2024/src/arg_drone_pkg/src/door_bridge_non_local.cpp)\
[door_open_mode.cpp](/Weber-State-UAV-Program/ARG-Drone-2024-2025/blob/main/arg_workspace_2024/src/arg_drone_pkg/src/door_open_mode.cpp)\
[door_close_mode.cpp](/Weber-State-UAV-Program/ARG-Drone-2024-2025/blob/main/arg_workspace_2024/src/arg_drone_pkg/src/door_close_mode.cpp)\
[Include Files](/Weber-State-UAV-Program/ARG-Drone-2024-2025/tree/main/arg_workspace_2024/src/arg_drone_pkg/include/arg_drone_pkg)\
[Launch Files](/Weber-State-UAV-Program/ARG-Drone-2024-2025/tree/main/arg_workspace_2024/src/arg_drone_pkg/launch)\
[Config Files](/Weber-State-UAV-Program/ARG-Drone-2024-2025/tree/main/arg_workspace_2024/src/arg_drone_pkg/cfg)\
[CMakeLists.txt](/Weber-State-UAV-Program/ARG-Drone-2024-2025/blob/main/arg_workspace_2024/src/arg_drone_pkg/CMakeLists.txt)\
[package.xml](/Weber-State-UAV-Program/ARG-Drone-2024-2025/blob/main/arg_workspace_2024/src/arg_drone_pkg/package.xml)\
[Additional Python Files](/Weber-State-UAV-Program/ARG-Drone-2024-2025/tree/main/arg_workspace_2024/src/arg_drone_pkg/arg_drone_pkg)

## arg_interfaces
[Custom Message Types](/Weber-State-UAV-Program/ARG-Drone-2024-2025/tree/main/arg_workspace_2024/src/arg_interfaces/msg)\
[CMakeLists.txt](/Weber-State-UAV-Program/ARG-Drone-2024-2025/blob/main/arg_workspace_2024/src/arg_interfaces/CMakeLists.txt)\
[package.xml](/Weber-State-UAV-Program/ARG-Drone-2024-2025/blob/main/arg_workspace_2024/src/arg_interfaces/package.xml)