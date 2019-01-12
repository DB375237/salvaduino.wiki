![RFID Reader](https://github.com/DB375237/salvaduino/blob/master/documents/rfid.png)
Coin access is possible by means of a RFID key fob. An MFRC522 ([datasheet](https://github.com/DB375237/salvaduino/blob/master/datasheets/MFRC522.pdf)) based [reader](https://www.futurashop.it/modulo-read-write-rfid-8220-VMA405) is used to recognize two RFID tags: a user tag (used to access coins) and a master tag (used to associate a user tag to the money box). The RFID reader uses the SPI ([Serial Peripheral Interface](https://en.wikipedia.org/wiki/Serial_Peripheral_Interface)) protocol.

## Connections
Arduino Pin| Function
:---: | :---:
D9|RFID reader - RST
D10|RFID reader - NSS (SPI Slave Select)
D11|RFID reader - MOSI
D12|RFID reader - MISO
D13|RFID reader - SCK (SPI clock)
5V| 5V voltage source to voltage translator
3.3V| 3.3V voltage source to RFID Reader

![RFID Reader](https://github.com/DB375237/salvaduino/blob/master/documents/salvaduino-rfid.png)

The MFRC522 is a 3.3V voltage device (it's not 5V tolerant) and it's powered by the 3.3V line from the Arduino UNO.
In addition, a [5.5V to 3.3V voltage level translator](https://www.futurashop.it/convertitore-di-livelli-logici-bidirezionale-7300-llconbi) was used.

![Voltage Level Translator](https://github.com/DB375237/salvaduino/blob/master/documents/voltage-level-translator.png)

```
Note 1: the voltage level translator provides only 4 lines while the RFID reader
requires an additional 5th line. For the reset line, a 1K5 + 3K3 resistor divider
was used.
```
```
Note 2: IRQ (interrupt) pin on RFID reader is not used.
Polling is used to read RFDI card.
```

## EEPROM
The IDs for the Master key and the User tag are saved in the EEPROM. Salvaduino uses EEPROM.update() to perform the write, so it does not rewrites the value if it didn't change. The choice was made to reduce EEPROM wearing.

## Library
* Library for Mifare RC522 Devices (miguelbalboa) - https://github.com/miguelbalboa/rfid
* [Arduino SPI Library](https://www.arduino.cc/en/Reference/SPI)
* [Arduino EEPROM Library](https://www.arduino.cc/en/Reference/EEPROM)

(next - [LCD](../wiki/LCD))