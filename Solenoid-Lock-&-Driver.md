![Solenoid Lock](https://github.com/DB375237/salvaduino/blob/master/documents/solenoid-lock.png)
The money box has a coin container secured via a solenoid lock.

Information about the solenoid lock can be found [here](https://www.adafruit.com/product/1512).

Since the lock draws 650mA at 12V when activated, it cannot be directly connected to any Arduino UNO pins since the required current is above the driving capabibilites of the Atmega328 (about 40mA max).

So a driver has been built for the purpose.

## Solenoid Lock Driver
![Solenoid Lock](https://github.com/DB375237/salvaduino/blob/master/documents/solenoid-lock-driver.png)
## Solenoid Lock Driver Schematic
![Solenoid Lock Driver Schematic](https://github.com/DB375237/salvaduino/blob/master/documents/salvaduino-solenoid-driver-schematic.png)


