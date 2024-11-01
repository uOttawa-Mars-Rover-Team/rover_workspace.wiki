# Hardware
The Jetson lacks a built-in RTC battery, we soldered a battery holder and 3D-printed a [custom base](https://uottawa.sharepoint.com/sites/uORover/Shared%20Documents/UOR24/Design%20Files/1%20-%20CNS/5.%20Electronics/AcrylicElectronicsBox/UOR24-CNS-5-P-016-Jetson_Orin_Enclosure?csf=1&web=1&e=fdsMUC) for it.

![](uploads/Jetson_hardware/external.jpg)

![](uploads/Jetson_hardware/internal.jpg)

For the battery holder, it can hold up to two CR2032 batteries in series. However, since the real-time clock only requires 3 volts, we use a battery-shaped conductor to complete the circuit with a single battery.

![](uploads/Jetson_hardware/battery_holder.jpg)

>***Note**: The battery holder has "+" and "-" sign to indicate polarity. Ensure the **positive side** of the battery **faces the "+" sign** or the negative side faces the "-" sign. The battery-shaped conductor can be placed in either slot.

# Software

The operating system time is synchronized using the system service "systemd-timesyncd", which is configured by default to use Ubuntu's NTP (Network Time Protocol) servers. Additionally, the hardware clock on the Jetson is set to match the system clock.
