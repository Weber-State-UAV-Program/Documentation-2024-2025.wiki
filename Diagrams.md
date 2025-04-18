# System Overview

![DroneROS (1)](https://github.com/user-attachments/assets/e6eed109-5385-4776-a152-0c27e8859ea4)

As the diagram illustrates, the system uses a Cube Pilot Orange Cube as the flight controller (FC). The FC handles low level control and stabilization of the drone as well as directly interfacing with some of the drones peripheral sensors. 

The on-board raspberry pi acts as a companion computer to assist the flight computer with more complex in flight tasks (such as precision landing). It uses Ubuntu Linux 22.04 to facilitate the ROS2 Humble network, in which control and behavioral algorithms are implemented. Communication between the Co-Computer (PI) and the Flight Computer (Orange Cube) is over a high-rate UART connection between the two. 

Communication and control from the base station to the drone is done entirely using a MAVLink connection over UART. We utilize the MAVLink module within PX4 Autopilot firmware to generate these messages from the Flight Computer, which are then send to the mLRS LoRa module over UART and broadcasted over LoRa at 915 MHz to then be received by the base station. 
