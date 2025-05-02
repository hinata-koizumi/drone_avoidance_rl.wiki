# Customization Guide

| Goal | Steps |
|------|-------|
| **Replace the drone model** | Add your SDF folder under `custom_model/` and set the `MODEL_PATH` env variable |
| **Change PX4 parameters** | Edit `custom_airframes/4500_xxx.json` and switch `SYS_AUTOSTART` to the new ID |
| **Tune reward coefficients** | Pass `REWARD_POS`, etc., as env vars before `docker compose up` |
| **Switch headless / GUI** | Set `HEADLESS=0` to enable GUI (Ignition window) |

> Re‑run `docker compose down` followed by `up --build` after each change.
