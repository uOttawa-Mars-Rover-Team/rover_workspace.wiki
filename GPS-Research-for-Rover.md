# Terms
__Satellite Constellation__ – a group of satellites working together

__GNSS__ – Global Navigation Satellite System, the generic name that covers all satellite constellations used to provide global positioning to their users

__GPS__ – Global Positioning System, the American run satellite constellation which has more satellites in operation than GLONASS

__GLONASS__ – GLObal Navigation Satellite System, the Russian run satellite constellation which has better coverage over the northern and southern poles than GPS

__Beidou(BeiDou)__ – the system of two satellite constellations run by China, which mostly just covers Asia but is currently being expanded to cover the globe

__Galileo__ – the European Space Agency run satellite constellation

Commonly, GPS and GLONASS are used together to get the best results in terms of coverage as both Galileo and Beidou are relatively new.

# Improving the Rover’s GPS System
The current GPS for the Rover system is the Adafruit Breakout Board v2. According to the module’s datasheet on Adafruit’s website on page 15, it has an accuracy of +/-3.0 to 2.5m [[1]](https://cdn-shop.adafruit.com/datasheets/GlobalTop-FGPMMOPA6C-Datasheet-V0A-Preliminary.pdf). However, near the end of the basic wiring tutorial provided by Adafruit states that it will have an accuracy of +/- 5 to 10m [[2]](https://learn.adafruit.com/adafruit-ultimate-gps/direct-computer-wiring). GPS accuracy can be affected by its surroundings and the availability of satellites. Tall buildings especially form an effect known as urban canyon where signals from the satellites to the GPS bounce off a nearby tall building and cause the GPS to mistake its position.  

When the current GPS was tested outside of the STEM building in the courtyard between it, Marion and the Biosciences Complex the GPS coordinates bounced all around the courtyard, far outside the manufacturer’s promised +/-3.0m radius but within Adafruit’s +/-10m. This bounce may have been caused by the satellite signals bouncing off the tall buildings surrounding the courtyard and causing the GPS to misjudge its position. There should be no tall buildings around during the rover competitions so theoretically the GPS should preform much closer to the promised +/-3m. However, this will still leave a circle with a diameter of 6m where the rover may be. While this may be acceptable for a boat or plane that is many times larger than this area, our rover is only about a meter long. Fortunately, we have a few options that depend on how much the GPS is used by the rover during competition.  

The first and simplest option is to simply take many measurements from the GPS and average them out to hopefully achieve a more accurate set of coordinates. This would be the cheapest solution but will only be viable if accurate coordinates are not required often and getting good coordinates is not time sensitive. It would also mean that the GPS could not be used to determine the speed of the rover. The IMU is not able to determine velocity without high degrees of error to the point the value is unusable. It may be possible to use the motors on the wheels themselves to determine the velocity of the rover, but this method has not been investigated at this time.   

The second option is to change the GPS. Unassisted GPS is only accurate to +/-4.9m according to the American Government Specification [[3]](https://www.gps.gov/systems/gps/performance/accuracy/). However, several systems can be used to help improve the accuracy. One such system is called real-time kinematic (RTK) [[4]](https://en.wikipedia.org/wiki/Real-time_kinematic). It uses a base station in conjunction with the GPS receiver on the rover. The base station is a static point and is used to calculate the error on the rover’s coordinates. This is because two GPS receivers connected to the same satellites normally have the same error. This system would require two GPS receivers and software to do the corrections. There is an open source library/GUI called RTKlib that is widely used among those who use GPS for hobby that should be able to do the corrections in real-time [[5]](http://www.rtklib.com/). The program requires Windows to run although it can be recompiled and run on Ubuntu since it is written in C. This program would be run at the base station during competition along with one of the GPS receivers. GPS receivers that support RTK are more expensive then the current Adafruit GPS. A full list of receivers supported by RTKlib can be found on the OpenStreetMap Wiki [[6]](https://wiki.openstreetmap.org/wiki/RTKLIB-compatible_GPS_devices).  

However, a company called NavSpark [[7]](http://www.navspark.com.tw/) sells a breakout board with the SkyTraq GPS module that supports RTK for $70 (US) [[8]](http://navspark.mybigcommerce.com/ns-hp-gl-gps-glonass-rtk-receiver/). It is also available directly from SkyTraq for the same price [[9]](https://www.skytraq.online/product-page/ns-hp-gl-gps-glonass-rtk-receiver). Midway through the writing of this report the listing disappeared off the NavSpark webpage. This GPS receiver can do the corrections itself when connected to another of itself with one acting as a base station and the other as the rover. NavSpark has a tutorial with how to do it here [[10]](http://navspark.mybigcommerce.com/content/NS-HP-GL-User-Guide.pdf). It would also require an antenna, unlike the Adafruit GPS it does not come included. From the same company an antenna would cost $19 (US) [[11]](http://navspark.mybigcommerce.com/tri-band-gps-galileo-beidou-glonass-active-antenna/) and the SMA to U.FL connector, to connect the board to the antenna is $10 (US) [[12]](http://navspark.mybigcommerce.com/sma-to-u-fl-connector-cable-4pcs-set/). The same receiver can be used as both the base station an on the rover, thus the price for two receivers would be $198 (US) before shipping and any applicable taxes. The base station needs to transmit the corrections over radio to the rover. This may be an addition cost, or it may be possible to use the radio that will be used to do all the other communication with the rover. For testing and development purposes it is possible to connect the two receivers via wires, but this will not work on the final rover. The receivers will also need at least one serial to USB converter to allow the receivers to be programed and to interface the base station receiver with the base station computer. It may be worth getting a second one for the receiver on the rover as well so that both receivers could be interfaced with at the same time.   

NavSpark also has a tutorial to use its NS-RAW receiver (also $70) [[13]](http://navspark.mybigcommerce.com/ns-raw-carrier-phase-raw-measurement-output-gps-receiver/) and RTKlib which should get the accuracy down to cm or decimeter level accuracy, less than the size of the rover [[14]](http://www.navspark.com.tw/tutorial-4). Although, NS-RAW is an older GPS and it only uses the GPS constellation, not GPS and GLONASS. It would probably be better to use the NS-HP-GL mentioned above.   

U-blox also produces receivers that are commonly used by hobbists but they are many times more expensive.

# Links
[1] GPS Datasheet https://cdn-shop.adafruit.com/datasheets/GlobalTop-FGPMMOPA6C-Datasheet-V0A-Preliminary.pdf 

[2] Basic Wiring Tutorial by Adafruit https://learn.adafruit.com/adafruit-ultimate-gps/direct-computer-wiring 

[3] US Government website on GPS https://www.gps.gov/systems/gps/performance/accuracy/ 

[4] RTK definition https://en.wikipedia.org/wiki/Real-time_kinematic 

[5] RTKlib homepage http://www.rtklib.com/ 

[6] List of RTKlib supported GPS receivers https://wiki.openstreetmap.org/wiki/RTKLIB-compatible_GPS_devices 

[7] NavSpark Homepage http://www.navspark.com.tw/ 

[8] NS-HP-GL GPS/GLONASS receiver by NavSpark http://navspark.mybigcommerce.com/ns-hp-gl-gps-glonass-rtk-receiver/ 

[9] SkyTraq listing for NS-HP-GL GPS/GLONASS receiver https://www.skytraq.online/product-page/ns-hp-gl-gps-glonass-rtk-receiver 

[10] NS-HP-GL GPS/GLONASS user guide http://navspark.mybigcommerce.com/content/NS-HP-GL-User-Guide.pdf 

[11] Antenna (supports both GPS and GLONASS) by NavSpark http://navspark.mybigcommerce.com/tri-band-gps-galileo-beidou-glonass-active-antenna/ 

[12] SMA to U.FL converter by NavSpark http://navspark.mybigcommerce.com/sma-to-u-fl-connector-cable-4pcs-set/ 

[13] NS-RAW GPS receiver by NavSpark http://navspark.mybigcommerce.com/ns-raw-carrier-phase-raw-measurement-output-gps-receiver/ 

[14] NS-RAW and RTKlib Tutorial by NavSpark http://www.navspark.com.tw/tutorial-4 

