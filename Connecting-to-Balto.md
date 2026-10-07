# Connecting to Balto

## Log in to the onboard PC

From a computer on the same network as balto:

```bash
ssh robot@192.168.0.69
```

- User: `robot`
- IP: `192.168.0.69`

*(to do)* — record balto's `ROS_DOMAIN_ID`.

## Check the robot's topics

On the onboard PC (with the [[venv activated|ROS-2-Jazzy-on-the-Onboard-PC]]):

```bash
ros2 topic list
```

On Clearpath robots the topics are usually namespaced, e.g. `/a200_0681/cmd_vel` —
note the exact name.

*(to do)* — record balto's real topic namespace.
