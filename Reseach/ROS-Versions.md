## Main versions

### ROS 1 - Kinetic
* Most recent version (Released May 23rd, 2016)
* EOL - May, 2021

### ROS 1 - Melodic
* Most recent version (Released May 23rd, 2018)
* EOL - May, 2023

### ROS 2 - Dashing
* Most recent version (Released May 31st, 2019)
* EOL - May, 2021
* Everything about ROS 2 [https://fkromer.github.io/awesome-ros2/](https://fkromer.github.io/awesome-ros2/)
* Isn’t really supported by the community (package wise, since it doesn’t support ROS 1 packages), most of the packages
below are not supported

## Potential useful ROS packages

<table>
    <tr>
        <td rowspan="2">
            <strong>Category</strong>
        </td>
        <td rowspan="2">
            <strong>ROS Package</strong>
        </td>
        <td rowspan="2">
            <strong>Purpose</strong>
        </td>
        <td colspan="3">
            <strong>Availability</strong>
        </td>
    </tr>
    <tr>
        <td>Kinetic</td>
        <td>Melodic</td>
        <td>Dashing</td>
    </tr>
    <tr>
        <td rowspan="3">GUI</td>
        <td>rqt <br> (<a href="http://wiki.ros.org/rqt">http://wiki.ros.org/rqt</a>)</td>
        <td>Easily create a UI for ROS in Python.</td>
        <td>:heavy_check_mark:</td>
        <td>:heavy_check_mark:</td>
        <td>:heavy_check_mark:</td>
    </tr>
    <tr>
        <td>roslibjs <br> (<a href="http://wiki.ros.org/roslibjs">http://wiki.ros.org/roslibjs</a>)
        </td>
        <td>Create a UI in HTML/JavaScript.
            <p>
                Can easily be integrated within a dynamic web framework (ie React, Angular).
        </td>
        <td>:heavy_check_mark:</td>
        <td>:heavy_check_mark:</td>
        <td>:heavy_check_mark:</td>
    </tr>
    <tr>
        <td>rosbridge_suite <br> (<a href="http://wiki.ros.org/rosbridge_suite">http://wiki.ros.org/rosbridge_suite</a>)
        </td>
        <td>Needed for roslibjs to request ROS information via its JSON API</td>
        <td>:heavy_check_mark:</td>
        <td>:heavy_check_mark:</td>
        <td>:x:</td>
    </tr>
    <tr>
        <td rowspan="3">Sensors</td>
        <td>gps <br> (<a href="http://wiki.ros.org/gps_common">http://wiki.ros.org/gps_common</a>)
        </td>
        <td>GPS message type</td>
        <td>:heavy_check_mark:</td>
        <td>:heavy_check_mark:</td>
        <td>:grey_question:</td>
    </tr>
    <tr>
        <td>android_core <br> (<a
                href="http://wiki.ros.org/android_core">http://wiki.ros.org/android_core</a>)
        </td>
        <td>Could use with ros_android_sensors (which is not available on ROS Melodic) <a href="https://github.com/yycho0108/ros_android_sensors">https://github.com/yycho0108/ros_android_sensors</a> to get data (GPS and IMU) from an android phone
        </td>
        <td>:heavy_check_mark:</td>
        <td>:x:</td>
        <td>:grey_question:</td>
    </tr>
    <tr>
        <td>rp_lidar <br> (<a href="http://wiki.ros.org/rplidar">http://wiki.ros.org/rplidar</a>)
        </td>
        <td>Handles basic 2D laser scanners</td>
        <td>:heavy_check_mark:</td>
        <td>:heavy_check_mark:</td>
        <td>:grey_question:</td>
    </tr>
    <tr>
        <td>Arduino
        </td>
        <td>rosserial <br> (<a href="http://wiki.ros.org/rosserial">http://wiki.ros.org/rosserial</a>)
        </td>
        <td>Serial communication between devices and ROS (can be used to communicate between ROS and arduino sensors)</td>
        <td>:heavy_check_mark:</td>
        <td>:heavy_check_mark:</td>
        <td>:grey_question:</td>
    </tr>
    <tr>
        <td rowspan="5">Camera</td>
        <td>librealsense2 <br> (<a href="http://wiki.ros.org/librealsense2">http://wiki.ros.org/librealsense2</a>)
        </td>
        <td>Intel realsense drivers</td>
        <td>:heavy_check_mark:</td>
        <td>:x:</td>
        <td>:heavy_check_mark:</td>
    </tr>
    <tr>
        <td>realsense2_camera <br> (<a
                href="http://wiki.ros.org/realsense2_camera">http://wiki.ros.org/realsense2_camera</a>)
        </td>
        <td>Intel realsense camera node publishers</td>
        <td>:heavy_check_mark:</td>
        <td>:x:</td>
        <td>:heavy_check_mark:</td>
    </tr>
    <tr>
        <td>openni_launch <br> (<a href="http://wiki.ros.org/openni_launch">http://wiki.ros.org/openni_launch</a>)
        </td>
        <td>Kinect drivers</td>
        <td>:heavy_check_mark:</td>
        <td>:heavy_check_mark:</td>
        <td>:grey_question:</td>
    </tr>
    <tr>
        <td>libfreenect <br> (<a href="http://wiki.ros.org/libfreenect">http://wiki.ros.org/libfreenect</a>)
        </td>
        <td>Kinect drivers</td>
        <td>:heavy_check_mark:</td>
        <td>:x:</td>
        <td>:grey_question:</td>
    </tr>
    <tr>
        <td>usb_cam <br> (<a href="http://wiki.ros.org/usb_cam">http://wiki.ros.org/usb_cam</a>)
        </td>
        <td>USB camera drivers</td>
        <td>:heavy_check_mark:</td>
        <td>:heavy_check_mark:</td>
        <td>:grey_question:</td>
    </tr>
    <tr>
        <td>Controller</td>
        <td>joy <br> (<a href="http://wiki.ros.org/joy">http://wiki.ros.org/joy</a>)
        </td>
        <td></td>
        <td>:heavy_check_mark:</td>
        <td>:heavy_check_mark:</td>
        <td>:heavy_check_mark:</td>
    </tr>
    <tr>
        <td rowspan="3">Vision</td>
        <td>opencv3 <br> (<a href="http://wiki.ros.org/opencv3">http://wiki.ros.org/opencv3</a>)
        </td>
        <td></td>
        <td>:heavy_check_mark:</td>
        <td>:x:</td>
        <td>:grey_question:</td>
    </tr>
    <tr>
        <td>vision_opencv <br> (<a href="http://wiki.ros.org/vision_opencv">http://wiki.ros.org/vision_opencv</a>)
        </td>
        <td>OpenCV2</td>
        <td>:heavy_check_mark:</td>
        <td>:heavy_check_mark:</td>
        <td>:heavy_check_mark:</td>
    </tr>
<tr>
<td>rviz <br> (<a href="http://wiki.ros.org/rviz">http://wiki.ros.org/rviz</a>)</td>
        <td></td>
        <td>:heavy_check_mark:</td>
        <td>:heavy_check_mark:</td>
        <td>:heavy_check_mark:</td>
</tr>
</table>