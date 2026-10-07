# Driving with the Arrow Keys

Uses our package `husky_key_teleop` (entry point `arrow_teleop`) in `~/ros2_ws/src`.
Go through the [[Safety Checklist|Safety-Checklist]] first.

## Steps

1. Build (only needed after code changes):

   ```bash
   cd ~/ros2_ws
   colcon build --packages-select husky_key_teleop
   source install/setup.bash
   ```

2. Start the teleop, pointing it at the robot's `cmd_vel` topic:

   ```bash
   ros2 run husky_key_teleop arrow_teleop --ros-args -p cmd_vel_topic:=/a200_XXXX/cmd_vel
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

If the robot doesn't move, try `-p stamped:=true` — newer Clearpath setups expect
`TwistStamped`. Check with `ros2 topic info /a200_XXXX/cmd_vel`.
