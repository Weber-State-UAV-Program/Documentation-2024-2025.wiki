The base station hosts an onboard computer titled the LattePanda Delta 3. It manages door logic, processes sensor data in real time, and controls the status of the relays. For more details on the relays, see [2023-2024](/Weber-State-UAV-Program/Documentation-2024-2025/wiki/2023‐2024#base-station).

# Pinout Usage
The following displays the full pinout of the LattePanda Delta3 alongside the pins that are being used (colored in red) and for what 
purpose.

<img width="400" alt="lattepanda_full_pinout" src="https://github.com/user-attachments/assets/df9d9953-b9c1-4a66-8b37-5d52202b347b" />
<img width="400" alt="LattePanda_Pinout" src="https://github.com/user-attachments/assets/dd78bc72-ac59-4039-bedd-02ecc11efd64" />

The LattePanda runs a service on boot that does the following:

`cd ARG-Drone-2024-2025/arg_workspace_2024`

`ros2 launch arg_basestation_pkg launch.py` 

>**Note:**  See the [LattePanda Delta3 Official Website](https://docs.lattepanda.com/content/3rd_delta_edition/io_playability/) for additional help.