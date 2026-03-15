# ROS2 Control

The robot uses ros2_control to manage wheel actuators.

Controller configuration file:

config/my_controllers.yaml

---

## Controllers

Two controllers are used:

joint_state_broadcaster  
diff_drive_controller

---

## joint_state_broadcaster

Publishes joint positions and velocities to:

/joint_states

---

## diff_drive_controller

This controller converts velocity commands into wheel velocities.

Input:

/cmd_vel

Output:

wheel velocities

---

## Differential Drive Model

Wheel velocity is calculated using linear and angular velocity.

Left wheel velocity:

v_left = v - (ω * L / 2)

Right wheel velocity:

v_right = v + (ω * L / 2)

Where

v = linear velocity  
ω = angular velocity  
L = distance between wheels