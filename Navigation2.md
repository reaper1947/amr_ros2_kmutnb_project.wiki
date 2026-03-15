# Navigation2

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