Use this page as a quick reference for common ROS2 commands. Add new commands you feel could be useful to others.

## Installing Packages for ROS2

ROS2 packages can be installed via APT with the command `sudo apt install ros-<ros_distro>-<package_name>`. We use ROS2 Humble, so we will always use `humble` for `<ros_distro>`. In the package name, replace spaces or underscores with a dash. For example, to install the nav_2d_msgs package we would run `sudo apt install ros-humble-nav-2d-msgs`.

# ROS2 Commands

### Setup ROS2 Humble Environment
`source /opt/ros/humble/setup.bash`
>This command must be run every time you open a terminal to use ROS. Without it no other ROS commands will be recognized. It may be added to your .bashrc file so it does not have to be run manually for each new terminal.

### Building ROS2 Packages
`cd ~/rover_workspace` <br>
`colcon build` <br>
>Running this from the project's root directory builds all ROS2 packages in your workspace.

`colcon build --packages-select <package_name>` <br>
>This specifically builds the package called `<package_name>`.

### Creating a New Package
`cd ~/rover_workspace/src` <br>
`ros2 pkg create --build-type ament_cmake <package_name>` 
>These commands navigate to src and create a new ROS2 package with the given `<package_name>`.

### Running a Node
Make sure your package is built, then:<br>
`ros2 run <package_name> <node_name>`
>This command will start a ROS2 node. `<node_name>` does not include the file extension of the executable. For example, `<node_name>` is `GPS_ros_node` not `GPS_ros_node.py`.

### Seeing all Messages Sent Under a Topic
`ros2 topic echo <topic_name>`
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