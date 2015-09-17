This is the wiki for the GPIO (General-Purpose Input/Output) Board project under USC AUV's Electrical Team.

# Overview

This PCB will interface with different sensors and instruments located throughout the sub and send that information to the computer.

## Specifics

Included below are additional details about the project.

### Requirements

+ The board will fit inside the hull (5" x 6" board size max)
+ Interfaces with the computer and is also powered through the computer. The board will be connected to the computer serially (USB).
+ The board will run on an Arduino board with ATmega microcontroller.
+ The board will support up to three temperature sensors (but only one, maybe two necessary). At least one sensor must be placed around the exterior of the sub.
+ The board will support up to four pressure sensors (but only one, maybe two necessary). At least one sensor must be placed around the exterior of the sub. The sensor(s) must also withstand 2x pressure at a depth of 40 feet, and raw data from the sensor should be converted to yield an estimation of sub depth.
+ The board will have a good number of extra analog and digital pins that are also easy to access for connection to additional instruments should the need arise.

As mentioned above, the pressure sensors should be able to withstand twice the pressure at a depth of 40 feet. That would be:

|  *@ 40 ft down*   | 1x Pressure | 2x Pressure |
| :---------------: | :---------: | :---------: |
|  **kilopascals**  | 223.877 kPa | 447.754 kPa |
|  **atmospheres**  | 2.20949 atm | 4.41898 atm |
| **lbs / sq inch** | 32.4706 psi | 64.9412 psi |
|     **bars**      |2238.77 mbar |4477.54 mbar |

### Progress

I used a standard Arduino board design as my backbone and worked on implementing the temperature and pressure sensing functions from there. I downloaded the board reference schematic file from the Arduino site, which was an EAGLE file, and imported it to Altium. Because I don't have my own personal Arduino, I can't physically test the design so I'll have to use the internet or some other source to really make sure that the design works.

I worked off of the [Arduino Mega 2560](https://www.arduino.cc/en/Main/ArduinoBoardMega2560). I took this and redesigned it by adding new things (like the sensors) and removing unnecessary things (like LED lights) to save both space and money.

### Parts

I ran into some trouble with the last sensors I picked out from DigiKey because it turned out they could only be ordered in bulk. These are the new sensors that I picked out:

_Temperature sensor (TO-92 package):_

| [Analog Devices TMP03FT9Z](http://www.digikey.com/product-detail/en/TMP03FT9Z/TMP03FT9Z-ND/1141758) |
| :-----: |
| **Voltage Supply:** 4.5 V ~ 7.0 V |    
| **Operating Temperature:** -67 F ~ 302 F |
| **[Datasheet]**(http://www.analog.com/media/en/technical-documentation/data-sheets/TMP03_04.pdf) |

_Pressure Sensor: (8-SMD Module, Absolute):_

| [Honeywell SSCMANN150PAAA3](http://www.digikey.com/product-detail/en/SSCMANN150PAAA3/SSCMANN150PAAA3-ND/3934971) |
| :-----: |
| **Voltage Supply:** 3.0 V ~ 3.6 V |    
| **Operating Pressure:** 1034.21 kPa |
| **[Datasheet]**(http://sensing.honeywell.com/honeywell-sensing-trustability-ssc-series-standard-accuracy-board-mount-pressure-sensors-50099533-a-en.pdf) |

## Reference Links

[Arduino Homepage](http://www.arduino.cc/)

[Serial Communication Protocol](https://learn.sparkfun.com/tutorials/serial-communication)

[Example Project Using a Basic Pressure Sensor](http://playground.arduino.cc/Main/SPX3058D#spx3058d)

[Example Project Using a Basic Temperature Sensor](https://learn.adafruit.com/tmp36-temperature-sensor/using-a-temp-sensor)