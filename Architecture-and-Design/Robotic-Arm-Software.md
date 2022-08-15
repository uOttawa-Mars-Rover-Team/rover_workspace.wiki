# Overview

TODO:

# Component/Deployment Diagram
![image](uploads/df8e2deb687b93f97e961ca508afec84/image.png)
 

The software controlling the robotic arm is split across three computers, with the main processing happening on the rover’s onboard raspberry pi. The ros package Joy contains a joy_node which publishes the joystick state in the joy message (http://docs.ros.org/en/api/sensor_msgs/html/msg/Joy.html). This will give the current state of a game controller connected to the base station laptop. The joy node is already in use for the drive system. In the final system both the drive and the robotic arm systems will use the same joy node, but for now if you find it easier you can use your own. Please look at the pull request for the drive software for an example of a working joy node.

These joy messages are subscribed to by the Inverse Kinematics node on the rove computer. This node will interpret these commands as where we want the tip of the arm to be. It will take this information and determine how to move each part of the arm to get there. This is a rather difficult problem, so our first version of the software will not have this node. Instead, we will originally interpret each of the two joysticks as each controlling a portion of the arm and it will be up to the operator to move everything correctly. That functionality will live in the Arm Joystick Controller node (name subject to change). This node will be kept but only run and used when we need to test something without the inverse kinematics node. It is also good to have as a backup in case the inverse kinematics node has a bug. The Inverse Kinematics node will publish an arm control msg (defined by us) that will say exactly where each portion of the arm needs to be. Ideally, we should pass the arm configuration into the node via a configuration file/ros params so that the node can be adapted to any arm we need without having to rewrite the software. This will include the moveable joints, the length of each segment, the degrees of freedom of each joint, etc.
The arm control msgs are subscribed to by the Arm Control node. This node takes those messages and determines which servos and such need to the moved in order to get to the position described in the arm control message. This node will then send a movement message to the Arduino via serial to tell it what to move. The idea is that most of the work should be done by the node and a bare minimum is done by the Arduino. The Arduino is just our interface to the servos. The idea behind shifting as much as possible to the node is to keep processing off the Arduino as they have limited memory and less memory management. Arduinos with high memory usage do weird things.

# High Level Class Diagram

TODO

# Messages

__Joy msg:__

The state of a joystick controller.

__Arm control msg:__

The position state of the robotic arm independent of the motors and sensors of the arm. (ie. forearm at an angle of 30 degrees, wrist rotated 12 degrees, claw 10% open)

Exact structure of the message is still TBD.

__Arm position msg:__

Basically, the same format as the arm control msg. The only difference being that it represents the arm’s current state at that moment in time while the arm control msg represents the desired position. (Anybody who has done PIDs/control theory will be excited here. Our Inverse kinematics node is a closed loop system.) This is our feedback and the arm control message is our signal.

__Movement msg (non-ros msg):__ 

This message is between the Arm control node and the code on the Arduino to tell it how to move. It will say things like servo: 1, move to position: 60 degrees

__Encoder feedback msg (non-ros msg):__

This message is the feedback message from the arduino to the pi. This contains info from the encoders to determine what the state of the arm is.

