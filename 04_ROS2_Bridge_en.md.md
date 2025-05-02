# ROS 2 Bridge Nodes

| Package | Node | Purpose | I/O |
|---------|------|---------|-----|
| `state_bridge` | `state_bridge` | Convert PX4 `VehicleOdometry` to `DroneState` | `/fmu/out/vehicle_odometry` → `/drone/state` |
| `command_bridge` | `command_bridge` | Send two inner fan throttles to PX4 `ActuatorServos` ch 0–1 | `/drone/inner_propeller_cmd` → `/fmu/in/actuator_servos` |
| `angle_bridge` | `angle_bridge` | Feed variable propeller angles to the Gazebo JointController | `/drone/inner_propeller_cmd` → `/servo/fan*_tilt` |
| `outer_motor_bridge` | `outer_motor_bridge` | Mirror outer rotor PWM to a logging topic | `/fmu/out/actuator_motors` → `/drone/outer_motor_pwm` |

## QoS & Safety Guards
* `state_bridge` discards frames containing NaN and falls back to a built‑in quaternion→Euler conversion if `scipy` is absent.  
* `command_bridge` / `angle_bridge` reject out‑of‑range or NaN values and clamp to safe defaults.

Unit tests (`tests/*.py`) verify that each topic publishes the expected number of messages as part of CI.
