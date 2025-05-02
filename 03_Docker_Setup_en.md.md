# Docker Setup

## Image Hierarchy
```
base (Ubuntu 22.04, ROS2 Humble, Ignition Fortress) ← px4-ros2-base  
  ↳ **px4-simulator** (PX4 v1.15 + motor plugin)  
  ↳ **px4-bridge** (ros_ign_bridge + custom nodes)  
  ↳ **rl-agent** (Python venv, Gymnasium, Stable‑Baselines3)  
```

<details>
<summary>Main Dockerfiles</summary>

* `docker/px4-ros2-base/Dockerfile.base` – frozen Ubuntu snapshot + ROS2 base  
* `docker/px4-simulator/Dockerfile.simulator` – builds PX4 and adds the Ignition motor plugin  
* `docker/px4-bridge/Dockerfile.bridge` – builds state/command/angle/outer_motor bridges  
* `docker/rl-agent/Dockerfile.agent` – installs Python deps via lock file  

</details>

## Key Options

| Variable | Default | Description |
|----------|---------|-------------|
| `SYS_AUTOSTART` | 4500 | PX4 custom airframe ID |
| `MODEL_PATH` | `/models/drone_model` | Absolute path to the SDF that Gazebo should spawn |
| `HEADLESS` | `1` | Set to `0` to enable GUI rendering |

Running `docker compose --profile gpu` automatically detects the Metal‑MPS backend on Apple Silicon and enables GPU inference if `torch.backends.mps.is_available()` is true inside `train_agent.py`.
