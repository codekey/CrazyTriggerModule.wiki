Welcome to the CrazyTriggerModule wiki!

### About the CTM-10
Here is a project that I was designing for a company when I was doing contract work. The company decided to abandoned the project so instead of it collecting dust I decided to make it open-hardware. 
The CTM-10 is a spin off of a product I designed many many years ago called the TR-7. The CTM-10 was designed to be a smaller feature set of the TR-7 with no programming needed. 

### Description
The CTM-10 is a universal trigger module with multiple features built into one module. The CTM-10 has 3 trigger inputs that can take a constant or pulsed input. The CTM-10 has 3 outputs that are either Constant, Timed, Pulsed, Latching or toggle outputs. The features are selectable using a rotary switch. The firmware has the following features:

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
* The CTM-10 uses a Microchip PIC16F1503 14-pin microcontroller. It uses the internal 16 MHz oscillator.
* It uses a 10 position rotary switch in which position 1-9 is used to select the different features.
* There is a push button but it was not used in the firmware.
* One LED for visual indication.
* The CTM-10 uses low current outputs. If you'd like to drive something that needs high current you'll need to used relays like a Bosche SPDT relay (part# 332209150).

### Firmware
You can program the PIC16F1503 with the included firmware using a PicKit3/4 or ICD3/4. Refer to the Schematic for the ICSP pinouts.