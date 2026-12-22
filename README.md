# Autonomous Floor Cleaning Robot (ROS 2)

ROS 2 Humble workspace and web dashboard for an autonomous floor cleaning robot, built as a university capstone project. A Raspberry Pi 4B runs ROS 2, an Arduino Mega 2560 reads the sensors and drives the motors, and an SLLIDAR A1M8 provides 360° scans for mapping and navigation.

## Hardware

- Raspberry Pi 4B (4 GB) running ROS 2 Humble
- Arduino Mega 2560 as the sensor and motor bridge over serial
- SLLIDAR A1M8 360° LiDAR
- 5x HC-SR04 ultrasonic sensors, 4x IR obstacle sensors, 4x IR stair (cliff) sensors
- 2x wheel encoders for odometry
- 2x BTS7960 motor drivers
- E-stop and safety switches

Pin mapping and the sensor-to-topic map are in [docs/CLEANING_ROBOT_HARDWARE_MAP.md](docs/CLEANING_ROBOT_HARDWARE_MAP.md).

## What's in the repo

| Path | Contents |
|------|----------|
| `src/robot_sensors/robot_sensors/` | ROS 2 nodes: multi-sensor serial bridge, motor controller, wheel odometry, obstacle avoidance, keyboard teleop |
| `src/robot_sensors/launch/` | Launch files for sensors, odometry, SLAM, Nav2 and the full system |
| `src/robot_sensors/config/` | EKF, SLAM Toolbox, Nav2 and RViz configuration |
| `src/robot_sensors/urdf/` | Robot description |
| `src/robot_sensors/arduino/` | Arduino Mega firmware (PlatformIO): multi-sensor bridge, motor and switch tests |
| `robot-dashboard/` | React + TypeScript + Vite dashboard that talks to ROS 2 over rosbridge for monitoring and manual control |
| `docs/` | System guide, quick start, autonomous control guide, topic audit |
| `*.sh` | Bring-up, hardware check, mapping and Arduino upload scripts |

## Quick start

The LiDAR driver comes from Slamtec's [sllidar_ros2](https://github.com/Slamtec/sllidar_ros2). Clone it into `src/` before building:

```bash
cd ~/clean_ws/src
git clone https://github.com/Slamtec/sllidar_ros2.git
cd ~/clean_ws
colcon build --symlink-install
source install/setup.bash
./start_industry_grade.sh
```

Dashboard:

```bash
cd robot-dashboard
npm install
npm run dev -- --host <robot-ip> --port 3000
```

More detail in [docs/QUICK_START.md](docs/QUICK_START.md) and [docs/ROBOT_SYSTEM_GUIDE.md](docs/ROBOT_SYSTEM_GUIDE.md).

## Stack

ROS 2 Humble, SLAM Toolbox, Nav2, robot_localization (EKF), Python, C++ (Arduino), React, TypeScript, Vite, Tailwind CSS.
