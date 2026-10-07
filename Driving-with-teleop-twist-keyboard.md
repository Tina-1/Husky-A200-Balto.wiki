# Driving with teleop_twist_keyboard

Drive balto with the standard `teleop_twist_keyboard` package.

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard \
  --ros-args -r /cmd_vel:=/a200_0681/cmd_vel -p stamped:=true
```

`stamped:=true` matters: balto's `cmd_vel` is `TwistStamped`, so without it the robot ignores everything.

## Keys

```
u    i    o      forward-left,  forward,  forward-right
j    k    l      rotate CCW,    STOP,     rotate CW
m    ,    .      back-left,     reverse,  back-right
```

| Key | Action |
|-----|--------|
| `i` / `,` | straight forward / reverse |
| `j` / `l` | spin in place (no linear motion — the robot turns about its center) |
| `u` `o` `m` `.` | arcs (linear and angular together) |
| `k` or Ctrl-C | stop |
| `q` / `z` | raise / lower both speeds by 10% |
| `w` / `x` | linear speed only |
| `e` / `c` | angular speed only |

See [[Safety Checklist|Safety-Checklist]] before driving.
