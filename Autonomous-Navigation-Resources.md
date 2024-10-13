## Overview ##

The goal of autonomous navigation is for the rover to drive from any starting point to a given destination (GPS coordinates) by itself without any manual operation. Specific autonomy objectives can be found under [Competition Guidelines](https://gitlab.com/uorover/rover_workspace/-/wikis/Competition-Guidelines). Ground autonomy will be accomplished using the following tools:
- **Software - the Nav2 framework:** This is a powerful set of packages (running together with standard ROS2) that contain pre-made executables for improving sensor precision, mapping surroundings, planning a path to take, and more.
- **GPS - Global Positioning System:** Connects to satellites to retrieve a coordinate position of the rover on Earth. Key measurements are latitude and longitude. More decimal places mean more precision. Example coordinate: 45.420311570815144, -75.68070461051174. Copy into Google Maps and see where it lands!
- **IMU - Inertial Measurement Unit:** Reports the orientation of the rover based on its acceleration (such as turning or being pushed) in different directions. Key measurements are Roll, Pitch, and Yaw.
- **LiDAR - Light Detection and Ranging:** The LiDAR works by sending out laser beams and having them bounce off of objects back into the sensor. Based on how long it takes beams to return, the LiDAR calculates the distance of each object.

## Nav2 Intro Presentation ##
Basic Introduction to Nav2 and other autonomy concepts (Fall 2024)

[PowerPoint Slides](https://uottawa.sharepoint.com/sites/uORover/Shared%20Documents/UOR25/Software/Nav2_Intro_Fall_2024.pptx?d=w2f9c0cb23ae2434b8831b47dcefa2dbd&csf=1&web=1&e=kXRvaB)

[Recording](https://uottawa.sharepoint.com/sites/uORover/_layouts/15/guestaccess.aspx?share=EfTdLmZ548pFkjxuv7glO7QBJqNcHJlaBJ629-inftwvOQ&e=Q22tXH)

## Installs ##
Package installations to set up for autonomous development. To be expanded!

`sudo apt update`

Nav2 main and turtlebot demo:

`sudo apt install ros-humble-navigation2 ros-humble-nav2-bringup ros-humble-turtlebot3`

ros2_control:

`sudo apt install ros-humble-ros2-control ros-humble-ros2-controllers ros-humble-gazebo-ros2-control`

robot_localization:

`sudo apt install ros-humble-robot-localization`

## Helpful Nav2 Documentation: ##
A great place to learn more is the Navigation2 docs, which explain different concepts and features of autonomous systems, along with some tutorials to get a basic robot up and running on its autonomy software. To be expanded!

### Concepts ###
- [General Navigation2 Concepts](https://docs.nav2.org/concepts/index.html)
- [GPS](https://docs.nav2.org/tutorials/docs/navigation2_with_gps.html)

### Tutorials ###
- [Getting Started Guide](https://docs.nav2.org/getting_started/index.html): Initial setup and tutorial on pre-built robot simulation.
- [First-Time Robot Setup Guide](https://docs.nav2.org/setup_guides/index.html): Intro for a custom robot that puts into practice Nav2 constructs using the Gazebo sim.

## Helpful YouTube Videos: ##
The following videos are good complements to the docs to learn the basics in a visual sense. In general, check out the channels [Robotics Back-End](https://www.youtube.com/@RoboticsBackEnd) and [Articulated Robotics](https://www.youtube.com/@ArticulatedRobotics).
- [Nav2 1 hour Crash Course](https://youtu.be/idQb2pB-h2Q?feature=shared)
- [URDF](https://youtu.be/BcjHyhV0kIs?feature=shared)
- [Transforms](https://youtu.be/QyvHhY4Y_Y8?feature=shared)
- [LiDAR](https://youtu.be/eJZXRncGaGM?feature=shared)
- [Mapping with the slam_toolbox package](https://youtu.be/hMTxb8Y2cxI?feature=shared)
- [Navigation with the slam_toolbox package](https://youtu.be/ZaiA3hWaRzE?feature=shared)