# Driving with the Arrow Keys from a Laptop

Optional: drive balto from a Windows laptop with our package `husky_key_teleop`
(entry point `arrow_teleop`), which lives in `~/ros2_ws/src` in **WSL Ubuntu-24.04 with ROS 2 Jazzy** — the same ROS 2 version as balto.
Go through the [[Safety Checklist|Safety-Checklist]] first.

> **Note:** if the laptop can't talk to the robot, the teleop script can also be run on the
> onboard PC itself.

## Laptop setup: WSL networking

WSL2's default NAT networking blocks ROS 2 (DDS) discovery, so the laptop won't see the
robot's topics. Fix it once in `C:\Users\<you>\.wslconfig`:

```ini
[wsl2]
networkingMode=mirrored
```

Then run `wsl --shutdown` in PowerShell and reopen Ubuntu. The laptop and balto must be on the
same network and use the same `ROS_DOMAIN_ID`.

## Steps

1. Build (only needed after code changes):

   ```bash
   cd ~/ros2_ws
   colcon build --packages-select husky_key_teleop
   source install/setup.bash
   ```

2. Start the teleop, pointing it at the robot's `cmd_vel` topic:

   ```bash
   ros2 run husky_key_teleop arrow_teleop --ros-args -p cmd_vel_topic:=/a200_0681/cmd_vel -p stamped:=true
   ```

## Keys

| Key | Action |
|-----|--------|
| ↑ / ↓ | drive forward / back |
| ← / → | turn left / right |
| Space | stop now |
| w / x | change linear speed (±10%) |
| a / d | change angular speed (±10%) |
| q or Ctrl-C | quit |

Hold an arrow to move, let go to stop (the robot stops ~0.35 s after the last keypress).

## Parameters

| Parameter | Default | Meaning |
|-----------|---------|---------|
| `cmd_vel_topic` | `/cmd_vel` | Topic to publish to |
| `stamped` | `false` | Publish `TwistStamped` instead of `Twist` |
| `linear_speed` | `0.3` | m/s |
| `angular_speed` | `0.6` | rad/s |
| `publish_rate` | `20.0` | Hz |
| `hold_timeout` | `0.35` | s without a keypress before stopping |

Balto's `cmd_vel` is `TwistStamped`, so pass `-p stamped:=true` or the robot ignores everything. Check with `ros2 topic info /a200_0681/cmd_vel`.

## References

- [WSL networking (mirrored mode)](https://learn.microsoft.com/windows/wsl/networking)
