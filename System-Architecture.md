---


```markdown
# System Architecture

The robot system integrates several ROS2 components to enable simulation, mapping, localization, and navigation.

System workflow:

Navigation2
↓
cmd_vel
↓
diff_drive_controller
↓
Gazebo Simulation
↓
Robot Motion
↓
Sensors (LiDAR + Odometry)
↓
SLAM / Localization
↓
Map + Robot Pose

---

## Main Subsystems

The system consists of the following major subsystems:

1. Robot model (URDF)
2. Gazebo simulation
3. ros2_control motor controller
4. SLAM mapping
5. Localization
6. Navigation2 stack
7. Visualization in RViz
