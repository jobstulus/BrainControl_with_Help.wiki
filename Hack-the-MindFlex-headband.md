# Hack the MindFlex Headband

For Hacking the MindFlex headband, it is recommended, to connect it to the PC via Bluetooth. On the other hand you could just connect the communication cables with an UART-USB-bridge to the PC. But keep in mind: you are now connecting your head to a device which gets its power from the 230V mains. If something in your PC goes wrong, you will fry your head!  
To avoid that, take this manual for a wireless connection solution.

### What you will need:
* A MindFlex headband
* A Arduino or an UART-USB-bridge
* An as a Slave configured Bluetooth module
* An as a Master configured Bluetooth module
* A Phillips Screwdriver size 1 (PH1)
* A soldering iron
* solder
* cables
* isolation material: PVC tape or shrinking tubes


## 1. Open the MindFlex headband
Unscrew the battery lid and remove the batteries. Remove the four screws of the second box. That's the one with the LED and the sliding switch.

## 2. Install the Bluetooth Slave module
Now you should see a printed circuit board with to daughter boards soldered on it. Pull the whole board a little out of plastic shell. Take a closer look to board with the letters "Neurosky". On its lower left corner you should see some pins soldered through the board. They are labeled with "T", "R" and maybe "V". We are interested in the first two. Solder a cable from the Neurosky-board pin "T" to the "RXD" of the Bluetooth module. Do the same with "R" and the "TXD". now we need some power for the Bluetooth module.  
Therefore connect the "GND" of the Bluetooth module with the minus pole of the bigger board. The minus pole can be found on the upper right corner, below the switch and on the right of the capacitors (capacitors are the mini soda cans on the board). Of course you could connect the "VCC" of the Bluetooth module to the plus pole right next to the minus pole. But in this case the module could not be turned of. Instead of doing so, we solder a cable from the middle pin of the switch. This middle pin can be found on the backside of the main pcb (printed circuit board) right behind the switch. Through this, the Bluetooth module will be only switched on if there's a measurement ongoing. 

## 3. Insulate and Reassembly
After all four cables are properly soldered to the right pins it is time to reassemble the MindFlex headband. To do so, you have to insulate the Bluetooth module to prevent making electrical shorts to the pcbs. Take a PVC tape and attach it generously to the module so that nothing of the module board can be seen any more. Even better would be shrinkable tubing for very big cables. It depends on you how you do the insulation job. Then put everything back in place and put also the Bluetooth module into the plastic shell. Screw everything together.

## 4. Establish connection
Grab your Arduino/UART-USB-bridge and the Master Bluetooth module. Connect the "RXD" of the Bluetooth module to the "TX" of the Arduino/UART-USB-bridge. Do the same with the "TXD" of the Bluetooth module and the ""RX" pin of the Arduino/UART-USB-bridge. Also tie the both GND pins of the Bluetooth module and the Arduino/UART-USB-bridge together. Do so with the "VCC" and the 5V. That's it. 