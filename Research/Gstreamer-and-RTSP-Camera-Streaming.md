`v4l2-ctl --list-devices`

`v4l2-ctl --device /dev/video0 --list-formats-ext`

`gst-launch-1.0 -v v4l2src device=/dev/video0 ! image/jpeg, width=640, height=480, framerate=30/1 ! jpegdec ! videoconvert ! xvimagesink`

`gst-launch-1.0 -v v4l2src device=/dev/video0 ! "image/jpeg, width=640, height=480, framerate=30/1" ! decodebin tune=zerolatency ! x264enc speed-preset=superfast ! rtph264pay ! udpsink host=192.168.1.201 port=5001`

`sudo gst-launch-1.0 -v udpsrc port=5001 ! "application/x-rtp, encoding-name=H264, payload=96" ! rtph264depay ! queue ! decodebin ! queue ! videoconvert ! autovideosink`

`gst-launch-1.0 -v udpsrc port=5001 ! "application/x-rtp, encoding-name=H264, payload=96" ! rtph264depay ! queue ! decodebin ! queue ! videoconvert ! autovideosink`