# System Architecture

```mermaid
graph TD
    PX4-SITL["px4-simulator<br/>Ignition Gazebo<br/>PX4 SITL+RTPS"] -->|RTPS| PX4-Bridge
    PX4-Bridge["px4-bridge<br/>micrortps_agent<br/>ROS 2 Bridge Nodes"] -->|ROS 2 Topics| RL-Agent
    subgraph Docker Compose
        PX4-SITL
        PX4-Bridge
        RL-Agent["rl-agent<br/>Gymnasium&nbsp;+ SAC"]
    end
```

## Containers

| Service | Role | Depends on | Ports |
|---------|------|------------|-------|
| `px4-simulator` | Runs PX4-SITL on Ignition Fortress | – | 14556/udp (MAVLink)<br>11345/udp (RTPS) |
| `px4-bridge` | RTPS ↔ ROS 2 ↔ Ignition bridge & utility nodes | `px4-simulator` | – |
| `rl-agent` | Gym environment + SAC training | `px4-bridge` | – |

> Container definitions live in `docker/docker-compose.yml`.
