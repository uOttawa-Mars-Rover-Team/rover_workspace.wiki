This is a quick tutorial to get the gazebo_rtabmap_demo working. This tutorial should be updated if the gazebo_rtabmap_demo is modified substantially (07/03/2021).

Packages required:
- ros-melodic-gazebo-ros-pkgs
- ros-melodic-gazebo-ros-control
- ros-melodic-rtabmap-ros

*If you are using a different version of ROS (kinetic, noetic, etc.) install the corresponding packages. No guarantees the tutorial will work though.

Once the neccessary ROS packages are installed, we can proceed. Currently there is a directory in the gazebo_rtabmap_demo called models. This dir contains models for an Xbox Kinect camera, and a generic Mars rover (In the future I will replace the Mars rover model with our actual CAD model). We need to copy these folders into the Gazebo working directory ~/.gazebo/models

If the models are correctly copied to the Gazebo models folders, you should be able to access them when you launch Gazebo. Next, we will use roslaunch to launch a demo Gazebo world. Navigate to the rover_workspace directory and execute: 

```
var add2 = function(number) {
  return number + 2;
}
```

'''
source devel/setup.bash
'''
Then,
'''
roslaunch gazebo_simulation demo_world.launch
'''

This should open Gazebo and you should see a moon-like terrain, some cinder blocks, and a Mars rover model with a Kinect mounted to the top.


**Running the simulation with RTAB-Map**

Execute: 
'''
roslaunch gazebo_simulation demo_rtabmap.launch
'''

This should open the same Gazebo world file as before, but it should also launch RTAB-Map too. A second window should pop-up and it should be showing the visual odometry, and 3D map.

If you have any issues running this demo, contact Ken klorb014@uottawa.ca