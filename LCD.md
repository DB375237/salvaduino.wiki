![LCD](https://github.com/DB375237/salvaduino/blob/master/documents/LCD.png)
The money box status is displayed on a 16 x 2 LCD. The LCD controller is compatible with the venerable HD44780 chip.
LCD displays are infamous for being data lines hungry (at least 6 in 4-bit mode). For this project, an [LCD with an I2C backpack](https://www.futurashop.it/display-lcd-16x2-con-interfaccia-i%C2%B2c-2846-lcd16x2ai2c) has been used so that the requirement on Arduino drops to just 2 pins (the [I2C](https://en.wikipedia.org/wiki/I%C2%B2C) lines).

![LCD](https://github.com/DB375237/salvaduino/blob/master/documents/I2C-backpack.png)
(image retrieved from Internet)

## Connections
Arduino Pin| Function
:---: | :---:
A4|SDA for I2C communication with LCD display
A5|SCL for I2C communication with LCD display

## I2C Address
The [I2C scanner](https://playground.arduino.cc/Main/I2cScanner) is a must-have tool when you're working with I2C peripherals (especially if they are cheap clones sold with no accompanying documentation!).

## Library
* NewLiquidCrystal Library for I2C LCD (F. Malpartida)<br />https://bitbucket.org/fmalpartida/new-liquidcrystal/wiki/Home
* [Arduino Wire Library](https://www.arduino.cc/en/Reference/Wire)

(next [Ultrasonic Sensor](../wiki/Ultrasonic-Sensor))