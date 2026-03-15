# SLAM Mapping

SLAM (Simultaneous Localization and Mapping) is used to build a map of the environment.

This project uses:

slam_toolbox

---

## Start SLAM

ros2 launch robot_kmutnb online_async_launch.py

The robot will use LiDAR data to construct a map.

---

## Topics

Important topics used by SLAM:

/scan  
/map  
/tf

---

## Saving the Map

After mapping is complete:

ros2 run nav2_map_server map_saver_cli -f my_map

Generated files:

my_map.pgm  
my_map.yaml