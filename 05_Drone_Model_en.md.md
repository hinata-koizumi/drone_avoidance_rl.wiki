# Drone SDF Model

```text
custom_model/drone_model/
├── model.config
└── model.sdf   (SDF 1.6)
```

## Highlights
1. **Hexagonal `base_link`** – mass 0.95 kg (with reference comment)  
2. **4 outer rotors** – controlled via `libgz_motor_model.so` plugin, mapped to PX4 mixer ch 0–3  
3. **2 inner duct fans** – ±30° `revolute` joint with a JointController plugin  
4. **Airframe `4500_my_drone.json`** – assigns ch 0–1 to variable‑thrust servos via `SERVO*_FUNCTION=94/95`  

Autospawning in Gazebo is triggered by `entrypoint-simulator.sh`, which calls the `/world/empty/create` service.
