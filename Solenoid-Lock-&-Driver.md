![Solenoid Lock](https://github.com/DB375237/salvaduino/blob/master/documents/solenoid-lock.png)
The money box has a coin container secured via a solenoid lock.

Information about the solenoid lock can be found [here](https://www.adafruit.com/product/1512).

Since the lock draws 650mA at 12V when activated, it cannot be directly connected to any Arduino UNO pins since the required current is above the driving capabilites of the Atmega328 (about 40mA max).

So a driver has been built for the purpose.

## Solenoid Lock Driver
![Solenoid Lock](https://github.com/DB375237/salvaduino/blob/master/documents/solenoid-lock-driver.png)

A transistor is used as a switch to activate the solenoid.
Information about how to use transistors as switches can be found [here](https://www.electronics-tutorials.ws/transistor/tran_4.html).<br/>
A BDX53 ([datasheet](https://github.com/DB375237/salvaduino/blob/master/datasheets/bdx54c.pdf)) NPN Darlington transistor was chosen for its high DC current gain and high DC Collector Current.
### BDX53 Base Current
Following the procedure described at the link provided above, with the formula Ib = Ic / hFE, transistor base current has been determined in about 1mA.<br/>
```
650mA (solenoid current) / 750 (transistor min. hFE) = 0.8mA.
```
The required transistor base minimum resistance has been determined in 3.6KΩ.
```
5V (Arduino pin voltage) - 1.4V (Vbe darlington - 2x 0.7V) = 3.6V
3.6V/1mA = 3.6KΩ.
```
A 1KΩ resistor was chosen to ensure the transistor is always saturated. 

## Solenoid Lock Driver Schematic
![Solenoid Lock Driver Schematic](https://github.com/DB375237/salvaduino/blob/master/documents/salvaduino-solenoid-driver-schematic.png)

## Connections
Device|Pin| Function | Related code
:---: |:---: | :---: | ---
Arduino|D5|lock release| <ul><li>[SolenoidLock Library - SolenoidLock.cpp](https://github.com/DB375237/salvaduino/blob/master/libraries/SolenoidLock_1.0/SolenoidLock.cpp)</li><li>[salvaduino.ino](https://github.com/DB375237/salvaduino/blob/master/salvaduino.ino)</li></ul>
12V to 5V Adapter|J2-1|+12V|-
12V to 5V Adapter|J2-2|GND|-
Solenoid Lock|Red Wire|+12V|-|-
Solenoid Lock|Black Wire|Lock GND|-

(next - [RFID Reader & Voltage Level Translator](../wiki/RFID-Reader-&-Voltage-Level-Translator))

