# robot_autonomy

Nav2, SLAM & Deployment‑Orchestrierung (Dockers / just / compose) für my_steel.

Inhalt
- docker/ — container definitions (nav2, slam_toolbox, foxglove)
- nav2/ — launch & parameter sets
- justfile / Makefile — common developer recipes

Quickstart (local)
- Start nav stack (docker):
  just start-nav
- Lokal testen in sim:
  ros2 launch robot_sim simulation.launch.py

Wichtig
- Ensure /odom, /scan and /tf are published by bringup before starting planners.
- Use conserved parameter sets for simulation vs real robot (robot_ROS_BUILD_TYPE=simulation|hardware).