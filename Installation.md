# Installation

## Clone the Repository

Clone the repository into your ROS2 workspace.

```bash
cd ~/ros2_ws/src
git clone https://github.com/your_repo/robot_kmutnb.git
```

## Build the Workspace

```bash
cd ~/ros2_ws
colcon build
```
## Source the Workspace

```bash
source install/setup.bash
```
## Required ROS2 Packages

```bash
sudo apt install ros-humble-gazebo-ros-pkgs
sudo apt install ros-humble-navigation2
sudo apt install ros-humble-nav2-bringup
sudo apt install ros-humble-slam-toolbox
sudo apt install ros-humble-teleop-twist-keyboard
```


---

# Wiki Page: System Architecture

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
