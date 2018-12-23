![RFID Reader](https://github.com/DB375237/salvaduino/blob/master/documents/rfid.png)
Coin access is possible by means of a RFID key fob. An MFRC522 ([datasheet](https://github.com/DB375237/salvaduino/blob/master/datasheets/MFRC522.pdf)) based reader is used to recognize two RFID tags: a user tag (used to access coins) and a master tag (used to associate a user tag to the money box). The RFID reader uses the SPI ([Serial Peripheral Interface](https://en.wikipedia.org/wiki/Serial_Peripheral_Interface)) protocol.

## Connections
Arduino Pin| Function
:---: | :---:
D9|RFID reader - RST
D10|RFID reader - NSS (SPI Slave Select)
D11|RFID reader - MOSI
D12|RFID reader - MISO
D13|RFID reader - SCK (SPI clock)

```
Note: Contrary to popular belief, the MFRC522 is not a 5V tolerant device.
A 5.5V to 3.3V voltage level translator is used.
```

![Voltage Level Translator](https://github.com/DB375237/salvaduino/blob/master/documents/voltage-level-translator.png)

## Library
A (very) basic [library](https://github.com/DB375237/salvaduino/blob/master/libraries/SolenoidLock_1.0) has been developed to abstract solenoid lock behaviour.

(next - [LCD & Ultrasonic-Sensor](../wiki/LCD-&-Ultrasonic-Sensor))