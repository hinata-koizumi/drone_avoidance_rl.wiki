# drone_avoidance_rl – 概要

この Wiki は **PX4 × ROS 2 × 強化学習** を Docker 1 コマンドで再現できる最小構成リポジトリ *drone_avoidance_rl* の使い方をまとめたものです。  
まずはクイックスタートで環境を起動し、詳細は各ページを参照してください。

## 目次
1. [システム構成](./Architecture.md)  
2. [Docker セットアップ](./Docker_Setup.md)  
3. [ROS 2 ブリッジノード](./ROS2_Bridge.md)  
4. [ドローン SDF モデル](./Drone_Model.md)  
5. [強化学習エージェント](./Reinforcement_Learning.md)  
6. [CI / テスト](./Continuous_Integration.md)  
7. [カスタマイズ手順](./Customization.md)  
8. [トラブルシューティング](./Troubleshooting.md)  
9. [ライセンス](./Licensing.md)

## クイックスタート
1. **取得 & 移動**
   ```bash
   git clone https://github.com/<your‑name>/drone_avoidance_rl.git
   cd drone_avoidance_rl
   ```
2. **（任意）独自モデルを配置** – `custom_model/` と `custom_airframes/` へコピー  
3. **Docker Desktop 起動**（Apple Silicon は buildx の arm64 ビルダーを有効化）  
4. **UDP 14556 / 11345 をホスト↔コンテナ転送**  
5. **ビルド & 起動**
   ```bash
   docker compose --profile cpu up -d --build
   # M‑series GPU を使いたい場合は --profile gpu
   ```
6. **ログ確認 & 停止**
   ```bash
   docker compose logs -f
   docker compose down
   ```

> 詳細なオプションは [Docker セットアップ](./Docker_Setup.md) を参照してください。
