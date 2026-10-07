# Connecting to Balto

1. Make sure the laptop and balto are on the **same network**.
2. Make sure both use the same `ROS_DOMAIN_ID`.
3. Check that [[WSL Networking|WSL-Networking]] is set up.
4. List the robot's topics:

   ```bash
   source /opt/ros/humble/setup.bash
   ros2 topic list
   ```

   You should see the robot's topics. On Clearpath robots they are usually namespaced,
   e.g. `/a200_XXXX/cmd_vel` — note the exact name.

*(to do)* — record balto's network name / IP, its `ROS_DOMAIN_ID`, and its real topic namespace.
