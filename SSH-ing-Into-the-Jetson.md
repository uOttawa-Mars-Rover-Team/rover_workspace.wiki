---
title: SSH-ing Into the Jetson
---
This page describes how to connect your development VM to the Jetson using an Ethernet cable, to allow for SSH access. This allows for one to develop with the Jetson without needing to setup peripherals or a display output (e.g. monitor) for the Jetson.

## Assumptions
- This guide was developed for the Jetson Orin Nano
- This guide assumes the user uses an Ubuntu VM for development work
- This guide assumes that assigning `192.168.1.190` as a static IP address for a network interface on your system will not conflict with any existing network setups/IPs. (If `192.168.1.190` _does_ create a conflict, just use another valid, non-conflicting IP address (note that `192.168.1.201` is reserved for the Jetson), in place of `192.168.1.190` when following the instructions.)

# Instructions
1. Power on your Ubuntu VM.
2. Connect the Jetson to power using the AC power brick and cable. Then power on the Jetson and wait a few seconds to ensure that it has booted up.
3. Plug one end of an Ethernet cable into the into the Jetson's Ethernet port.
4. Within a terminal in your VM, execute the command `ifconfig` to see a list of available network interfaces. The following picture shows an example of the output you may see after running the command.
  ![before-connecting](uploads/d221e70421bfc757e2ac8f5d60069e40/before-connecting.png)
5. Plug the other end of the Ethernet cable (from step 3) into your computer. If your computer doesn't have an Ethernet port, you may choose to plug the (unattached) end of the Ethernet cable into a USB-C dongle that has an Ethernet port and connect the USB-C dongle to your computer. Ensure that your Ubuntu VM is able to interface with the newly plugged in Ethernet cable (this might involve ensuring certain devices (e.g. the USB-C dongle) are connected to the VM and not your host computer).
6. Within a terminal in your VM, execute the command `ifconfig` again to see an updated list of available network interfaces. This list should have at least 1 new network interface when compared with the list outputted during step 5. Note the name of the new network interface. In future steps, the name of the new network interface will be referred to as the "new interface". The following picture shows an example of the output you may see after running the command. Note that in the following picture, the new interface's name is `enxa0cec89d496d`.
  ![image](uploads/e3fc7306543c0e5d8fbc43c7855b6543/image.png)
7. Assign a static IP address to the new interface. Within a terminal in your VM, execute the command `sudo ip addr add 192.168.1.190/24 dev <NEW_INTERFACE_NAME_HERE>`, replacing "<NEW_INTERFACE_NAME_HERE>" with the name of the new interface (from step 6).
8. Within a terminal in your VM, execute the command `ifconfig` again to ensure that the IP address of the new network interface is `192.168.1.190`. It's fine for the broadcast IP to be `0.0.0.0` and the netmask to be `255.255.255.0`.
9. Try pinging the Jetson's IP address to ensure the connection is properly setup. Within a terminal in your VM, execute the command `ping 192.168.1.201`. The output of this command should indicate that your ping requests are being responded to by the Jetson.
10. SSH into the Jetson. Within a terminal in your VM, execute the command `ssh roverpc@192.168.1.201` and enter the Jetson's password when prompted.
