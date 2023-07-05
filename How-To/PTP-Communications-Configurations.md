This document is used to track important configuration settings for the Long-Range Radios and Rover Computer. 

**Radios**

The radios we use are Cambium 900MHz PTP 450 Connectorized Radios.  These radios are managed through an embedded management agent / web server, it supports access via HTTP. Basically you connect to it like you would any other wireless router you might find sitting around. By doing this for Radio 1 (rover radio), you can manage settings such as the radio band and channel width.

The factory default assignments are:
-  Unique MAC address
- IP address of 169.254.1.1
- Subnet mask of 255.255.0.0
- Network gateway address of 169.254.0.0

The login to the radios are the following:
- Username: uorover
- Password: thisistheway       :nerd: 

**Radio 1**
- IP Addresses:192.168.1.1  **RESERVED**
- Subnet Mask: 255.255.0.0
- Gateway IP Address: 192.168.1.1
- Timing Master

**Radio 2**
- IP Addresses:192.168.1.2  **RESERVED**
- Subnet Mask: 255.255.0.0
- Gateway IP Address: 192.168.1.1
- Timing Slave

**Rover PC**
- IP Addresses:192.168.1.201  **RESERVED**
- Subnet Mask: 255.255.0.0
- Gateway IP Address: 192.168.1.1

**Base Station PC**
- IP Addresses:192.168.1.181  **RESERVED**
- Subnet Mask: 255.255.0.0
- Gateway IP Address: 192.168.1.1

This [link](https://www.cambiumnetworks.com/wp-content/uploads/2019/01/PMP_PTP-450-Series-User-Guide_Release-16_pmp-2384_000v005.pdf) is a thorough manual on the Cambium Radios. 
Pro tip: Only pay attention to references to the PTP450 backhaul AP/BHM model. Other products are covered in this document and are not relevant.