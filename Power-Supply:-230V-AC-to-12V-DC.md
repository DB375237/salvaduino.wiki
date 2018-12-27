![230V AC - 12V DC 1A](https://github.com/DB375237/salvaduino/blob/master/documents/salvaduino-230-12.png)
The purpose of this power supply is to convert the mains voltage (230V AC in Italy) to the 12V DC source required by the 12V devices (all devices, actually!) used in the money box.
Since, by construction, the coin acceptor and the solenoid (the two most power-hungry devices) will never be activated at the same time, any device capable of providing a 1 A current (@12V) will be OK.

Device| Voltage | Current
--- | :---: | :---:
Coin Acceptor | 12V | 450mA (at instant of collection)
Solenoid | 12V | 650mA
Arduino UNO | 12V (see note 1) | &lt; 500mA (see note 2)
12V DC to 5V DC adapter | 12V | &lt; 120mA (see - [Power Supply: 12V DC to 5V DC](../wiki/Power-Supply:-12V-DC-to-5V-DC))

```
Note 1: strictly speaking, the Arduino UNO board is not a 12V device
as it can also be powered by a 5V voltage source.
The choice to power the Arduino with a 12V voltage (via the Vin socket)
is to separate the 5V line (provided by the regulator on the Arduino board)
for the Atmega328 microcontroller from 5V lines to:
- ultrasonic sensor;
- LCD display;
```
```
Note 2: the estimate takes into account the current used by:
- the Atmega328 microcontroller;
- the LED (powered by pin D4);
- the RFID reader (powered from the 3.3V voltage output on the board);
- the LCD;
- the ultrasonic sensor;
```
```
Note 3: 12V peripherals are connected to the 12V to 5V adapter
because it implements a reverse voltage protection.
```
(next - [Power Supply: 12V DC to 5V DC](../wiki/Power-Supply:-12V-DC-to-5V-DC))