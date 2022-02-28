Use this page as a quick reference for common ROS commands. Add new commands you feel could be useful to others.

## Installing Packages for ROS

ROS packages can be installed via APT with the command `sudo apt install ros-<ros_version>-<package_name>`. We use ROS Melodic, so we will always use `melodic` for the `<ros_version>`. In the package name, replace spaces or underscores with a dash. For example, to install the realsense2_camera package we would run `sudo apt install ros-melodic-realsense2-camera`.

# ROS Commands

### Setup ROS Environment
`source /opt/ros/melodic/setup.bash`
>This command must be run every time you open a terminal to use ROS. Without it no other ROS commands will be recognized.

### Building ROS Packages
`~/rover_workspace` <br>
`catkin_make` <br>
`source ./devel/setup.bash`
>These commands run catkin to build all the ROS packages in your workspace.

### Creating a New Package
`cd ~/rover_workspace/src` <br>
`catkin_create_pkg <name> std_msgs rospy roscpp <other dependencies>` 
>This commands create a new ROS package with the given `<name>`. std_msgs, rospy, and roscpp are dependencies.

### Starting Roscore
`roscore`
>This command starts the Roscore, the central server that all other nodes are clients to. It must be started in a terminal before any other nodes can be run.

### Running a Node
Make sure your package is built and roscore is running then:<br>
`rosrun <package_name> <script_name>`
>This command will start a ROS node. `<script_name>` includes any file endings. For example, script_name is `GPS_ros_node.py` not `GPS_ros_node`.

### Running a Rosserial Node
`rosrun rosserial_python serial_node.py <serial_port>`
>This command starts a rosserial node. `<serial_port>` is often `/dev/ttyACM0` but not always.

### Seeing all Messages Sent Under a Topic
`rostopic echo <topic_name>`
>This command prints all messages sent to the given topic.

### Listing Available Packages
`rospack list`
>This command will list all packages ROS is aware of.

### Change to a Package's Directory
`roscd <package_name>`
>This command acts like `cd` except for ROS packages.

### Running from a Roslaunch File
`roslaunch <package_name> <launch_filename>.launch`
>This command runs all nodes configured to run from a roslaunch file. A roslaunch filename will end in `.launch`, so `test.launch` for example. Roslaunch makes it easy to run multiple nodes at once.