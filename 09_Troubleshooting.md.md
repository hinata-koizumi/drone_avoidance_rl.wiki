# トラブルシューティング

| 症状 | 原因 | 対策 |
|------|------|------|
| `docker compose` で **“Additional property profiles is not allowed”** | Docker Compose v1 を使用している | `docker compose version` を確認し、v2 以上に更新 |
| PX4 が **mixer error** を出す | `SERVO*_FUNCTION` / `SYS_AUTOSTART` 不一致 | `4500_my_drone.json` と `SYS_AUTOSTART` のペアを確認 |
| 学習が NaN になる | ブリッジで NaN パケットが publish された | `state_bridge` / `command_bridge` の NaN ガードを確認 |
| Gazebo に機体が出ない | `model.sdf` のパスミス | `MODEL_PATH` とファイル配置を確認 |

CI テスト (`tests/*.py`) をローカルで実行すると最小限のトピック疎通を確認できます。
