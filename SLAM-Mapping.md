# SLAM Mapping

SLAM (Simultaneous Localization and Mapping) is used to build a map of the environment.

This project uses:

slam_toolbox

---

# Step 1 Launch SLAM

```bash
ros2 launch robot_kmutnb online_async_launch.py
---

# Step 2 Move Robot

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

# Step 3 Check Map Topic

```bash
ros2 topic echo /map
```

# Step 4 Save Map

```bash
ros2 run nav2_map_server map_saver_cli -f my_map
```
Generated files:
```bash
my_map.pgm
my_map.yaml
```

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