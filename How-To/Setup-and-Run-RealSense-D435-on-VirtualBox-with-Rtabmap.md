A quick set up steps I had to follow to get the RealSense D435 working on my VirtualBox (with rtabmap). It is not necessarily complete.

# Connect The Camera and Run Rtabmap nodes
1. Plug the camera in via usb to your laptop.
2. In the top left corner of your VirtualBox, click Devices > USB > Intel(R) RealSense(TM) Depth Camera 435 and make sure it is checked. Try clicking it if it is not. See problem 1 if the camera does not connect.
For VMware, look in the top left corner. Click Player > Removable Devices > Intel(R) RealSense(TM) Depth Camera 435 and make sure that it says "Disconnected (Connected to host)". If it isn't, connect it. See problem 1 if the camera does not connect.
3. Now for rtabmap. Run `sudo apt-get install ros-melodic-rtabmap-ros` and `sudo apt-get install ros-melodic-realsense2-camera` to install the correct packages.   
4. Now to start the correct nodes. See this tutorial: http://wiki.ros.org/rtabmap_ros/Tutorials/HandHeldMapping
Run 
```
$ roslaunch realsense2_camera rs_camera.launch align_depth:=true
``` 
in one terminal. If the terminal prints an error like: 
``` 
21/09 00:29:45,089 ERROR [140173394786048] (handle-libusb.h:51) failed to open usb interface: 0, error: RS2_USB_STATUS_ACCESS
 21/09 00:29:45,110 WARNING [140173428356864] (rs.cpp:304) null pointer passed for argument "device"
[ WARN] [1600619385.110816284]: Device 1/1 failed with exception: failed to set power state
[ERROR] [1600619385.110863734]: The requested device with  is NOT found. Will Try again.
```
Please see problem 2.  
If the terminal prints out a many-line block of warnings, all similar to this:
```
(messenger-libusb.cpp:42) control_transfer returned error, index: 768, error: Resource temporarily unavailable, number: 11
```
Ignore it (for now) and open another terminal window, then continue to step 5.

5. Now run 
```
$ roslaunch rtabmap_ros rtabmap.launch \
    rtabmap_args:="--delete_db_on_start" \
    depth_topic:=/camera/aligned_depth_to_color/image_raw \
    rgb_topic:=/camera/color/image_raw \
    camera_info_topic:=/camera/color/camera_info \
    approx_sync:=false
```
You should see a window open up like what is seen at the end of the tutorial linked above. If there is a long block of errors, the RTAB-Map shows black, and you had the block of warnings mentioned in the previous step, see problem 3.

# Problems

## Problem 1: If the Camera is not checked and does not connect after clicking...
1. Shutdown the VM.
2. Go to the Virtual Box Manager (Where the VM is started from) and select Settings > USB.
3. Try to enable USB 3.0 controller.
4. If the controller is enabled, skip the rest of these steps. If not, continue.
5. You need to install the Oracle VM Extension Pack.
See this link: https://www.nakivo.com/blog/how-to-install-virtualbox-extension-pack/
Select the correct version based on your VirtualBox version from here: https://download.virtualbox.org/virtualbox/
Basically, download the correct extension version (for ex. I downloaded Oracle_VM_VirtualBox_Extension_Pack-6.0.12.vbox-extpack) and run it. VirutalBox should open and install it. Otherwise follow the instructions linked above.

## Problem 2: The realsense package can't find the camera...
Please see this github issue: https://github.com/IntelRealSense/realsense-ros/issues/1408
1. Go to /etc/udev/rules.d/ and check if you are missing 99-realsense-libusb.rules
2. If you are missing the file, copy the file from https://github.com/IntelRealSense/librealsense/blob/master/config/99-realsense-libusb.rules into the directory.
3. Try disconnecting and reconnecting the camera.

## Problem 3: The camera's feed in RTAB-Map is black and there is a long block of errors after running step 5
Please see this github issue: https://github.com/IntelRealSense/realsense-ros/issues/1663
1. Go to the terminal where step 4 was run, kill it (Ctrl+C), then run this:
```
$ roslaunch realsense2_camera rs_camera.launch align_depth:=true inital_reset:=true
```
This will not get rid of the warning/errors but should allow the camera to function.

2. Kill then rerun step 5.

Note: the new roslaunch file will be needed to be run every time for step 4.