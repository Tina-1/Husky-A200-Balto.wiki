# System Structure

| Part | What runs there |
|------|-----------------|
| Husky A200 onboard PC | Clearpath robot stack (motor drivers, `cmd_vel` controller) and ROS 2 **Jazzy**, used from a Python **venv**. Basic functionality tests were run here. |
| Laptop — WSL Ubuntu-22.04 *(optional)* | ROS 2 **Humble** with our `husky_key_teleop` package, for arrow-key driving over the network |

See [[ROS 2 Jazzy on the Onboard PC|ROS-2-Jazzy-on-the-Onboard-PC]] and [[Connecting to Balto|Connecting-to-Balto]].

> **Note:** the robot runs Jazzy but the laptop runs Humble. Different ROS 2 versions are not
> guaranteed to talk to each other — see [[Known Issues|Known-Issues]].

*(to do)* — add a photo of balto and any sensors/accessories mounted on it.
