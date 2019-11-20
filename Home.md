Welcome to the CrazyTriggerModule wiki!


Here is a project that I was designing for a company when I was doing contract work. the CTM-10 is a spin off of a product I designed many years ago called the TR-7. The only difference is that the CTM-10 is limited in features due to the rotary switch selection as opposed to the TR-7 was programmable so had 16 features + 7 additional features, so 23 features in total.

### Description:
The CTM-10 is a universal trigger module with multiple features built into one module. The CTM-10 has 3 trigger inputs that can take a constant or pulsed input. The CTM-10 has 3 outputs that are either Constant, Timed, Pulsed, Latching or toggle outputs. The features are selectable using a rotary switch. Currently the firmware has the following:

* Alpine Video Bypass
* Pioneer Video Bypass
* Clarion Video Bypass
* Low Voltage Sense
* Door Lock/Unlock pulse Generator
* Closed Loop Circuit
* Linear Actuator Controller
* Latching Output
* Pulse Extender

![drawing of CTM-10](https://github.com/codekey/CrazyTriggerModule/blob/master/Instructions/plug-and-wires.png)

### Hardware
* The CTM-10 uses a Microchip PIC16F1503 microcontroller. 
* It uses a 10 position rotary switch in which position 1-9 is used to select the different features.
* There is a push button but it was not used in the firmware.
* One LED for visual indication.
* The CTM-10 uses low current outputs. If you'd like to drive something that needs high current you'll need to used relays like a Bosche SPDT relay (part# 332209150).
