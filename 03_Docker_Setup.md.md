# Docker セットアップ

## イメージ階層
```
base (Ubuntu 22.04, ROS2 Humble, Ignition Fortress) ← px4-ros2-base  
  ↳ **px4-simulator** (PX4 v1.15 + motor plugin)  
  ↳ **px4-bridge** (ros_ign_bridge + 各ノード)  
  ↳ **rl-agent** (Python venv, Gymnasium, Stable‑Baselines3)  
```

<details>
<summary>主要 Dockerfile</summary>

* `docker/px4-ros2-base/Dockerfile.base` – 固定 Ubuntu スナップショット・ROS2 基盤  
* `docker/px4-simulator/Dockerfile.simulator` – PX4 ビルド + Ignition 用 motor plugin 追加  
* `docker/px4-bridge/Dockerfile.bridge` – state/command/angle/outer_motor 各ブリッジをビルド  
* `docker/rl-agent/Dockerfile.agent` – Python 依存をロックファイルでインストール  

</details>

## 主要オプション

| 変数 | 既定値 | 説明 |
|------|-------|------|
| `SYS_AUTOSTART` | 4500 | PX4 カスタム airframe ID |
| `MODEL_PATH` | `/models/drone_model` | Gazebo に挿入する SDF への絶対パス |
| `HEADLESS` | `1` | 0 にすると GUI レンダリング有効 |

`docker compose --profile gpu` を使用すると Apple Silicon の Metal‑MPS backend が自動判定され、`train_agent.py` 内で `torch.backends.mps.is_available()` が true なら GPU 推論が有効化されます。
