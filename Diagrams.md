# System Overview Diagram

![image](https://github.com/user-attachments/assets/1581869a-da74-4b44-b805-244e2c7ce2f6)

As the diagram illustrates, the system uses a Cube Pilot Orange Cube as the flight controller (FC). The FC handles low level control and stabilization of the drone as well as directly interfacing with some of the drones peripheral sensors. 

The on-board raspberry pi acts as a companion computer to assist the flight computer with more complex in flight tasks (such as precision landing). It uses Ubuntu Linux 22.04 to facilitate the ROS2 Humble network, in which control and behavioral algorithms are implemented. Communication between the Co-Computer (PI) and the Flight Computer (Orange Cube) is over a high-rate UART connection between the two. On the FC side, a uXRCE-DDS Agent runs on boot, this agent, in conjunction with the uXRCE-DDS Client that runs on the PI, allow all topics used in the internal uORB network on the flight computer to be seen as ROS2 topics on the raspberry pi. We communicate between PX4 Autopilot and ROS2 by publishing and subscribing to these topics. See more about this bridge here. 

Communication and control from the base station to the drone is done entirely using a MAVLink connection over UART. We utilize the MAVLink module within PX4 Autopilot firmware to generate these messages from the Flight Computer, which are then sent to the mLRS LoRa module over UART and broadcasted over LoRa at 915 MHz to then be received by the base station. 

# Executive Mode Executor FSM Diagram

![image](https://github.com/user-attachments/assets/27373ba8-b4c4-47f2-81e8-97135f588774)

This FSM diagram illustrates the programmed behavior of the drone as dictated by the Executive Mode Executor, implemented in [mode_executor.cpp](https://github.com/Weber-State-UAV-Program/ARG-Drone-2024-2025/blob/main/arg_workspace_2024/src/arg_drone_pkg/src/mode_executor.cpp). 

# Frame Transforms 

![Frames drawio](https://github.com/user-attachments/assets/ce284bc9-bb08-487a-bd8d-31108703bfef)

This diagram illustrates the different coordinate frames that are tracked within the system. 

# Frame Transform Tree

![TFTree](https://github.com/user-attachments/assets/5ebc088f-89fe-465c-a35e-555a83d922e4)

This diagram illustrates the coordinate frames and how they relate to each other. 

# Landing Node Flow Diagram

![LandingSimplified drawio](https://github.com/user-attachments/assets/1c49cb36-cc32-4561-9b8b-0fcd14c3c1b1)

This diagram shows the flow of logic as implemented in [precision_land.cpp](https://github.com/Weber-State-UAV-Program/ARG-Drone-2024-2025/blob/main/arg_workspace_2024/src/arg_drone_pkg/src/precision_land.cpp)

# PI Control Loop
<img width="721" alt="PI_controller" src="https://github.com/user-attachments/assets/82607ed4-9745-4b55-9747-f9b8cba0c7db" />

We use the above PI control loop in order to help the drone precisely self-center over the AprilTags as it goes through each state of the Precision Landing Mode. The finalized gains that were chosen for the P and I components are 1.2 and 0.05, respectively. 

# IR Illumination Flow Diagram
![LattePanda_IR_SM drawio](https://github.com/user-attachments/assets/86fdc7f9-df87-4822-9bf2-2888e5293a6d)

This diagram illustrates what conditions need to be met to control the PWM value sent to the AprilTags from the base station. This is implemented using two ROS nodes [base_exec](https://github.com/Weber-State-UAV-Program/ARG-Drone-2024-2025/blob/main/arg_workspace_2024/src/arg_basestation_pkg/arg_basestation_pkg/base_exec.py) and [io_controller](https://github.com/Weber-State-UAV-Program/ARG-Drone-2024-2025/blob/main/arg_workspace_2024/src/arg_basestation_pkg/arg_basestation_pkg/io_controller.py).

# Base Station Doors State Machine
![doors_SM drawio](https://github.com/user-attachments/assets/b742a786-c64c-44cf-b564-8a3e9c5bad5e)

This diagram represents the state machine logic used to open and close the doors of the base station. More details can be found [here](/Weber-State-UAV-Program/Documentation-2024-2025/wiki/Base-Station-ROS-Network#opening-and-closing-the-doors).
