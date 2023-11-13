**This tutorial / wiki article applies to any user using an apple computer with MacOS and an ARM CPU**

This applies to any mac computer with the following processors:

* Apple M1
* Apple M2
* Apple M1 Pro
* Apple M1 Max
* Apple M1 Ultra 

**_\*\*This list is not exhaustive and the processors will change as apple continues making new M-series processors_**

# **TLDR**

TLDR: Install Ubuntu 22.04 Server for ARM using UTM. Come back if you have any issues for troubleshooting. Make sure to set the display as console-only to be able to go through the install.

## Intro:

There are multiple ways to setup your environment. Some of the main ways include: Dual-boot, emulation and, using a virtual machine (VM). The latter is recommended since it permits you to use your normal computer at the same time instead of needing to transfer all of the files you will need.

Emulation is also a possible solution since it permits your computer to emulate x86 code on its ARM CPU. The major downside to this is the serious performance dip which will occur. Most of the emulators do not offer the same performance level as Rosetta 2.

## VM setup:

In order to host the VM you can use multiple pieces of software, such as Parallels and UTM. UTM is recommended as it is free to download and it offers emulation if needed. 

You can download UTM here: https://mac.getutm.app or get it on the [Mac App Store](https://apps.apple.com/us/app/utm-virtual-machines/id1538878817).

OS: Use Ubuntu 22.04.3 LTS (Jammy Jellyfish) Server 64-bit ARM. The ISO can be found here: https://cdimage.ubuntu.com/releases/22.04/release/. The server version is the only ones which supports the ARM architecture. This means you will have to complete your initial setup using terminal instead of a GUI. Not to worry, we will go through installing the GUI later.

### VM installation instructions

 1. Download and install UTM.
 2. Download the Ubuntu 22.04 Server Arm .ISO
 3. Open UTM and select **Create a New Virtual Machine**.
 4. In the Start page, select **Virtualize** to continue.
 5. In the **Operating System** page, select **Linux**.
 6. On the Linux page, make sure both checkboxes are **not checked**, then navigate down to Boot ISO Image and click on **Browse…** . In the dialog which opens, navigate to, and select the .iso file you downloaded earlier. Finally, click on **Continue** to move forward.
 7. In the Hardware page, select the appropriate settings according to your computer hardware. Leave the Enable Hardware OpenGL Acceleration… box **unchecked**. I personally recommend keeping the suggested specs unless these eat up too much of your resources. Click on **Continue**, to go forward.
 8. In the **Storage** page, enter the desired amount of storage space for your VM. Allocate 25GB - 40GB of space depending on your computer's available storage. Click on Continue to go forward.
 9. Click on **Continue** in the **Shared Directory** page, this feature is not needed at the time of the install and you will be able to configure it at a later time (instructions lower).
10. In the Summary page, enter the desired name for your VM and be sure to select the **Open VM Settings checkbox**. The VM settings will need to be modified to continue with the installation. Review the current specs of your VM and if they meet your needs, click on **Save** to continue.
11. The VM settings window will open, navigate down to **Display**, and select **Console Only** as the **Type**. Click on **Save** to finish this part of the configuration. This is a very important step and will make it so that you can actually configure and use your VM until you install the GUI. If you do not do this step, when you boot your VM, you will be stuck on a black screen.
12. This concludes creating your VM.

### VM Initial Configuration

 1. Select your VM and click on the Play button to start it.
 2. The GNU Grub window will appear, Select Install Ubuntu Server and click Enter to continue.
 3. Select language
 4. Select location
 5. Select the Keyboard you prefer in the Configure the Keyboard screen.
 6. After you complete these steps, the OS will start installing on your VM. Your screen will show a loading bar as it goes through installing each needed component. This process may take a few minutes.
 7. After the installation is complete there are still a few more steps.
 8. Enter your hostname in the Configure the Network Screen. This is the name other computers and peripherals will see your VM as on your network. Click on Continue to go forward.
 9. Enter your Full name, this is the name used where your real name is needed on your computer. Click on Continue to go forward.
10. Enter your desired account name in the Setup users and passwords page. Click on to continue, and enter your desired password in the next screen. Click on Continue to move forward to the next section.
11. Select the correct timezone in the Configure the Clock page. Click on continue to move forward.
12. Select your preferred Partition disks. I personally chose the Guided – use entire disk and setup LVM option. Click on Enter to continue. When asked to format the drive, select Yes and when asked about the LVM, select Yes. Click on continue and Yes where needed.
13. After the last Continue in the Partition disks section, the system will start installing itself.
14. Once this finishes, you will be prompted with the Configure the package manager screem, click on continue. This will continue the configuration process.
15. Configure tasksel. You can pick whichever option you prefer, but I recommend selecting Install security Updates automatically.
16. In the Software Selection screen, you do not need to select any software. Click on continue to go forward. Click on enter to continue. You will see another loading bar, you can continue once it finishes.
17. The Finish the installation screen will appear. Be sure to eject your virtual CD-ROM before continuing. This can be done by selecting the CD icon in the upper right-hand corner of your screen. Click on that icon, select the ISO and click Eject. You can then Click Continue in the installer.

### Set up rover project software & repository:
To set up our project, see steps 2 and 3 from [the Windows setup guide](https://gitlab.com/uorover/rover_workspace/-/wikis/Training/Dev-Environment-Setup-(Windows)) as they are steps to be done within the VM and are therefore the same.

## Troubleshooting:
* For network issues within the VM, set UTM to bridged mode rather than shared mode.

### GUI Configuration

To get the Ubuntu-desktop interface, see the top response in [this link](https://askubuntu.com/questions/53822/how-do-you-run-ubuntu-server-with-a-gui).

For other Ubuntu GUI options, see [this blog](https://cloudzy.com/blog/how-to-install-gui-on-ubuntu-server/) containing GUI comparisons and installation steps, as well as some background info on Ubuntu Server version.

## Important details

*  Most important part of this process, is the use of the ARM version of Ubuntu as this enables the best performance (the only arm version of Ubuntu 22.04 is the server one)
* Since the server version is the one installed, there is no GUI out of the box. This means completing the install through the console and installing the GUI at a later point.
* Make sure you get the ARM version of the Server .ISO, the x86 version will not work.
* If you have any questions, feel free to Contact Olivier Caron by MS teams or email at ocaro009@uottawa.ca