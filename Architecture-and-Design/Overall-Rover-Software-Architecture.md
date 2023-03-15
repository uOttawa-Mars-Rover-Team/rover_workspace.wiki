This page describes the overall architecture of the rover software and how it is divided. It should be used as a guide when designed new parts of the software and updated as that software is added in.

## Division of Software Nodes Between Rover and Base Station

The software is designed with ROS nodes. Some of the nodes run on the rover PC and some run on the base station PC. There are several requirements that determine where the node will run. These include:
- whether the node has any direct hardware it connects to
- whether the node is required for autonomous navigation
- whether any slow downs caused by the time delay of passing through the radios can cause problems
- etc.

## Component Diagram

__TODO__