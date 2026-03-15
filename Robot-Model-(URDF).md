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
- caster_wheel
- imu_link
- lidar_link

Frame structure:

<img width="1688" height="317" alt="image" src="https://github.com/user-attachments/assets/8940984d-54a2-4811-a161-7b5f91826740" />

---

# View Robot Model

Run robot_state_publisher and rviz2 at /config/robot.rviz
```bash
ros2 launch robot_kmutnb rsp.launch.py
```
<img width="1858" height="1018" alt="image" src="https://github.com/user-attachments/assets/d8a0bdfa-a6d9-4d46-858f-34f4217c4b62" />
<img width="1858" height="1018" alt="image" src="https://github.com/user-attachments/assets/88a45dea-6099-427c-b7fd-07f44a586a39" />


## Sensor

The robot is equipped with a 2D LiDAR sensor used for:

- SLAM mapping
- Localization
- Obstacle detection