##### ** page is a WIP **

# Inverse Kinematics Plan
1. 3-DOF generic model (for URC)
2. 3-DOF planar model (for CIRC)
3. Migrate to MoveIt/ROS2 for 2024 season

Mechanical model from sm_robot simplified robotic arm assembly in GrabCAD
Fix joints manually in simulink to isolate proper degrees of freedom
User-defined functions for IK and FK nodes, PID controllers at each joint input

Ziegler-nichols tuning, no-overshoot PID controllers
https://en.wikipedia.org/wiki/Ziegler%E2%80%93Nichols_method

### resources:
- https://www.ijcaonline.org/archives/volume179/number37/farman-2018-ijca-916848.pdf
- https://www.mathworks.com/help/ros/ug/generate-a-standalone-ros-node-from-simulink.html
- https://www.mathworks.com/help/coder/ug/cpp-code-generation.html
- https://cdn.shopify.com/s/files/1/0615/2193/files/how-to-use-an-arduino-with-firgelli-optical-feedback-premium-linear-actuator.pdf?88030