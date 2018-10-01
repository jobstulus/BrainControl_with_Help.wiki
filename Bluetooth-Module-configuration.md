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

## 2. Start the Bluetooth Module in AT-mode
To configure the Bluetooth module properly, you'll have to start it in AT-mode. To do so, keep the black button on the module pressed while connecting the VCC-cable/connector from the UART-USB-Bridge with the VCC pin. The red LED on the module should now blink in low frequency. 

## 3. Configure the Bluetooth Module
It may be useful to close every other Bluetooth connection from the PC. Open the Arduino IDE. Take a look to the lower right corner and check if the right serial port is selected. It should be the COM/tty number from step one. Then open the serial monitor. It can be found in the "tools" pull-down menu or alternatively press CTRL+Shift+M. In the lower right corner of the serial monitor window select the baudrate of 38400 baud and the line ending with "Both NL & CR". Now type in the command "AT". This should be answered with an "OK".

## 4. Get this module a master degree!
The Slave mode is in this modules configured by default. We have to configure our module to the master role. For that type in "AT+ROLE=1". You should get an "OK" reply. To check if that procedure worked, type in "AT+ROLE?". You should get now the answers "+ROLE:1" and "OK".

## 5. Change the Pairing mode
Every device can connect to the module by default. We don't want such behaviour. To change that type in "AT+CMODE=0". Next we have to get to know the addresses of the Bluetooth Modules.

## 6. Find the addresses and lock the modules
To get to know the addresses of the module just use the "AT+ADDR?" command in AT-mode. Write the answered address down. Now you have to change the pairing mode for the second Bluetooth module like in step 5 mentioned. Then get the address of the second module, the slave module, with the "AT+ADDR?" command. Write that one down, too. To bind the modules together, use the "AT+BIND=1234,567,6789" command, where the "1234,567,6789" part should be address of the *other* module. Be careful with the comma ",", as it replaces the colon ":" in your written down addresses. 
