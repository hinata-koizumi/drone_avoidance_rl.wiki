# 強化学習エージェント

* **環境クラス**: `DroneSimEnv`（`gym_env.py`）  
* **アルゴリズム**: SAC (`stable-baselines3==2.3.0`)  
* **観測** 15 次元  
  ```
  [roll, pitch, yaw,
   pos_x, pos_y, pos_z,
   vel_x, vel_y, vel_z,
   angvel_x, angvel_y, angvel_z,
   wind_x, wind_y, wind_z]
  ```
* **行動** 4 次元  
  ```
  throttle1 ∈ [0,1], angle1 ∈ [‑30°,30°],
  throttle2 ∈ [0,1], angle2 ∈ [‑30°,30°]
  ```
* **報酬関数**  
  \[
    r = w_\mathrm{ori}\|\theta\| + w_\mathrm{pos}\|p\| + w_\mathrm{smooth}\|a_t - a_{t-1}\|
  \]
  係数は環境変数 `REWARD_ORI/POS/SMOOTH` で上書き可。既定は `‑1, ‑1, ‑0.02`  

## 学習ジョブ
`train_agent.py` は SIGTERM 捕捉でチェックポイントを保存し、  
GPU / Apple MPS / CPU を自動判定します。合計 100 万ステップで自動保存。
