![12V DC to 5V DC](https://github.com/DB375237/salvaduino/blob/master/documents/salvaduino-12-5.png)
The main purpose of this power supply is to convert the 12V DC required by the 12V devices used in the money box to the 5V DC used by the LCD display and the ultrasonic sensor.
Any 12V to 5V step down converter capable of providing a few hundreds of mA will be OK:

Device| Voltage | Current
--- | :---: | :---:
Ultrasonic sensor | 5V | 15mA
LCD display | 5V | 100mA (backlight ON)

```
Note: another reason the power supply is required is to avoid excessive current
(and heat) in the 5V linear regulator on the Arduino board 
```

## Schematic

(next - [Coin Acceptor](../wiki/Power-Supply:-12V-DC-to-5V-DC))