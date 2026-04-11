cat can-start.service 
[Unit]
Description=Starts the CAN network

[Service]
ExecStart=/usr/local/bin/can-start.sh

[Install]
WantedBy=multi-user.target
roverpc@roverpc-desktop:/etc/systemd/system$ cat chassis-start.service 
[Unit]
Description=Starts the drive system
After=can-start.service

[Service]
User=roverpc
Group=roverpc
ExecStart=/usr/local/bin/chassis-start.sh

[Install]
WantedBy=multi-user.target
roverpc@roverpc-desktop:/etc/systemd/system$ cat /usr/local/bin/can-start.sh
#!/bin/bash

interface=can0
if [ $# -gt 0 ]; then
    interface=$1
fi

sudo ip link set $interface down
sudo ip link set $interface type can bitrate 1000000
sudo ip link set $interface up
sudo ip link set $interface txqueuelen 1000
roverpc@roverpc-desktop:/etc/systemd/system$ cat /usr/local/bin/chassis-start.sh
#!/bin/bash

source /opt/ros/humble/setup.bash
[ -d /home/roverpc/rover_workspace/src/chassis_controls/lib/arm64 ] && export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/roverpc/rover_workspace/src/chassis_controls/lib/arm64
[ -f /home/roverpc/rover_workspace/install/setup.bash ] && source /home/roverpc/rover_workspace/install/setup.bash

ros2 launch chassis_controls rover.launch.py use_rviz:=false