# WSL Networking

WSL2's default NAT networking blocks ROS 2 (DDS) discovery, so the laptop won't see the
robot's topics. Fix it once in `C:\Users\<you>\.wslconfig`:

```ini
[wsl2]
networkingMode=mirrored
```

Then run `wsl --shutdown` in PowerShell and reopen Ubuntu.

## References

- [WSL networking (mirrored mode)](https://learn.microsoft.com/windows/wsl/networking)
