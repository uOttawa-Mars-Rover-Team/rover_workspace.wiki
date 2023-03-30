This page describes the overall architecture of the rover software and how it is divided. It should be used as a guide when designed new parts of the software and updated as that software is added in.

## Division of Software Nodes Between Rover and Base Station

The software is designed with ROS nodes. Some of the nodes run on the rover PC and some run on the base station PC. There are several requirements that determine where the node will run. These include:
- whether the node has any direct hardware it connects to
- whether the node is required for autonomous navigation
- whether any slow downs caused by the time delay of passing through the radios can cause problems (pay particular attention to **safety concerns**)
- etc.

If a node needs to connect to a particular piece of hardware or a sensor, then it needs to run on the computer that the device is connected to. For example, a camera node that uses a camera on the rover that is plugged into the rover computer needs to run on the rover computer, because it is trying to connect to a specific port on the pi. As another example, the joystick which is plugged into the base station computer to control the drive system needs to have its joy node running on the base station computer so it can connect to the USB port the joystick is connected to.

## Component Diagram

__TODO__

![image](uploads/55bacbdc53ddc3c57392d1f946dc838c/image.png)