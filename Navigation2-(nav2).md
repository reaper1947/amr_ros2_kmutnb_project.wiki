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

<img width="103" height="46" alt="image" src="https://github.com/user-attachments/assets/89e78b06-30ba-4482-9fb2-6452f7483a77" />

Click the destination on the map.

<img width="1851" height="500" alt="image" src="https://github.com/user-attachments/assets/7d3fe409-e9be-4636-84da-b5729cb9dc12" />


The robot will plan a path and move automatically.

<img width="435" height="206" alt="image" src="https://github.com/user-attachments/assets/331ccf76-1d6c-4e08-9775-7e6575a469a2" />


To do next: [Queue_nav2]https://github.com/reaper1947/queue_nav2