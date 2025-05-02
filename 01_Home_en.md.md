# drone_avoidance_rl – Overview

This Wiki documents *drone_avoidance_rl*, a minimal reproducible repository that combines **PX4, ROS 2, and Reinforcement Learning** via a single Docker command.  
Begin with the Quick Start, then explore each page for deeper details.

## Table of Contents
1. [System Architecture](./Architecture_en.md)  
2. [Docker Setup](./Docker_Setup_en.md)  
3. [ROS 2 Bridge Nodes](./ROS2_Bridge_en.md)  
4. [Drone SDF Model](./Drone_Model_en.md)  
5. [Reinforcement Learning Agent](./Reinforcement_Learning_en.md)  
6. [CI / Testing](./Continuous_Integration_en.md)  
7. [Customization Guide](./Customization_en.md)  
8. [Troubleshooting](./Troubleshooting_en.md)  
9. [Licensing](./Licensing_en.md)

## Quick Start
1. **Clone & Move**
   ```bash
   git clone https://github.com/<your-name>/drone_avoidance_rl.git
   cd drone_avoidance_rl
   ```
2. **(Optional) Add your own model** – copy into `custom_model/` and `custom_airframes/`  
3. **Launch Docker Desktop** (on Apple Silicon, enable an arm64 buildx builder)  
4. **Forward UDP 14556 / 11345 between host and container**  
5. **Build & Launch**
   ```bash
   docker compose --profile cpu up -d --build
   # Use --profile gpu if you want the M‑series GPU backend
   ```
6. **Logs & Shutdown**
   ```bash
   docker compose logs -f
   docker compose down
   ```

> For detailed options, see [Docker Setup](./Docker_Setup_en.md).
