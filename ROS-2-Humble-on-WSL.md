# ROS 2 Humble on WSL

The laptop runs ROS 2 **Humble** inside **WSL Ubuntu-22.04** on Windows.

## Steps

1. Install WSL with Ubuntu 22.04 (PowerShell): `wsl --install -d Ubuntu-22.04`
2. Install ROS 2 Humble following the official guide:
   [ROS 2 Humble installation (Ubuntu, deb packages)](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)
3. Create the workspace and build:

   ```bash
   mkdir -p ~/ros2_ws/src
   cd ~/ros2_ws
   colcon build
   source install/setup.bash
   ```

4. Set up [[WSL Networking|WSL-Networking]] so the laptop can see the robot.
