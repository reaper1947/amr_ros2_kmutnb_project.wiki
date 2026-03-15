# Gazebo Simulation

The robot can be simulated in Gazebo.

Launch simulation:

ros2 launch robot_kmutnb launch_sim.launch.py

---

## Simulation Components

This launch file starts:

- Gazebo simulator
- Robot model spawn
- Controller manager
- Robot state publisher
- RViz

---

## Gazebo Worlds

Simulation environments are stored in:

worlds/

Example worlds include:

empty.world  
test_arena.world

---

# Running the Robot Simulation

This simulation uses Gazebo.

---

# Step 1 Launch Simulation

Open terminal.

```bash
ros2 launch robot_kmutnb launch_sim.launch.py
```
# Step 2 Check Running Nodes

```bash
ros2 node list
```

Example output

```bash
/controller_manager
/robot_state_publisher
/gazebo
/diff_drive_controller
```

# Step 3 Check Topics

```bash
ros2 topic list
```
# Step 4 Check Topics

```bash
