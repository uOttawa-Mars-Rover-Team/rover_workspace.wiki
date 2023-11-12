# 1. Set up an Ubuntu 22.04 Virtual Machine (VM)

For Windows users, follow the instructions below. For MacOS users, see the [Mac ARM setup wiki](https://gitlab.com/uorover/rover_workspace/-/wikis/Training/Rover-Environment-Setup-for-Mac-ARM-users) to set up your VM, then return here to continue steps 2 and onwards on your new VM.

1. [Install VirtualBox](https://www.virtualbox.org/wiki/Downloads). Choose the applicable package from VirtualBox 7.0.10 platform packages.
2. Follow [this guide](https://ubuntu.com/tutorials/how-to-run-ubuntu-desktop-on-a-virtual-machine-using-virtualbox#1-overview) to set up an Ubuntu 22.04 VM. The ISO can be found [here](https://ubuntu.com/download/desktop) (choose Ubuntu 22.04.3 LTS). 

**Notes:**
* Downloading the Ubuntu image takes a while.
* Set up the VM exactly like suggested by the instructions, but configure to your computer: 
  * Provide 4GB (4096 MB) of RAM if your host machine (your computer) has 8GB.
  * Allocate 25GB - 40GB of space depending on your computer's available storage.
* For your convenience (when you are running your VM post-install)
  * Enable copy paste on the VM: Devices > Shared Clipboard > Bidirectional
  * Enable drag & drop on the VM: Devices > Drag and Drop > Bidirectional

**Troubleshooting:**

For the error "YourUser is not in the sudoers file. This incident will be reported."
* Nothing is being reported don't worry
* Follow the solution (1st answer) [here](https://superuser.com/questions/1623376/how-can-i-make-my-own-account-a-sudoers-on-virtualbox). After running the adduser command you can hit `Ctrl + D` and then `enter` to resume normal boot.

For a package upgrade issue with the following message: "The following security updates require Ubuntu Pro with 'esm-infra' enabled:"
* See the answers [here](https://askubuntu.com/questions/1452299/im-getting-the-message-the-following-security-updates-require-ubuntu-pro-with)

# 2. Install ROS2 Humble
From this step onwards, run commands and install on your Ubuntu 22.04 VM.

[ROS2 Humble install instructions here](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html). Follow instructions from "Setup Sources" up to and including "Environment setup".

**Notes:**
* Hit `Y` or `enter` if prompted throughout installation.
* For the commands in the green fields, copy each line individually.
* For "Install ROS 2 packages", choose Desktop Install (`sudo apt install ros-humble-desktop`). This part takes a while. Then install the dev tools (`sudo apt install ros-dev-tools`).

# 3. Install Git
[Instructions here](https://www.atlassian.com/git/tutorials/install-git#linux). Follow the 3 steps under "Debian/Ubuntu (apt-get)". Hit `Y` or `enter` if prompted throughout installation.

# 4. Clone the uORover repository
Clone the repo to your home directory:
1. `cd ~ && git clone https://gitlab.com/uorover/rover_workspace.git`
2. `cd rover_workspace`
3. `git checkout ros2-testing`
4. `cd scripts`
5. `./full_setup.sh`

# 5. Run supporting installations
* Install the pip package management system: run `sudo apt install python3-pip`
* Install colcon: run `sudo apt install python3-colcon-common-extensions`
* Install node.js
   * Use option 2 from [these instructions](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-22-04).
   * Use version 18.17.0, npm 9.6.7 (not strictly necessary)
   * Run `sudo apt autoremove` if necessary
   * See node.js additional distribution & install details [here](https://github.com/nodesource/distributions/blob/master/README.md#ubuntu-versions) under Debian and Ubuntu based distribution > Installation Instructions. If you follow these install instructions, set NODE_MAJOR=18.