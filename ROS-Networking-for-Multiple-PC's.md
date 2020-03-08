The following will describe to an extent how to configure ROS for networking across multiple devices.

In our use case the Rover will be considered the **Master** ROS node and the base station (or your PC) as a **Slave** ROS node.  This simply means that roscore is being initialized on the rover pc.

![network_diagram](uploads/6c4d716438358cf5b423230a16998042/network_diagram.png)

***FIND IP ADDRESSES***

First identify the IP of the local pc by running `ifconfig`.
The second line of the output inet addr: will give you the local IP.
Be sure to do this for both the slave and master PC and make note of what each IPs are set to.

***SET .bashrc FILE***

To edit the .bashrc file run the command `nano .bashrc` (or use whatever text editor you'd like).

For the .bashrc file on the **master** pc add each of the following lines to the bottom: <br/>
`export ROS_MASTER_URI=http://localhost:11311/`<br/>
`export ROS_HOSTNAME=<master pc ip address>`<br/>
`export ROS_IP=<master pc ip address>`.<br/>

Save your changes and source the file to bring the changes into your current terminal instance `source .bashrc`.

For the .bashrc file on the **slave** pc add each of the following lines to the bottom: <br/>
`export ROS_MASTER_URI=http://<master pc ip address>:11311/`<br/>
`export ROS_HOSTNAME=<slave pc ip address>`<br/>
`export ROS_IP=<slave pc ip address>`.<br/>

Save your changes and source the file to bring the changes into your current terminal instance. `source .bashrc`

In case you'd like to test your connection first run `roscore` on the master pc then launch an arbitrary ROS node on the slave PC. You should be able to run `rosnode list` on either pc and see both /rosout and whichever node you launched. 


NOTE: I'm thinking of making a short script to automate this and make this easier for anyone looking to quickly set this up and prove a connection.  Will update this wiki if this happens.

Sources for more information on the topic:<br/>
https://razbotics.wordpress.com/2018/01/23/ros-distributed-systems/<br/>
https://risc.readthedocs.io/2-ros-network-wifi-ethernet.html<br/>
http://wiki.ros.org/ROS/Tutorials/MultipleRemoteMachines<br/>
https://robots.nootrix.com/diy-tutos/ros-networking/<br/>
https://husarion.com/tutorials/ros-tutorials/5-running-ros-on-multiple-machines/<br/>