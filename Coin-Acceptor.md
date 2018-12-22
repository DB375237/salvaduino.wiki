Information about the coin acceptor can be found [here](https://www.sparkfun.com/products/11636).

Guidance about how to set up the coin acceptor can be found [here](https://github.com/sparkfun/HaterMatic/wiki/Setting-up-the-coin-acceptor).

Device| Voltage | Current
--- | :---: | :---:
Ultrasonic sensor | 5V | 15mA
LCD display | 5V | 100mA (backlight ON)

## Connections
Arduino Pin| Function | Related code
:---: | :---: | ---
D0|UART - RX| [CoinAcceptor Library - CoinAcceptor.cpp](https://github.com/DB375237/salvaduino/blob/master/libraries/CoinAcceptor_1.0/CoinAcceptor.cpp)
D4 | Coin Reject| [salvaduino.ino](https://github.com/DB375237/salvaduino/blob/master/salvaduino.ino)