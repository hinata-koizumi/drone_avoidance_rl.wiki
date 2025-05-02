# ROS 2 ブリッジノード

| パッケージ | ノード | 役割 | I/O |
|-----------|-------|------|-----|
| `state_bridge` | `state_bridge` | PX4 `VehicleOdometry` → `DroneState` 変換 | `/fmu/out/vehicle_odometry` → `/drone/state` |
| `command_bridge` | `command_bridge` | 内蔵ファン 2 基のスロットルを PX4 `ActuatorServos` ch 0–1 へ | `/drone/inner_propeller_cmd` → `/fmu/in/actuator_servos` |
| `angle_bridge` | `angle_bridge` | 可変プロペラ角度を Gazebo JointController へ | `/drone/inner_propeller_cmd` → `/servo/fan*_tilt` |
| `outer_motor_bridge` | `outer_motor_bridge` | 外周ロータ PWM を記録用トピックへ複写 | `/fmu/out/actuator_motors` → `/drone/outer_motor_pwm` |

## QoS とガード
* `state_bridge` は NaN 検出でフレームを破棄し、`scipy` が無い場合は独自クォータニオン→Euler 変換を使用します。  
* `command_bridge` / `angle_bridge` はレンジ外・NaN を排除し安全側に倒します。

ユニットテスト (`tests/*.py`) で各トピックが所定回数 publish されることを CI で検証しています。
