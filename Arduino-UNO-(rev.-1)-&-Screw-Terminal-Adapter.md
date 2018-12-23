![Arduino UNO](https://github.com/DB375237/salvaduino/blob/master/documents/arduino.png)

There is nothing to say about Arduino that hasn't already been said.<br/>
The Atmega328 was deemed adequate for the task. While the Arduino UNO board was used, any 5V/16MHz Arduino can be used.

## Connections
### Analog Pins
Pin| I/O | Description
:---: | :---: | :---:
A0| IN | from coin container microswitch
A1| IN | from amount reset pushbutton
A2| IN | from door microswitch
A3| - | (not used)
A4| OUT | data line (SDA) for I2C communication with LCD display
A5| OUT | clock line (SCL) for I2C communication with LCD display

(the project doesn't make use of any analog feature. A0, A1 and A2 are used as digital input pins and are configured to use internal pullups).

### Digital Pins
Pin| I/O | Description
:---: | :---: | :---:
0| IN | from coin container microswitch
1| IN | from amount reset pushbutton
2| IN | from door microswitch
3| - | (not used)
4| OUT | data line (SDA) for I2C communication with LCD display
5| OUT | clock line (SCL) for I2C communication with LCD display
6| IN | from coin container microswitch
7| IN | from amount reset pushbutton
8| IN | from door microswitch
9| IN | from coin container microswitch
10| IN | from coin container microswitch
11| IN | from amount reset pushbutton
12| IN | from door microswitch
13| - | (not used)

(next - [Coin Acceptor](../wiki/Coin-Acceptor))