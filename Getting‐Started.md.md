# Getting Started

## Prerequisites
- Docker Desktop 4.30+ (BuildKit enabled)
- 12GB+ RAM
- macOS 12+, Linux, Windows (WSL2)
- Apple Silicon (arm64) / x86_64 supported

## Quick Start
```bash
git clone https://github.com/yourname/drone_avoidance_rl.git
cd drone_avoidance_rl
git submodule update --init --recursive
docker compose --profile cpu up -d --build
```

## Customization
- See `src/gym_env.py` for reward weights.
- Edit `custom_airframes/` for PX4 params.
- Extend `DroneSimEnv._randomize_world()` for domain randomization.