![Arduino UNO](https://github.com/DB375237/salvaduino/blob/master/documents/arduino.png)

There is nothing to say about [Arduino](https://www.arduino.cc/) that hasn't already been said!<br/>
This project makes use of a genuine Arduino UNO board (the Atmega328 microcontroller was deemed adequate for the task), but any 5V/16MHz Arduino can be used as well.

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

```
Note: the project doesn't make use of any analog feature. A0, A1 and A2 are used
as digital input pins and are configured to use internal pullups).
```

### Digital Pins
Pin| I/O | Description
:---: | :---: | :---:
0| IN | USART RX from coin acceptor
1| - | (not used)
2| - | (not used)
3| OUT | PWM to passive buzzer
4| OUT | to coin acceptor (reject coins signal & 3mm red LED)
5| OUT | to solenoid lock driver
6| - | (not used)
7| - | (not used)
8| - | (not used)
9| - | (not used)
10| - | (not used)
11| - | (not used)
12| - | (not used)
13| - | (not used)

(next - [Coin Acceptor](../wiki/Coin-Acceptor))