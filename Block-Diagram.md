![Block Diagram](https://github.com/DB375237/salvaduino/blob/master/documents/salvaduino-block-diagram.png)

## Power Supply: 230V AC - 12V DC (1A min.)
![230V AC - 12V DC 1A](https://github.com/DB375237/salvaduino/blob/master/documents/salvaduino-230-12.png)
The purpose of this power supply is to convert the mains voltage (230V AC in Italy) to the 12V DC required by the 12V devices used in the money box.
Since, by construction, the coin acceptor and the solenoid will never be activated at the same time, any device capable of providing a 1 A current (@12V) will be OK:

Device| Voltage | Current
--- | :---: | :---:
Coin Acceptor | 12V | 450mA (at instant of collection)
Solenoid | 12V | 650mA
Arduino UNO | 12V (see note 1) | &lt; 100mA (see note 2)

```
Note 1: strictly speaking, the Arduino UNO board is not a 12V device
as it can also be powered by a 5V voltage source.
The choice to power the Arduino with a 12V voltage (via the Vin socket)
is for convenience only: the coin acceptor is powered from the 12V outlet
on the screw shield used to simplify wiring.
```
```
Note 2: the estimate takes into account the current used by the LED
(powered by pin D4) and the RFID reader (powered from the 3.3V voltage
output on the board)
```