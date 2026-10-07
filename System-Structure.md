# System Structure

| Part | What runs there |
|------|-----------------|
| Husky A200 onboard computer | Clearpath robot stack (motor drivers, `cmd_vel` controller) |
| Laptop — WSL Ubuntu-22.04 | ROS 2 **Humble**, workspace `~/ros2_ws`, our `husky_key_teleop` package |

The laptop does **not** have the `clearpath_*` packages installed. It only talks to the
robot as a remote ROS 2 node over the network.

See [[ROS 2 Humble on WSL|ROS-2-Humble-on-WSL]] and [[Connecting to Balto|Connecting-to-Balto]].

*(to do)* — add a photo of balto and any sensors/accessories mounted on it.
