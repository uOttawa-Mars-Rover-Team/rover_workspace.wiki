**Radios**

The radios we use are Cambium 900MHz PTP 450 Connectorized Radios.  These radios are managed through an embedded management agent / web server, it supports access via HTTP. Basically you connect to it like you would any other wireless router you might find sitting around.

The factory default assignments are:
-  Unique MAC address
- IP address of 169.254.1.1
- Subnet mask of 255.255.0.0
- Network gateway address of 169.254.0.0

The login to the radios are the following:
- Username: uorover
- Password: thisistheway       :nerd: 

**Radio 1**
- IP Addresses:192.168.1.201
- Subnet Mask: 255.255.0.0
- Gateway IP Address: 192.168.1.1
- Timing Master

**Radio 2**
- IP Addresses:192.168.1.202
- Subnet Mask: 255.255.0.0
- Gateway IP Address: 192.168.1.1
- Timing Slave

This [link](https://www.cambiumnetworks.com/wp-content/uploads/2019/01/PMP_PTP-450-Series-User-Guide_Release-16_pmp-2384_000v005.pdf) is a thorough manual on the Cambium Radios. 
Pro tip: Only pay attention to references to the PTP450 backhaul AP/BHM model. Other products are covered in this document and are not relevant.