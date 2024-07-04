# Camera Symlinks by Path

The following describes symlinks that can be used to access camera/video devices (i.e. symlinks that point to /dev/video0, etc.) plugged into the USB ports of the Jetson (Orin Nano) or any of the USB hubs listed below. These symlinks allow for camera/video devices that are plugged into a specific USB port to be identified with a static symlink. This means that as long as you plug a camera into a specific USB port, it can be reliably identified under /dev/ (regardless of the order cameras were plugged into the Jetson/computer). This can be especially useful if a set of rules (e.g. from `99-usb-serial.rules`) that uses device attributes (e.g. serial number, etc.) can't be used to reliably identify devices with symlinks.


## Jetson USB-A Ports V4L Symlinks
(When looking towards USB ports head on, with Jetson upright)
(under /dev/v4l/by-path/)
- TopLeft: /dev/v4l/by-path/platform-3610000.usb-usb-0:2.1:1.0-video-index0
- BottomLeft: /dev/v4l/by-path/platform-3610000.usb-usb-0:2.2:1.0-video-index0
- TopRight: /dev/v4l/by-path/platform-3610000.usb-usb-0:2.3:1.0-video-index0
- BottomRight: /dev/v4l/by-path/platform-3610000.usb-usb-0:2.4:1.0-video-index0

## Anker USB Hub V4L Symlinks
(With Anker USB Hub flat and plugged into Jetson USB C, with logo text upright (not upside-down))
(refers to the USB-A ports)
- Left: /dev/v4l/by-path/platform-3610000.usb-usb-0:1.1:1.0-video-index0
- Right: /dev/v4l/by-path/platform-3610000.usb-usb-0:1.4:1.0-video-index0

## UGREEN USB Hub V4L Symlinks
(With Anker USB Hub flat and plugged into Jetson USB C, with logo text upright (not upside-down))
(refers to the USB-A ports)
- LeftMost: /dev/v4l/by-path/platform-3610000.usb-usb-0:1.1:1.0-video-index0
- LeftMiddle: /dev/v4l/by-path/platform-3610000.usb-usb-0:1.2:1.0-video-index0
- RigthMiddle: /dev/v4l/by-path/platform-3610000.usb-usb-0:1.3:1.0-video-index0
- RightMost: /dev/v4l/by-path/platform-3610000.usb-usb-0:1.4:1.0-video-index0
