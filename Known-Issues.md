# Known Issues

| Issue | Status | Where |
|-------|--------|-------|
| Robot ran ROS 2 **Jazzy** but the laptop ran **Humble** — different ROS 2 versions may not see or understand each other's topics | Solved — laptop moved to Ubuntu 24.04 + Jazzy (2026-10-07) | [[Driving with the Keyboard\|Driving-with-the-Keyboard]] |
| WSL2's default NAT networking blocks ROS 2 (DDS) discovery — laptop can't see the robot's topics | Workaround — mirrored networking | [[Driving with the Keyboard\|Driving-with-the-Keyboard]] |
| Robot topics are namespaced (e.g. `/a200_0681/cmd_vel`), so the default `/cmd_vel` does nothing | Workaround — pass the real topic name | [[Connecting to Balto\|Connecting-to-Balto]] |
| Balto's `cmd_vel` is `TwistStamped`, not `Twist` | Required — use `-p stamped:=true` | [[Driving with the Keyboard\|Driving-with-the-Keyboard]] |
| Stale copies of the packages in `~` and a shipped Humble `install/` | Solved — build only from `~/husky_ws`, rebuilt for Jazzy | [[ROS 2 Jazzy on the Onboard PC\|ROS-2-Jazzy-on-the-Onboard-PC]] |
| `husky_rl` / `husky_control` console scripts get a system-Python shebang and can't find `pathfinding` | Workaround — `python -m colcon` with venv active, after deleting `build/` and `install/` | [[ROS 2 Jazzy on the Onboard PC\|ROS-2-Jazzy-on-the-Onboard-PC]] |
| `point_controller` crashes at construction (seven bugs) | Open | [[RL Nodes\|RL-Nodes]] |
| No localization — UWB dropped, GPS not on the robot yet | Open | [[RL Nodes\|RL-Nodes]] |
| `cell_size_m` unmeasured — A* emits grid integers, controller expects metres | Open | [[RL Nodes\|RL-Nodes]] |
| RL policy never selects goal index 3 (falls back to index 1) | Open — cause unknown | [[RL Nodes\|RL-Nodes]] |
