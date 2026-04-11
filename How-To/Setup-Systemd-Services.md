# Systemd Services Documentation

## Overview
Two systemd services are used to initialize the CAN network and start the drive system on boot.

---

## Services

### 1. `can-start.service`
Initializes the CAN network interface before any dependent services start.

```ini
[Unit]
Description=Starts the CAN network

[Service]
ExecStart=/usr/local/bin/can-start.sh

[Install]
WantedBy=multi-user.target
```

### 2. `chassis-start.service`
Starts the ROS2 drive system after the CAN network is ready.

```ini
[Unit]
Description=Starts the drive system
After=can-start.service

[Service]
User=roverpc
Group=roverpc
ExecStart=/usr/local/bin/chassis-start.sh

[Install]
WantedBy=multi-user.target
```

---

## Scripts

### 1. `/usr/local/bin/can-start.sh`
Configures and brings up the CAN interface with a bitrate of 1Mbps.
Accepts an optional argument to specify the interface name (defaults to `can0`).

```bash
#!/bin/bash

interface=can0
if [ $# -gt 0 ]; then
    interface=$1
fi

sudo ip link set $interface down
sudo ip link set $interface type can bitrate 1000000
sudo ip link set $interface up
sudo ip link set $interface txqueuelen 1000
```

| Step | Command | Description |
|------|---------|-------------|
| 1 | `ip link set down` | Brings the interface down before configuration |
| 2 | `ip link set type can bitrate 1000000` | Sets interface type to CAN at 1Mbps |
| 3 | `ip link set up` | Brings the interface back up |
| 4 | `ip link set txqueuelen 1000` | Sets the transmit queue length |

---

### 2. `/usr/local/bin/chassis-start.sh`
Sources the ROS2 environment and launches the rover's chassis controls.

```bash
#!/bin/bash

source /opt/ros/humble/setup.bash
[ -d /home/roverpc/rover_workspace/src/chassis_controls/lib/arm64 ] && \
    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/roverpc/rover_workspace/src/chassis_controls/lib/arm64
[ -f /home/roverpc/rover_workspace/install/setup.bash ] && \
    source /home/roverpc/rover_workspace/install/setup.bash

ros2 launch chassis_controls rover.launch.py use_rviz:=false
```

| Step | Description |
|------|-------------|
| Source ROS2 | Loads the ROS2 Humble base environment |
| Check ARM64 libs | Adds ARM64 libraries to `LD_LIBRARY_PATH` if they exist |
| Source workspace | Sources the rover workspace if it has been built |
| Launch | Starts the chassis controls without RViz |

---

## Service Dependency Graph
```
multi-user.target
    ├── can-start.service
    │       └── can-start.sh
    └── chassis-start.service  (starts After: can-start.service)
            └── chassis-start.sh
```