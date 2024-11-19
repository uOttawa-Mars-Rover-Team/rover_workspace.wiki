# Notes

## Integration Manual

- _In its default configuration, the ZED-F9P will attempt to provide the best positioning accuracy
depending on the received correction data. It will enter RTK float mode shortly after it starts
receiving an input stream of RTCM correction messages. Once the rover has resolved the carrier
phase ambiguities, it will enter RTK fixed mode. When in this mode, the relative position accuracy
between base and rover can be expected to be correct to the cm-level._ - ZED-F9P_IntegrationManual_UBX-18010802.pdf
- _The time period between RTK float and RTK fixed operation is referred to as the convergence time. Note that the convergence time is affected by the baseline length as well as by multipath and satellite visibility at both rover and base station._ - ZED-F9P_IntegrationManual_UBX-18010802.pdf

## u-blox Antenna Band White Paper

(For reference, our ZED-F9P only supports the L1/L2 band)

- The L1 band has the most widespread support among all GNSS constellations.
- The L2 band operates at a lower-frequency than the L1 band and has the capacity to penetrate through clouds, trees, or urban obstacles.
- The L1 band also allows for a faster signal acquisition (lower TTFF (time to first
fix)) in comparison to the L2 and L5 bands.
- The L1/L5 band mix provides better accuracy in scenarios with weak or multipath signals (i.e. dense, urban environments).
- L1/L5 dual-band receivers consume more power than single-band receivers
- The L5 band is not yet widely supported by many satellites/constellations, but L2 is supported better
  - L5 support will likely improve in the future


## Misc

- A `3D/DGNSS` fix being outputted by the ZED-F9P likely means it's using [SBAS](https://en.wikipedia.org/wiki/GNSS_augmentation#Satellite-based_augmentation_system) for the fix, in comparison to a `3D` fix which likely doesn't make use of SBAS. This improves improving fix quality, but requires specific/additional satellites to be available ([source](https://discuss.ardupilot.org/t/gps-status-4-in-3dr-ublox-gps-how-is-it-differential-gps/14507/3)).

### RTK Float and RTK Fix

- The RTK `FLOAT` fix type is a precursor to getting to the RTK `FIX` fix type. The `FLOAT` fix type can have pretty good accuracy, even if `FIX` might be considered ideal. If the GPS is constantly staying in `FLOAT` and not moving to `FIX`, it might suggest that "the data is noisy or internally inconsistent, or otherwise lacking." For example, one of the antennas might be in a building, blocked by a building, in an area where there are lots of reflections, or in a position with a deficient a 360 degree view ([source](https://portal.u-blox.com/s/question/0D52p00008HNQ0bCAH/i-have-a-c099f9p-that-indicate-3ddgnssfloat-when-the-manual-saying-it-should-be-fixed-do-i-have-a-problem))

# Definitions

- **multipath error**: Errors that occur when satellite signals arrive at the receiver from different directions following different paths. They occur because the signals are diffracted or reflected by objects like buildings around the receiver rather than being received directly from the satellites. All satellite constellations are affected by it. ([source](https://www.u-blox.com/en/technologies/multipath-mitigation)).
- **baseline length**: _The distance between the reference station and the rover is called baseline length_ - ([source](https://content.u-blox.com/sites/default/files/products/documents/u-blox8-M8_ReceiverDescrProtSpec_UBX-13003221.pdf)).

# Resources
- Product page (u-blox ZED-F9P): https://www.u-blox.com/en/product/zed-f9p-module
- Product page (Sparkfun board): https://www.sparkfun.com/products/18292
- Product guide (Sparkfun): https://learn.sparkfun.com/tutorials/gps-rtk2-hookup-guide
- Integration Manual:
  - Latest Version (u-blox): https://content.u-blox.com/sites/default/files/ZED-F9P_IntegrationManual_UBX-18010802.pdf (or [ZED-F9P_IntegrationManual_UBX-18010802.pdf](uploads/3d1057fe913b3faa91d461d79a797285/ZED-F9P_IntegrationManual_UBX-18010802.pdf))
    - Appendix section C is useful to understand how to configure the base station and rover using u-center
  - Older version (u-blox, provided by Sparkfun): https://cdn.sparkfun.com/assets/learn_tutorials/8/5/6/ZED-F9P_Integration_Manual.pdf (or [ZED-F9P_Integration_Manual.pdf](uploads/1d0109b5d91df834054255dc0a3f0fa8/ZED-F9P_Integration_Manual.pdf))
    - sections 3.5.8 and 3.5.9 are useful to understand how to configure the base station and rover using u-center
- Datasheets:
  - ZED-F9P: https://cdn.sparkfun.com/assets/f/8/d/6/d/ZED-F9P-02B_DataSheet_UBX-21023276.pdf (or [ZED-F9P-02B_DataSheet_UBX-21023276.pdf](uploads/cf146dc3be90c939580d6c964acdc21b/ZED-F9P-02B_DataSheet_UBX-21023276.pdf))
  - ANN-MB-00 Antenna: https://cdn.sparkfun.com/assets/1/8/f/f/0/ANN-MB_DataSheet__UBX-18049862_.pdf (or [ANN-MB_DataSheet__UBX-18049862_.pdf](uploads/1b37869549ec8d024d03ee4d2a210a0c/ANN-MB_DataSheet__UBX-18049862_.pdf))
- u-center Guide: https://content.u-blox.com/sites/default/files/u-center_Userguide_UBX-13005250.pdf (or [u-center_Userguide_UBX-13005250.pdf](uploads/62452f71132e660aa836239da7782433/u-center_Userguide_UBX-13005250.pdf))
- u-center software: https://www.u-blox.com/en/product/u-center
- u-blox Antenna Band White Paper: https://content.u-blox.com/sites/default/files/documents/GPS-signals-migration-wp.pdf (or [GPS-signals-migration-wp.pdf](uploads/9eb58cd7c093c16ed3833f9b39a3fab0/GPS-signals-migration-wp.pdf))
- Configurations for the ZED-F9P (using ZED-F9P L1/L2 HPG 1.50 firmware):
  - Default/starting configuration (to keep as reference): [zed-f9p_l1-l2-hpg-1.50-firmware_base-config.txt](uploads/c8572665cae0d90bc0826a183a91605a/zed-f9p_l1-l2-hpg-1.50-firmware_base-config.txt)
  - Base station configuration after setup with steps from section 3.5.8 of the older zed-f9p integration manual (with UBX msgs containing status being outputted): [base-station-config_ublox-old-manual_ubx-msgs.txt](uploads/f5fcd15441ea2ddd63818e5dbf43226a/base-station-config_ublox-old-manual_ubx-msgs.txt)
  - Base station configuration after setup with steps from appendix section C of the latest zed-f9p integration manual: [base-station-config_ublox-new-manual.txt](uploads/d9ea340a90259d122e63c827eb5d0302/base-station-config_ublox-new-manual.txt)
  - Rover configuration using steps from a mix of section 3.5.8 of the older zed-f9p integration manual and steps from appendix section C of the latest zed-f9p integration manual: [rover-config_both_manuals.txt](uploads/4e185f3ddb383538934f14ef4c9f9e7d/rover-config_both_manuals.txt)