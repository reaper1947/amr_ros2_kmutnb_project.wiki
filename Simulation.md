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