# mLRS
This project initially made use of the AT Command firmware that comes flashed on the integrated STM32 MCU for the SeeedStudio LoRa-E5-HF chip. When reading documentation for this chip it may mention this AT Command firmware. This is no longer applicable as we have re-flashed both the Base Station and Purple Drone LoRa hardware with updated mLRS Firmware. Information on the mLRS project can be found [here](https://github.com/olliw42/mLRS-docu) 

For more specific information on using the mLRS firmware with the SeeedStudio LoRa-E5-HF chip see the documentation [here](https://github.com/olliw42/mLRS-docu/blob/main/docs/SEEEDSTUDIO_WIO_E5.md). This documentation discusses using the Wio-E5 development board, which is a lightweight development board for the LoRa-E5-HF chip, however it is applicable to the daughter board on the Base Station as well. 

## Hardware Changes

In order to facilitate mLRS using the current hardware on the drone we had to re-map the UART connections used by the mLRS firmware. Information on re-mapping UARTs can be found [here](https://github.com/olliw42/mLRS-docu/blob/main/docs/CUSTOM_BOARDS_TARGETS.md) and instructions for building mLRS from source can be found [here](https://github.com/olliw42/mLRS-docu/blob/main/docs/STM32_DEVELOPMENT.md) The new UART connection is as follows. 

![image](https://github.com/user-attachments/assets/1623316e-fd4a-4765-b3e6-688119b066e9)

|Pin|Purpose|
|---|-------|
|PB7| RX|
|PB6| TX|

This is the serial connection used to facilitate the MAVLink connection between the FC and the LoRa chip on the drone. The KiCAD files for the drone can be downloaded [here](https://github.com/Weber-State-UAV-Program/ARG-Drone-2024-2025/tree/main/pcb-design-jack/pcb-design-jack/PDB).

## Base Station LoRa

The UARTs on the Base Station LoRa were not re-mapped. The serial MAVLink data comes from the following UART Pins. The full KiCAD folder for the base station LoRa can be found [here](https://github.com/Weber-State-UAV-Program/ARG-Drone-2024-2025/tree/main/pcb-design-jack/pcb-design-jack/basestation_pdb/basestation_lora/basestation_lora).

|Pin|Purpose|
|---|-------|
|PA3| RX|
|PA2| TX|
<img width="930" alt="basestation_lora" src="https://github.com/user-attachments/assets/d8a8fff2-65b0-4073-8b35-296fee4ca8a7" />

![IMG_2196](https://github.com/user-attachments/assets/bbf9fec2-944c-41b0-8faf-bd0b8fa1abed)



On the Base Station side, we take that MAVLink stream coming from the mLRS LoRa device, and use an ESP32 to broadcast it over UDP to the Base Station Network. Information about this can be found [here](https://github.com/olliw42/mLRS-docu/blob/main/docs/WIRELESS_BRIDGE.md). The ESP32 sketch configured for used with the Base Station Wifi network can be found [here](https://github.com/Weber-State-UAV-Program/ARG-Drone-2024-2025/tree/main/ESP32%20Sketch/mlrs-wireless-bridge)