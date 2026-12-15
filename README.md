# ROS 2 Vacuum Robot Simulation

A simulated vacuum-cleaning robot in Gazebo that reads a LiDAR scan and turns away from obstacles.

> This is a fork of [Kri311/ros2-vacuum-robot-simulation](https://github.com/Kri311/ros2-vacuum-robot-simulation), where the project was developed.

## How it works

```mermaid
flowchart LR
    G[Gazebo Harmonic] -->|/scan| B[ros_gz bridge] --> N[avoidance.py]
    N -->|/cmd_vel| B --> G
```

The node checks the front section of each scan. If anything is closer than 0.6 m, the robot stops and turns. Otherwise it drives forward.

## Requirements

- ROS 2 Jazzy Jalisco
- Gazebo Harmonic

## Build and run

```bash
colcon build --packages-select vacuum_robot_sim
source install/setup.bash

# Start Gazebo, spawn the robot and set up the bridge
ros2 launch vacuum_robot_sim sim.launch.py

# In a second terminal, start obstacle avoidance
source install/setup.bash
ros2 run vacuum_robot_sim avoidance.py
```

## Status

Milestone 1, environment setup and obstacle avoidance, is the current stage.
