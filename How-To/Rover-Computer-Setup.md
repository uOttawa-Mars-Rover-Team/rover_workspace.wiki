# Pre-Built Image
The following is an image of the microSD card used for the uO Rover computer through the 2019-2021 seasons. It targets a Raspberry Pi 3 Model B+ and uses Ubuntu MATE 18.04 as an OS. It has not been tested on other revisions of Raspberry Pi's.

Private Drive [Link](https://uottawa.sharepoint.com/sites/uORover/Shared%20Documents/Remote%20Operations/Basestation%20%26%20Rover%20Images/rover-pc.gz?csf=1&web=1&e=0rrEn2)

User/Password: pi3/password

In order to reflash an SD card with the image you can follow steps 1,3, and 4 at this [LINK](http://pi.bek.no/cloneSDcard/). Note, these steps will work on Linux/MacOS.
# Installing and Setting Up For a New Target
In the event the pre-built image is not compatible with the target hardware a new install of Ubuntu 18.04 will need to be created. The following steps should get you 90% of the way there however you'll most likely have to deal with the odd bug.

The steps to follow in this process would be:
1. Install Ubuntu 18.04 onto the new target hardware.
2. Clone the rover_workspace onto the file system of the new target hardware. (Check out the "Getting Started" section of the main readme)
3. Set Linux-specific network configurations, ROS network environment variables, and symbolic links. **THIS LAST STEP IS VERY IMPORTANT**

## Linux-specific network configurations

## ROS network environment variables
***SET .bashrc FILE***

To edit the .bashrc file run the command `nano ~/.bashrc` (or use whatever text editor you'd like). Add each of the following lines to the bottom of the file:

      export ROS_MASTER_URI=http://localhost:11311/
      export ROS_HOSTNAME=192.168.1.201
      export ROS_IP=192.168.1.201

After making the edit, run `source ~/.bashrc` for the changes to take place in your current bash environment.

This method follows the guidelines provided from the [ROS Networking for Multiple PC's](How To/ROS Networking for Multiple PC's) page.
## Symbolic links