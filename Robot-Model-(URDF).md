# Robot Model

The robot model is described using URDF and Xacro files.

Main file:

description/robot.urdf.xacro

This file combines multiple components of the robot model.

---

## Robot Components

The robot includes:

- base_link
- left_wheel
- right_wheel
- lidar_link

Frame structure:

base_link
├── left_wheel_link
├── right_wheel_link
└── lidar_link

---

## Sensor

The robot is equipped with a 2D LiDAR sensor used for:

- SLAM mapping
- Localization
- Obstacle detection