# カスタマイズ手順

| やりたいこと | 手順 |
|-------------|------|
| **機体モデルを差し替えたい** | `custom_model/` に SDF フォルダを追加し、`MODEL_PATH` 環境変数でパスを指定 |
| **PX4 パラメータを変更したい** | `custom_airframes/4500_xxx.json` を編集し `SYS_AUTOSTART` で ID を切替 |
| **報酬関数係数を調整** | `docker compose` 起動前に `REWARD_POS` などを環境変数で渡す |
| **ヘッドレス／GUI 切替** | `HEADLESS=0` で GUI 有効化（Ignition 画面を開きたいとき） |

> いずれも `docker compose down` 後に再 `up --build` してください。
