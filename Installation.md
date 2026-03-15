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
colcon build --symlink-install
```
## Source the Workspace

```bash
echo "source ~/ros2_ws/install/setup.bash" >> ~/.bashrc
source ~/.bashrc
```
## Required ROS2 Packages

```bash
sudo apt install ros-humble-gazebo-ros-pkgs
sudo apt install ros-humble-navigation2
sudo apt install ros-humble-nav2-bringup
sudo apt install ros-humble-slam-toolbox
sudo apt install ros-humble-teleop-twist-keyboard

cd ~/ros2_ws
sudo rosdep init
rosdep update
rosdep install --from-paths src --ignore-src -r -y
```

