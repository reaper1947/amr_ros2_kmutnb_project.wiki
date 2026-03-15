# Troubleshooting

## Robot does not move

Check controller status:

ros2 control list_controllers

---

## No LiDAR data

Verify scan topic:

ros2 topic echo /scan

---

## Navigation not working

Check localization:

ros2 topic echo /amcl_pose

---

## No map

Ensure SLAM node is running.