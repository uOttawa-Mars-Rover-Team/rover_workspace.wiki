This page describes the procedure for how to setup and run the software on our rover.

# Things to Do Before You Test

1. Remember to charge the rover's batteries. (Your test won't get very far if the power source for our rover is dead. :) )
2. Check that JMTS will be open or somebody will be there to open it for you.
3. It bares mentioning somewhere in this document, that you make sure you take any proper safety precautions you think are applicable. 

# Things You Will Need

We will have some of this at the bay but not all. Since things can get lost it's probably best to make sure you have all this unless you know it's there.

* USB mouse and Keyboard
* Screen with HMDI cord and power cord for screen (can normally borrow another team's if ours isn't there as long as you put it back where you found it)
* An adapter from HDMI to micro HDMI? (if the Pi is a Pi 4 it will have a micro HDMI port not a full HDMI, I don't remember which one we have)
* Pi SD card with image flashed onto it
* Logitech or Xbox gamepad to operate drive system (I think we have one there)
* Backup power source for Pi (Pi takes power via Micro USB ONLY)
* Any hardware other you need for the test

## Where is Everything Else?

The GNC team stuff is stored in the upper grey cabinets at the back of the bay above the desk. These cabinets contain all our spare sensors, cameras, USB hubs, Arduinos, Jetson, Pi, comms cables etc. The comms cables and anything needed for comms is in the cardboard box marked 'Comms'. For now, the Pi is also stored in that box so it isn't lost. __PLEASE DO NOT LOOSE THAT BOX OR ANYTHING IN IT.__ I will cry. Our rover doesn't work without that stuff.

There should also be an assorted array of USB cables and gamepads in one of the drawers on the left side of the desk. These do not include the spare cables used for Arduinos. Those should be stored with the Arduinos in the upper cabinets.

As a courtesy to your future self and everybody else on the team, if you take something for a test and it isn't staying on the rover, please put it back where you found it. This will help keep us from loosing quite so much stuff. (We loose so much useful stuff... if anybody ever finds that spare neo GPS, message me please.)

# 1 Setup
## 1.1 Setup Pi

1. Plug the SD card into the Pi. The SD serves as the PI's hard-drive. It has the OS and everything we need to run the Pi. This must already be flashed or setup prior to this step. An image of the default SD card setup is available __TODO: add link__ here with instructions to flash it here __TODO: add link__.
2. Plug the mouse and keyboard into the USB ports on the end of the Pi.
3. Plug the screen into the HDMI port. Plug the screen's power cord in.
4. Plug the rover's batteries in and make sure the rover has power. (The e-stop, big red switch, may need to be turned off before we get power, IDK)
5. Plug the Pi into the Micro USB cable in the rover. You should see an LED beside the power cable on the Pi turn on. The word power will be written beside it. This will indicate that the Pi has power.
6. Give the Pi a couple minutes to start up. On the screen you should see a bunch of colours and then the raspberry Pi logo. 

## 1.2 Setup Radios

## 1.3 Setup Rover

# 2 Run the Software