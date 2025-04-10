The base station hosts an onboard computer titled the LattePanda Delta 3. It manages door logic, processes sensor data in real time, and controls the status of the relays. For more details on the relays, see [2023-2024](/Weber-State-UAV-Program/Documentation-2024-2025/wiki/2023‐2024#base-station).

# Pinout Usage
The following displays the full pinout of the LattePanda Delta3 alongside the pins that are being used (colored in red) and for what 
purpose.

<img width="400" alt="lattepanda_full_pinout" src="https://github.com/user-attachments/assets/df9d9953-b9c1-4a66-8b37-5d52202b347b" />
<img width="400" alt="LattePanda_Pinout" src="https://github.com/user-attachments/assets/dd78bc72-ac59-4039-bedd-02ecc11efd64" />

# Running Nodes

The LattePanda runs a service on boot that does the following:\
`cd ARG-Drone-2024-2025/arg_workspace_2024`\
`ros2 launch arg_basestation_pkg launch.py` 

The service is located in the following folder: `/etc/systemd/system/ros_nodes_startup.service`

The launch file runs three nodes: 

1. [base_exec](/Weber-State-UAV-Program/Documentation-2024-2025/wiki/Base-Station-ROS-Network#base_exec) - The node that communicates the door status to the drone and calculates the distance from the drone to the base station.
2. [io_controller](/Weber-State-UAV-Program/Documentation-2024-2025/wiki/Base-Station-ROS-Network#io_controller) - This node controls all the pins on the LattePanda. It contains the state machine that dictates the doors opening and closing, controls the relay pins, and determines when it is too dark outside for the [AprilTags]() to be seen by the drone camera based on the data from the [Ambient Light Processing PCB]().
3. [solar_node](/Weber-State-UAV-Program/Documentation-2024-2025/wiki/Base-Station-ROS-Network#solar_node) - Basically just spits out a bunch of information from the charge controller inside the base station. It will not work unless the RS232 cable is connected to both the LattePanda and the charge controller. No data will display from the node if the solar panel is not connected to the cables attached to the base station.

> **INFO:**  There is no way to view the logs of the individual nodes running while running the service. If you want to see the logs live in the terminal, you need to stop the service `sudo systemctl stop ros_nodes_startup.service` and run the following commands in /ARG-Drone-2024-2025/arg_workspace_2024:\
> `colcon build`\
> `source install/setup.bash`\
> `ros2 launch arg_basestation_pkg launch.py`

# Opening and Closing the doors
If you want to open or close the doors, follow these steps:
1. Make sure the io_controller node is running.
2. Open a new terminal and navigate to /ARG-Drone-2024-2025/arg_workspace_2024.
3. Run this command to open the doors: `ros2 topic pub /base_exec/door_cmd arg_interfaces/DoorCmd "{cmd: 0}"`
4. To close the doors: `ros2 topic pub /base_exec/door_cmd arg_interfaces/DoorCmd "{cmd: 1}"`

# Auto Start on Power
Currently, the LattePanda is configured in the BIOS to turn on automatically when it gets power. It is able to do this through the RTC battery (CR927 3V). If that battery is drained, the LattePanda will not auto start when it gets power. According to the Official LattePanda Delta3 website, the battery is supposed to charge up when the LattePanda has power, but the battery was completely dead halfway through our senior project. We bought about 10 extra batteries in case this happens again, so the battery can be replaced. They should be located in one of the amazon boxes at our desk in the senior project room. Be careful not to flick off any components on the LattePanda PCB when replacing the battery.

>**Note:**  See the [LattePanda Delta3 Official Website](https://docs.lattepanda.com/content/3rd_delta_edition/io_playability/) for additional help.