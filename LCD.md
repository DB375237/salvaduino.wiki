![LCD](https://github.com/DB375237/salvaduino/blob/master/documents/LCD.png)
The money box status is displayed on a 16 x 2 LCD. The LCD controller is compatible with the venerable HD44780 chip.
LCD displays are infamous for being data lines hungry (at least 6 in 4-bit mode). For this project, an LCD with an I2C backpack has been used so that the requirement on Arduino drops to just 2 pins.

![LCD](https://github.com/DB375237/salvaduino/blob/master/documents/I2C-backpack.png)

## Connections
Arduino Pin| Function
:---: | :---:
D11|RFID reader - MOSI
D12|RFID reader - MISO

(next [Ultrasonic Sensor](../wiki/Ultrasonic-Sensor))