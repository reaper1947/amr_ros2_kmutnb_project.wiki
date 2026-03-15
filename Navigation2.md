# Navigation2

Navigation2 enables autonomous movement of the robot to a goal position.

Launch navigation:

ros2 launch robot_kmutnb navigation_launch.py

---

## Navigation Components

Planner Server  
Controller Server  
BT Navigator  
Costmap  
AMCL

---

## Navigation Process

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