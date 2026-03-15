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

Open terminal1 to start ros2control and launch simulation

```bash
ros2 launch robot_kmutnb launch_sim.launch.py
```
Open terminal2 open localization (Should have Map.yaml before if not Go to SLAM and mapping first)  

```bash
ros2 launch robot_kmutnb localization_launch.py map:=/home/(your hostname)/(your Workspace)/(map_name).yaml use_sim_time:=true
```
Open terminal3 open navigation   

```bash
ros2 launch robot_kmutnb navigation_launch.py use_sim_time:=true
```

Open Rviz at /config/run.rviz and fix frame to map then YES! you can use nav2 and your simulation 

<img width="1858" height="1018" alt="image" src="https://github.com/user-attachments/assets/9f9ddcf3-04b5-453d-8b1c-cf1155eea9e5" />

<img width="1858" height="1018" alt="image" src="https://github.com/user-attachments/assets/86975ad2-0632-4d43-8dc1-f21186e6c626" />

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