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
Within Linux, the rover PC should be assigned a static IP address of 192.168.1.201 when connected directly to the radio over ethernet.

* IP Addresses:192.168.1.201
* Subnet Mask: 255.255.0.0
* Gateway IP Address: 192.168.1.1


## ROS network environment variables
***SET .bashrc FILE***

To edit the .bashrc file run the command `nano ~/.bashrc` (or use whatever text editor you'd like). Add each of the following lines to the bottom of the file:

    export ROS_MASTER_URI=http://localhost:11311/
    export ROS_HOSTNAME=192.168.1.201
    export ROS_IP=192.168.1.201

After making the edit, run `source ~/.bashrc` for the changes to take place in your current bash environment.

This method follows the guidelines provided from the [ROS Networking for Multiple PC's](How To/ROS Networking for Multiple PC's) page.
## Symbolic links
We've opted to use symlinks to more reliably identify the USB devices being connected and disconnected to the rover PC.

To create this file run the following command `sudo nano /etc/udev/rules.d/99-usb-serial.rules`, copy the following into the file and save.

    # set up symlinks to make arduinos easier to identify in /dev
    
    # Example symlink using serial as an identifier attribute
    KERNEL=="ttyACM*", ATTRS{serial}=="556393031353516071E0", SYMLINK+="genuine_uno"

    # rover drive system arduino nano
    KERNEL=="ttyUSB*", ATTRS{idProduct}=="7523", SYMLINK+="drive_nano"

Reload the udev rules by running `udevadm control --reload-rules`.

If everything went well you should be able to find the newly creating symlink in /dev `ls /dev | grep genuine` or `ls /dev | grep drive`

**_Note_**: The symlink for "rover drive system arduino nano" should be using ATTRS{serial} (unique to the board) rather than ATTRS{idProduct} (unique to the nano boards), we should change this ASAP.

More info on creating symlinks [here](https://msadowski.github.io/linux-static-port/)

### Nano Symlinks

The symlink used to identify the drive Arduino Nano (named `drive_nano`) doesn't identify the Nano via the serial number. It uses `ATTRS{idProduct}`. The Arduino Nano that we have doesn't seem to have a serial number to be used for identification in the symlink. This _could_ be because it's not a genuine Arduino Nano and uses the CH340 chip, according to [this](https://arduino.stackexchange.com/questions/6617/setting-serial-number-on-ch340-usb-serial-device) stackexchange post.

If more Arduino Nanos were to be used that don't have serial numbers to be identified by, the following links could be helpful to find workarounds:

https://arduino.stackexchange.com/a/31958

https://arduino.stackexchange.com/a/14668

https://docs.arduino.cc/learn/programming/eeprom-guide

https://playground.arduino.cc/Linux/Udev/