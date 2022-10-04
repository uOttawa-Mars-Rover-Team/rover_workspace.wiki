This page describes the procedure for how to setup and run the software on our rover.

# Things to Do Before You Test

1. Remember to charge the rover's batteries. (Your test won't get very far if the power source for our rover is dead. :) )
2. Check that JMTS will be open or somebody will be there to open it for you.
3. It bares mentioning somewhere in this document, that you make sure you take any proper safety precautions you think are applicable. 

# Things You Will Need

We will have some of this at the bay but not all. Since things can get lost it's probably best to make sure you have all this unless you know it's there.

* USB mouse and Keyboard
* Screen with HMDI cord and power cord for screen (can normally borrow another team's if ours isn't there as long as you put it back where you found it)
* An adapter from HDMI to micro HDMI? (if the Pi is a Pi 4 it will have a micro HDMI port not a full HDMI, I don't remember which one we have)
* Pi SD card with image flashed onto it
* Logitech or Xbox gamepad to operate drive system (I think we have one there)
* Backup power source for Pi (Pi takes power via Micro USB ONLY)
* Any hardware other you need for the test

## Where is Everything Else?

The GNC team stuff is stored in the upper grey cabinets at the back of the bay above the desk. These cabinets contain all our spare sensors, cameras, USB hubs, Arduinos, Jetson, Pi, comms cables etc. The comms cables and anything needed for comms is in the cardboard box marked 'Comms'. For now, the Pi is also stored in that box so it isn't lost. __PLEASE DO NOT LOOSE THAT BOX OR ANYTHING IN IT.__ I will cry. Our rover doesn't work without that stuff.

There should also be an assorted array of USB cables and gamepads in one of the drawers on the left side of the desk. These do not include the spare cables used for Arduinos. Those should be stored with the Arduinos in the upper cabinets.

As a courtesy to your future self and everybody else on the team, if you take something for a test and it isn't staying on the rover, please put it back where you found it. This will help keep us from loosing quite so much stuff. (We loose so much useful stuff... if anybody ever finds that spare neo GPS, message me please.)

# 1 Setup
## 1.1 Setup Pi

1. Plug the SD card into the Pi. The SD serves as the PI's hard-drive. It has the OS and everything we need to run the Pi. This must already be flashed or setup prior to this step. An image of the default SD card setup is available __TODO: add link__ here with instructions to flash it here __TODO: add link__.
2. Plug the mouse and keyboard into the USB ports on the end of the Pi.
3. Plug the screen into the HDMI port. Plug the screen's power cord in.
4. Plug the rover's batteries in and make sure the rover has power. (The e-stop, big red switch, may need to be turned off before we get power, IDK)
5. There should be two jumper cables loose on the rover (at the time of writing they were yellow and green). They are connected to the little Voltage Regulator Module on the side of the rover. These will provide power for the Pi. They need to be connected to the 5V and Gnd pins on the Pi. (See diagram below, top right.) At the time of writing the green cable goes to Gnd and the yellow cable goes to 5V. Be careful to not get them flipped, the Pi might get not take it well. Once it's plugged in, you should see an LED beside the power cable on the Pi turn on. The word power will be written beside it. This will indicate that the Pi has power.
![image](uploads/d2aefff1047dce6c53d9d8da91ee609e/image.png)
6. Give the Pi a couple minutes to start up. On the screen you should see a bunch of colours and then the raspberry Pi logo.
7. You should eventually reach an Ubuntu login screen. The Pi's current password is 'password'.
8. You may need to update the current date and time. Run ```date``` in the command line, or check the clock on the top of the screen to see what the Pi currently thinks it is. Then run ```sudo date --set="2015-09-30 10:05:00"``` with the correct time and date. Please see [this post](https://askubuntu.com/questions/679988/how-to-change-ubuntus-server-date-and-time-via-command-line) for more info.
9. If you plan to pull from our git repo or update/install software you will need to connect to wifi. On the top right of the screen you should be able to see the current connection status. If there is no little wifi symbol or it has a question mark, you are not connected. To connect to a wifi network open Settings > Wifi and select the network you want to connect to.

__NOTE:__ We will not have Wifi at a competition so make sure the rover has the latest code before we go. 

## 1.2 Setup Radios
(include dashboard?) Not needed for the 7th.

1. Plug them in (PoE and LAN connections).
2. Plug in all USBs to Pi.
2. plug in monitor, keyboard and mouse to Pi.
3. Connect power to pi.
4. Make sure Estop is off and plug in battery.
5. Turn on Estop. Power lights should turn on.
6. check the connection (check for loose wires), radios take a bit to talk to each other. Try pinging the other address from each computer. Can connect to radio's IP on the browser the connect radio status.

## 1.3 Setup Rover

1. Plug the Arduino connected to the drive system into the Pi.
2. In the future, we will also need to plug in: Arduino connected to GPS and IMU, Realsense Stereo Camera + other assorted arm /life detection cameras, Life Detection Arduino, Arm Arduino, etc.

# 2 Run the Software

We run the software on the Rover pretty much the same way we run it on our laptops for development.

**NOTE:** If not using radios, make sure to run ```nano ~/.bashrc``` and make sure that any lines referring to ```ROS_MASTER_URI```, ```ROS_HOSTNAME``` and ```ROS_IP``` are commented out. These are used for the radios so that ROS knows where it needs to send messages to. If you don't have radios it will just cause problems.

1. Navigate to rover_workspace on the Pi. ```cd ~/rover_workspace```
2. Use ```git branch``` to check which branch of the software you are currently on.
3. Use ```git checkout <branch-name>``` to checkout to the correct branch. Hint: you may need to use ```git fetch``` to get any new branches that have been created since the last time the rover Pi was on.
4. Run ```git pull``` to get any new code updates to that branch.
5. Build and run ROS as you normally would. (NOTE: eventually, we will have a roslaunch file for the rover, but as of now, we don't). Run ```source /opt/ros/melodic/setup.bash```, ```catkin_make```, and ```source ./devel/setup.bash```.
6. To run the drive system software make sure you are on the ```teleop_twist_joy``` branch and use the roslaunch file drive launch. To launch the drive system correctly run ```roslaunch teleop_twist_joy drive.launch```. Make sure you have a gmaepad plugged into the Pi. (In competition the gamepad would be plugged into our base station computer) I'm not sure which buttons do what on the remote. So please record them and tell me if you can. There may also be a deadman switch you need to hold down to be able to command anything?

Hint: the ROS Cheat Sheet Page may be helpful for debugging. It includes the commands to view which messages are publishing and what. It is available [here](https://gitlab.com/uorover/rover_workspace/-/wikis/Training/ROS-Cheat-Sheet).