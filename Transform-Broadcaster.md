The transform broadcaster node is responsible for publishing all relevant transform data to the `/tf` topic. The [precision landing] node uses this data in order to calculate a valid landing target. The transform tree is set up as follows

![image](https://github.com/user-attachments/assets/1876c2c0-9928-4058-9490-8ff96255efb8)
.

When we look up the transform of a landing target (based on the ID of the detected tag) the goal is to chain the transforms until we have the position and orientation of the landing target within the same local reference frame that the drone uses to navigate. This information comes from a subscription to the uXRCE-DDS Bridged FMU topic `/fmu/out/vehicle_local_position`. The orientation comes from the `/fmu/out/vehicle_attitude` topic. 

```c++
    position_subscription_ = this->create_subscription<px4_msgs::msg::VehicleLocalPosition>(
        "/fmu/out/vehicle_local_position",
        qos_profile,
        std::bind(&FramePublisher::handle_drone_position, this, std::placeholders::_1));

    orientation_subscription_ = this->create_subscription<px4_msgs::msg::VehicleAttitude>(
        "/fmu/out/vehicle_attitude",
        qos_profile,
        std::bind(&FramePublisher::handle_vehicle_attitude, this, std::placeholders::_1));
```

When this information is retrieved, the respecitive callbacks 