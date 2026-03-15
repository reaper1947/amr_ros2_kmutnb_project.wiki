# Localization

Localization determines the robot position within a known map.

This project uses AMCL.

Launch localization:

ros2 launch robot_kmutnb localization_launch.py

---

## AMCL

AMCL uses:

- LiDAR scans
- Particle filter

to estimate robot pose.

Output topic:

/amcl_pose