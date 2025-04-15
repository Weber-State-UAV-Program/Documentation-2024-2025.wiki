# Threshold Deliverables (Requirements)
* The Drone shall detect an April Tag from 5 meters above it
* The Drone shall enter an autonomous landing state when an April Tag is
* detected, and landing is initiated
* The Drone shall self-center over an April Tag as it descends
* The Drone shall incorporate downward facing LiDAR to determine its altitude
* The Drone shall use altitude measurements from LiDAR to descend
* The April Tag shall be Illuminated by IR light when within 20 meters of the Drone
* The Drone shall communicate its intent to land over Lora within a 500 meter radius
* The Drone shall accept a command to initiate landing over Lora within a 500 meter radius
* IR Illumination system shall consist of IR emitter(s) and a custom PCB that will:
  * Regulate power to the IR emitters
  * Accept a control signal to turn IR Illumination on/off
  * Host a phototransistor
* We shall deliver detailed documentation on our implementation of these requirements:
  * Including designs, communication standards, system schematics, and use instructions.

# Objective Deliverables (Intentions)
* The drone will detect an April Tag without visible light from 5 meters above
* The drone will be able to self-center over an April Tag without visible light as it descends
* The drone will relay status updates to the base station over LoRa within a 500m radius
* The IR illumination System will be integrated with the Base Station
* April Tag will be illuminated by IR light when the following conditions are met:
  * Light level at the April Tag is below a specified threshold
  * The drone has communicated its intent to land
  * The drone is within 20 meters of the April Tag
* The drone will land on an April Tag mounted on a surface of the Base Station

# Feature Deliverables (Should)
* The drone should autonomously land within the Base Station without making contact to the Base Station doors
* With and without visible light
* The drone should periodically relay the following data to the Base Station within a 500m radius:
  * Battery Life
  * Status
  * Position
    * Latitude, Longitude, Altitude