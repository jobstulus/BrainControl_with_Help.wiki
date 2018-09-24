# Bluetooth Module configuration
To get rid of the strings which would keep you at the game like a puppet tied to its strings, I'll introduce you into connecting autonomous embedded circuits to other electronic boards without the need to re-establish the necessary configuration in your wireless setup every time.

### What you will need:
* 2 Bluetooth modules, similar to the HC-05 module
* an UART interface like an FTDI-cable or a Arduino 
* some cables

## 1. Connect your first Bluetooth module to the PC
To configure the Bluetooth module it needs to be connected to the PC. Connect the UART-USB-Bridge, formerly called UART interface, to the PC via USB.  
   
**Windows:**  
Open the Device Manager. You can do that with right clicking on the Windows symbol of the start panel and selecting "Device Manager" or just by typing "Device Manager" into the start menu.
Look for something like connections or interfaces with "COM & LPT" in brackets. Hopefully you can see there the new interface device with the COMx connection behind. Remember this COM number, you will need it.  
So, lets go back to your hardware. 

If you have an Arduino, like Arduino Uno, you have to put the SerialPassthrough Sketch on it to go on. Anyway it is even with an other UART-USB-Bridge to open the Arduino IDE. We will need its Serial Monitor anyway.  
You can now connect your UART-USB-Bridge or Arduino with the Bluetooth Module. Attach the RXD(BT-Module) to the TX(Arduino/UART-USB-Bridge), the TXD(BT-Module) to the RX(Arduino/UART-USB-Bridge) and GND to GND.
