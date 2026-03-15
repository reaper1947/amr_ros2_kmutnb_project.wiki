# Localization

Localization determines the robot position within a known map.

This project uses AMCL.

Launch localization:
```bash
ros2 launch robot_kmutnb localization_launch.py
```
---

# Check pose

```bash
ros2 topic echo /amcl_pose

```

# Set Initial Pose
First open RViz.
Select:
2D Pose Estimate
Click on the map to set the robot initial pose.

## AMCL

AMCL uses:

- LiDAR scans
- Particle filter

to estimate robot pose.

Output topic:
```bash
/amcl_pose
```