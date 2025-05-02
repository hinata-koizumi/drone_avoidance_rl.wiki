# ドローン SDF モデル

```text
custom_model/drone_model/
├── model.config
└── model.sdf   (SDF 1.6)
```

## 構成ハイライト
1. **hexagonal base_link** – 質量 0.95 kg（コメントで基準値を明示）  
2. **外周 4 ロータ** – `libgz_motor_model.so` プラグインで PX4 mixer ch 0–3 と連携  
3. **内蔵ダクトファン 2 基** – ±30° の `revolute` ジョイント + JointController プラグイン  
4. **airframe 4500_my_drone.json** – `SERVO*_FUNCTION=94/95` で ch 0–1 を可変推力に割当て  

Gazebo での自動スポーンは `entrypoint-simulator.sh` の `/world/empty/create` サービス呼び出しで行います。
