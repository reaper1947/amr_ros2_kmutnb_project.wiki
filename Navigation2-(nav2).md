Navigation2 enables autonomous movement of the robot to a goal position.

https://docs.nav2.org/

Launch navigation:
```bash
ros2 launch robot_kmutnb navigation_launch.py
```
---

## Navigation Components

Planner Server  
Controller Server  
BT Navigator  
Costmap  
AMCL

---

## Navigation Process

```bash
Goal Pose
↓
Global Planner
↓
Path
↓
Controller
↓
cmd_vel
↓
Robot movement
```

# Navigation Nodes

Navigation2 includes:
```bash
planner_server
controller_server
bt_navigator
map_server
amcl
```

# Send Goal

Select:

2D Goal Pose

Click the destination on the map.

The robot will plan a path and move automatically.