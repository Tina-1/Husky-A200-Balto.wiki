# Known Issues

| Issue | Status | Where |
|-------|--------|-------|
| Robot runs ROS 2 **Jazzy**, laptop runs **Humble** — different ROS 2 versions may not see or understand each other's topics | Open — run tools on the onboard PC, or move the laptop to Jazzy | [[System Structure\|System-Structure]] |
| WSL2's default NAT networking blocks ROS 2 (DDS) discovery — laptop can't see the robot's topics | Workaround — mirrored networking | [[Driving with the Arrow Keys from a Laptop\|Driving-with-the-Arrow-Keys]] |
| Robot topics are namespaced (e.g. `/a200_XXXX/cmd_vel`), so the default `/cmd_vel` does nothing | Workaround — pass the real topic name | [[Connecting to Balto\|Connecting-to-Balto]] |
| Robot may expect `TwistStamped` instead of `Twist` | Check — use `-p stamped:=true` | [[Driving with the Arrow Keys from a Laptop\|Driving-with-the-Arrow-Keys]] |
