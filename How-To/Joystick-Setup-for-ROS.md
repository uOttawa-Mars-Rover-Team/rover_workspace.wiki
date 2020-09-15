###    ADAPTED FROM  ros.org joy/Tutorials/ConfiguringALinuxJoystick #####

#1 connect controller to computer through USB port

if using a VM (VirtualBox in my case), go to vm setting and select ports. Enable USB controllers and click on the "ADD NEW USB" icon. Select the joystick from the list of devices. Click OK.

#2   Boot VM and open new terminal

#3   install the ros joystick package:

      sudo apt-get install ros-melodic-joy

#4   connect joystick and search for it:   
if the joystick is properly connected, it will appear as jsX (in my case it was js2)

      ls /dev/input/

  

#5   Check that the joystick is working:  
if the data changes when you press buttons, then it is good to go 

      sudo jstest /dev/input/jsX


#6 Next, check if joystick is configured correctly:

      ls -l /dev/input/jsX

You will see something like:

      crw-rw-XX- 1 root dialout 188, 0 2009-08-14 12:04 /dev/input/jsX

   If XX is rw: the js device is configured properly.  
   If XX is --: the js device is not configured properly and you need to:  sudo chmod a+rw /dev/input/jsX  


STARTING A JOY NODE

Get the joystick data published over ROS

#7 In terminal call: roscore

#8 In a new terminal window call: rosparam set joy_node/dev "/dev/input/jsX"  
And then you can start the ROS node : rosrun joy joy_node

#9 echo the joy topic to see the data from the joystick: rostopic echo joy

YOU SHOULD SEE SOMETHING LIKE THIS


---
axes: (0.0, 0.0, 0.0, 0.0)
buttons: (0, 0, 0, 0, 0)
---
axes: (0.0, 0.0, 0.0, 0.12372203916311264)
buttons: (0, 0, 0, 0, 0)
---
axes: (0.0, 0.0, -0.18555253744125366, 0.12372203916311264)
buttons: (0, 0, 0, 0, 0)
---
axes: (0.0, 0.0, -0.18555253744125366, 0.34022033214569092)
buttons: (0, 0, 0, 0, 0)
---
axes: (0.0, 0.0, -0.36082032322883606, 0.34022033214569092)
buttons: (0, 0, 0, 0, 0)