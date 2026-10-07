# Known Issues

| Issue | Status | Where |
|-------|--------|-------|
| Robot ran ROS 2 **Jazzy** but the laptop ran **Humble** — different ROS 2 versions may not see or understand each other's topics | Solved — laptop moved to Ubuntu 24.04 + Jazzy (2026-10-07) | [[Driving with the Arrow Keys from a Laptop\|Driving-with-the-Arrow-Keys]] |
| WSL2's default NAT networking blocks ROS 2 (DDS) discovery — laptop can't see the robot's topics | Workaround — mirrored networking | [[Driving with the Arrow Keys from a Laptop\|Driving-with-the-Arrow-Keys]] |
| Robot topics are namespaced (e.g. `/a200_0681/cmd_vel`), so the default `/cmd_vel` does nothing | Workaround — pass the real topic name | [[Connecting to Balto\|Connecting-to-Balto]] |
| Balto's `cmd_vel` is `TwistStamped`, not `Twist` | Required — use `-p stamped:=true` | [[Driving with the Arrow Keys from a Laptop\|Driving-with-the-Arrow-Keys]] |
