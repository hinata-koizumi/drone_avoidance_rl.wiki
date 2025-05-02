# Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `docker compose` shows **“Additional property profiles is not allowed”** | Using Docker Compose v1 | Upgrade to Docker Compose v2 (`docker compose version`) |
| PX4 reports a **mixer error** | `SERVO*_FUNCTION` / `SYS_AUTOSTART` mismatch | Check pairing between `4500_my_drone.json` and `SYS_AUTOSTART` |
| Training diverges to NaN | Bridge publishes NaN packets | Verify NaN guards in `state_bridge` / `command_bridge` |
| Drone does not spawn in Gazebo | Wrong `model.sdf` path | Check `MODEL_PATH` and file placement |

Run the CI tests (`tests/*.py`) locally for a minimal topic‑connectivity check.
