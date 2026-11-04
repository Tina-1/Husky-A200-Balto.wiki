# Simulation Setup

The Gazebo simulation runs in **WSL Ubuntu-24.04 with ROS 2 Jazzy**, using Clearpath's
`clearpath_gz` package.

> **Note:** the sim currently uses the config of another lab Husky, **a200-0679**, not
> balto. Topic names in the sim therefore differ from balto's (see below).

## Where the robot config comes from

Both sim launchers read the robot config from `~/clearpath/robot.yaml` by default
(`setup_path:=$HOME/clearpath/`):

```bash
ros2 launch clearpath_gz simulation.launch.py world:=warehouse
ros2 launch ~/husky_sim/rpi_86_field_sim.launch.py
```

At launch, Clearpath generates the URDF, `platform/` and `sensors/` files next to
`robot.yaml` in the same folder.

| Folder | Contents |
|--------|----------|
| `~/clearpath/` | **In use.** `robot.yaml` copied from robot a200-0679 (`/etc/clearpath/robot.yaml` on `192.168.0.11`) |
| `~/clearpath_sim_backup/` | The previous default sim config (`a200-0000`), with its generated files |
| `~/clearpath_demo/` | Same default `robot.yaml`, used for `clearpath_viz` model viewing |

## a200-0679 config vs. the default sim config

| Setting | a200-0679 (in use) | Default (`a200-0000`) |
|---------|--------------------|-----------------------|
| Namespace | `/` (none), e.g. `/cmd_vel` | `a200_0000`, e.g. `/a200_0000/cmd_vel` |
| EKF (`enable_ekf`) | `false` | not set (on) |
| Joystick | `logitech` | `ps4` |
| Attachments | front/rear bumpers, top plate | none |
| Sensors | none | none |

Neither config has sensors, so the sim robot publishes no camera, LIDAR or GPS data.

> **Warning:** balto's topics are namespaced under `/a200_0681` (see
> [[Connecting to Balto|Connecting-to-Balto]]), but the sim's are not. Code tested in the sim
> needs its topic names changed before it runs on balto.

## Switching back to the default config

```bash
mv ~/clearpath ~/clearpath_0679
cp -r ~/clearpath_sim_backup ~/clearpath
```
