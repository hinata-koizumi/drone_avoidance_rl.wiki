# CI / テスト

GitHub Actions で以下を自動実行します。

1. `docker compose up` で **ヘッドレス PX4 + ブリッジ + RL 環境を起動**  
2. `pytest` により  
   * `/drone/state` が 5 通以上  
   * `/servo/fan*_tilt` が 4 通以上  
   * `/drone/outer_motor_pwm` が 4 通以上  
   publish されることを検証  
3. ワークフロー定義は `.drone.github/workflows/ci.yml` にあります。
