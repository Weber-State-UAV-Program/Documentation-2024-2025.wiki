The precision landing custom mode is implemented using the ROS2-PX4 Interface Library. It is essentially a state machine with 5 main states as illustrated in the overall system FSM. 


![DroneStates drawio](https://github.com/user-attachments/assets/682c77e2-33b4-4f2e-b247-ce3a33bcebcc)

All code for the precision landing mode can be found in the `precision_land.cpp` file in the projects code repository [here](https://github.com/Weber-State-UAV-Program/ARG-Drone-2024-2025)

## Precision Landing States

### Going Home

The going home state is responsible to directing the drone to its recorded home position using the 'GoTo' setpoint types as supported by the ROS2-PX4 interface library. 

```c++
    case State::GoingHome: {
        // go to home position with RTL height, with heading as direction of travel
        const Eigen::Vector3f home_position{_vehicle_home_position->localPosition().x(), _vehicle_home_position->localPosition().y(), _rtl_z};
        const Eigen::Vector2f vehicle_to_target_xy = home_position.head(2) -_vehicle_local_position->positionNed().head(2);
        const float heading_target_rad = atan2f(vehicle_to_target_xy(1), vehicle_to_target_xy(0));

        if (vehicle_to_target_xy.norm() < 0.1f) 
        {
          // stop caring about heading (the arctangent becomes undefined)
          _goto_setpoint->update(home_position);
        } 
        else 
        {
          _goto_setpoint->update(home_position, heading_target_rad);
        }

        //If we have reached our reported home position, tags should be in frame.
        if (positionReached(home_position, _goto_position_reached_error_threshold, _goto_velocity_reached_error_threshold)) {
          _state = State::ApproachingTarget;
        }
      }
      break;
```

The home position is accessed using a shared pointer. It is essentially recorded as soon as the external mode is registered with the flight copmuter. The drone is considered to have reached the home position when the magnitude of the difference between the drones current position, and its home position is less than the threshold configured in `precision_land.yaml`