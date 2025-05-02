# Reinforcement Learning Agent

* **Environment class**: `DroneSimEnv` (`gym_env.py`)  
* **Algorithm**: SAC (`stable-baselines3==2.3.0`)  
* **Observation space** – 15 dimensions  
  ```
  [roll, pitch, yaw,
   pos_x, pos_y, pos_z,
   vel_x, vel_y, vel_z,
   angvel_x, angvel_y, angvel_z,
   wind_x, wind_y, wind_z]
  ```
* **Action space** – 4 dimensions  
  ```
  throttle1 ∈ [0,1], angle1 ∈ [‑30°,30°],
  throttle2 ∈ [0,1], angle2 ∈ [‑30°,30°]
  ```
* **Reward function**  
  \[
    r = w_\mathrm{ori}\|	heta\| + w_\mathrm{pos}\|p\| + w_\mathrm{smooth}\|a_t - a_{t-1}\|
  \]
  Coefficients can be overridden via `REWARD_ORI/POS/SMOOTH` environment variables. Default: `‑1, ‑1, ‑0.02`.

## Training Job
`train_agent.py` traps SIGTERM to save checkpoints and auto‑detects GPU / Apple MPS / CPU.  
Runs for 1 million steps with periodic checkpointing.
