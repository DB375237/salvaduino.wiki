![12V DC to 5V DC](https://github.com/DB375237/salvaduino/blob/master/documents/salvaduino-12-5.png)
The main purpose of this power supply is to convert the 12V DC (required by the 12V devices used in the money box) to the 5V DC used by the LCD display and the ultrasonic sensor.
Any 12V to 5V step down voltage converter capable of providing a few hundreds of mA will be OK:

Device| Voltage | Current
--- | :---: | :---:
Ultrasonic sensor | 5V | 15mA
LCD display | 5V | 100mA (backlight ON)

Another reason this power supply is required is to avoid excessive current
(and heat) in the 5V linear regulator (NCP1117) on the Arduino board.
At 12V @VIN, if the sensors/actuators were powered by the Arduino board,
the 5V linear regulator would dissipate more than 1W of heat
[(12V - 5V) * .115A = 0.805W + Atmega328 + LED + RFID].

```
Note:sdfsdf
```

## Schematic

(next - [Coin Acceptor](../wiki/Coin-Acceptor))