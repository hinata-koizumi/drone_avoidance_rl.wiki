# CI / Testing

GitHub Actions automatically performs the following:

1. `docker compose up` to launch the **headless PX4 + bridge + RL environment**  
2. Executes `pytest`, ensuring that  
   * `/drone/state` publishes ≥ 5 messages  
   * `/servo/fan*_tilt` publishes ≥ 4 messages  
   * `/drone/outer_motor_pwm` publishes ≥ 4 messages  
3. Workflow definition lives in `.drone.github/workflows/ci.yml`.
