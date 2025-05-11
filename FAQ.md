# FAQ

## Q. Does it work on Apple Silicon (M1/M2)?
A. Yes, both arm64 and x86_64 are supported (depends on official binaries).

## Q. What if Gazebo hangs in CI?
A. Timeout/exit code monitoring is enabled. See troubleshooting.

## Q. How do I add a new drone model?
A. Copy your SDF to `custom_model/drone_model` and your airframe JSON to `custom_airframes/`.

## Q. How do I run only the RL agent?
A. See [Getting Started](Getting-Started) for docker compose profiles.