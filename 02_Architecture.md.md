# システム構成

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

## コンテナ一覧

| サービス | 主な役割 | 依存関係 | ポート |
|----------|---------|----------|--------|
| `px4-simulator` | Ignition Fortress 上で PX4-SITL を実行 | – | 14556/udp (MAVLink)<br>11345/udp (RTPS) |
| `px4-bridge` | RTPS ↔ ROS 2 ↔ Ignition ブリッジ & 各種ノード | `px4-simulator` | – |
| `rl-agent` | Gym 環境 + SAC で学習 | `px4-bridge` | – |

> コンテナ定義は `docker/docker-compose.yml` を参照してください。
