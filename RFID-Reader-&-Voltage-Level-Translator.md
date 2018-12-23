![RFID Reader](https://github.com/DB375237/salvaduino/blob/master/documents/rfid.png)
Coin access is possible by means of a RFID key fob. An MFRC522 ([datasheet](https://github.com/DB375237/salvaduino/blob/master/datasheets/MFRC522.pdf)) based reader is used to recognize two RFID tags: a user tag (used to access coins) and a master tag (used to associate a user tag to the money box).

## Connections
Arduino Pin| Function | Related code
:---: | :---: | ---
D0|USART - RX| [CoinAcceptor Library - CoinAcceptor.cpp](https://github.com/DB375237/salvaduino/blob/master/libraries/CoinAcceptor_1.0/CoinAcceptor.cpp)
D4 | Coin Reject| [salvaduino.ino](https://github.com/DB375237/salvaduino/blob/master/salvaduino.ino)


![Voltage Level Translator](https://github.com/DB375237/salvaduino/blob/master/documents/voltage-level-translator.png)

(next - [LCD & Ultrasonic-Sensor](../wiki/LCD-&-Ultrasonic-Sensor))