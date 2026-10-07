# Known Issues

| Issue | Status | Where |
|-------|--------|-------|
| WSL2's default NAT networking blocks ROS 2 (DDS) discovery — laptop can't see the robot's topics | Workaround — mirrored networking | [[WSL Networking\|WSL-Networking]] |
| Robot topics are namespaced (e.g. `/a200_XXXX/cmd_vel`), so the default `/cmd_vel` does nothing | Workaround — pass the real topic name | [[Driving with the Arrow Keys\|Driving-with-the-Arrow-Keys]] |
| Robot may expect `TwistStamped` instead of `Twist` | Check — use `-p stamped:=true` | [[Driving with the Arrow Keys\|Driving-with-the-Arrow-Keys]] |
