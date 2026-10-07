# Connecting to Balto

## Log in to the onboard PC

*(to do)* — how to reach balto's onboard PC, e.g.:

```bash
ssh <user>@<balto-ip>
```

Record balto's IP / hostname, the user name, and its `ROS_DOMAIN_ID`.

## Check the robot's topics

On the onboard PC (with the [[venv activated|ROS-2-Jazzy-on-the-Onboard-PC]]):

```bash
ros2 topic list
```

On Clearpath robots the topics are usually namespaced, e.g. `/a200_XXXX/cmd_vel` —
note the exact name.

*(to do)* — record balto's real topic namespace.
