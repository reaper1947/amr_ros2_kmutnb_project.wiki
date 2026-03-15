# TF Tree

The coordinate frames used in the system are organized as follows:

```bash
map
│
└── odom
    │
    └── base_link
        ├── left_wheel_link
        ├── right_wheel_link
        └── lidar_link

```

## Frame Sources

map → published by SLAM or AMCL  
odom → published by diff_drive_controller  
base_link → robot base frame